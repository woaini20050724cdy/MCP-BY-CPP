# gRPC 与 JSON-RPC 技术分析

> 本文档基于对项目源码的阅读，分析项目中 gRPC 与 JSON-RPC（JSON-RPC 2.0）两项通信技术的使用方式、实现细节，并总结 gRPC 的特点与使用范式。

---

## 一、项目中 gRPC 与 JSON-RPC 的分工

本项目是一个 **C++17 + 多协议** 的 AI Agent 通信框架。gRPC 和 JSON-RPC 各司其职，分别承担不同层级的通信：

| 通信层 | 技术 | 位置 | 用途 |
|--------|------|------|------|
| **用户 ↔ 服务端** | gRPC + Protobuf | `proto/`、`server/`、`client/` | RPC Client ↔ RPC Server（端口 50051） |
| **Agent ↔ Agent (A2A)** | JSON-RPC 2.0 over HTTP | `a2a/` | Orchestrator ↔ Math Agent 等（端口 5000/5001） |
| **Agent ↔ MCP 工具** | JSON-RPC 2.0 over STDIO/SSE/HTTP | `mcp/`、`mcp_server_integrated/` | Agent 调用 MCP Server 的工具（calculator 等） |

数据流（来自 `README.md`）：

```
rpc_client ──gRPC──> rpc_server ──A2A(JSON-RPC)──> Orchestrator ──A2A(JSON-RPC)──> Math Agent ──MCP(JSON-RPC)──> 工具
```

### 1.1 为什么不用同一种协议？

- **gRPC 用于用户接入层**：性能要求高、需要流式（流式 AI 回答）、强类型契约，适合用 Protobuf + HTTP/2。
- **JSON-RPC 用于 A2A 和 MCP**：这两层遵循外部规范（MCP 规范、A2A 协议），规范本身规定用 JSON-RPC 2.0，且需要跨语言互通（Python/TS 生态的 MCP SDK 都用 JSON-RPC），传输层还要支持 STDIO/SSE/HTTP 多种方式，gRPC 做不到这种传输解耦。

---

## 二、gRPC 在项目中的实现

### 2.1 IDL 定义（.proto 文件）

项目用三个 proto 文件定义服务契约：

- `proto/common.proto`：通用类型 `Status`、`ServiceInfo`、健康检查消息、`LogLevel` 枚举。
- `proto/ai_query.proto`：核心 AI 查询服务
  ```protobuf
  service AIQueryService {
      rpc Query(AIQueryRequest) returns (AIQueryResponse);              // 一元
      rpc QueryStream(AIQueryRequest) returns (stream AIStreamEvent);   // 服务端流
      rpc GetQueryStatus(QueryStatusRequest) returns (QueryStatusResponse);
  }
  ```
- `proto/agent_service.proto`：Agent 通信服务，**完整覆盖 gRPC 四种调用模式**
  ```protobuf
  service AgentCommunicationService {
      rpc SendMessage(...) returns (...);                                 // 一元
      rpc ListenMessages(...) returns (stream Message);                   // 服务端流
      rpc BatchSendMessages(stream SendMessageRequest) returns (...);     // 客户端流
      rpc RealTimeCommunication(stream Message) returns (stream Message); // 双向流
  }
  service HealthService {
      rpc Check(...) returns (...);
      rpc Watch(...) returns (stream ...);  // 服务端流
  }
  ```

### 2.2 代码生成

由 `proto/CMakeLists.txt` 通过 `protoc` + `grpc_cpp_plugin` 生成 `*.pb.cc`/`*.grpc.pb.cc`，产出 `AIQueryService::Stub`、`Service::Service` 等基类。顶层 `CMakeLists.txt` 用 `pkg_check_modules(GRPC REQUIRED grpc++)` 找依赖，版本要求 `grpc 1.51.1`。

### 2.3 服务端实现

核心类 `RpcServer`（`server/include/agent_rpc/server/rpc_server.h`），关键代码在 `server/src/rpc_server.cpp` 的 `setupServer()`：

```cpp
grpc::ServerBuilder builder;
builder.AddListeningPort(address_, grpc::InsecureServerCredentials());
builder.SetMaxReceiveMessageSize(config_.max_receive_message_size);
builder.RegisterService(ai_query_service_impl_.get());   // AIQueryService
builder.RegisterService(service_impl_.get());            // AgentCommunicationService
builder.RegisterService(health_service_impl_.get());     // HealthService
grpc::EnableDefaultHealthCheckService(true);             // 健康检查
grpc::reflection::InitProtoReflectionServerBuilderPlugin(); // 反射
// keepalive 参数
builder.AddChannelArgument(GRPC_ARG_KEEPALIVE_TIME_MS, 30000);
server_ = builder.BuildAndStart();
```

业务实现以 `AIQueryServiceImpl`（`server/src/ai_query_service.cpp`）为例，重写 `Query`、`QueryStream`、`GetQueryStatus` 三个方法。流式实现用 `ServerWriter<AIStreamEvent>::Write()` 逐块推送，并通过 `context->IsCancelled()` 处理客户端取消。还集成了**熔断器** `CircuitBreaker`（A2A 后端故障时拒绝请求）和 **Metrics** 监控。

服务端特性：
- 多服务注册到一个 Server
- 后台线程 `server_->Wait()`，关闭时 `Shutdown(deadline)` 限时 5 秒
- SSL 证书支持（`setupSslCredentials`）
- 服务注册到 `MemoryServiceRegistry`/`Consul`/`etcd`

### 2.4 客户端实现

`AIQueryClient`（`client/src/ai_query_client.cpp`）是典型用法：

```cpp
// 1. 建 Channel
channel_ = grpc::CreateCustomChannel(server_address,
    grpc::InsecureChannelCredentials(), args);
// 2. 建 Stub
stub_ = agent_communication::AIQueryService::NewStub(channel_);
// 3. 一元调用
grpc::ClientContext context;
context.set_deadline(deadline);            // deadline 超时
grpc::Status status = stub_->Query(&context, request, &response);
// 4. 流式调用
std::unique_ptr<grpc::ClientReader<AIStreamEvent>> reader(
    stub_->QueryStream(&context, request));
while (reader->Read(&event)) { callback(event); }
reader->Finish();
```

`RpcClient`（`client/include/agent_rpc/client/rpc_client.h`）在其上还扩展了：**负载均衡**（`LoadBalancer` 轮询策略）、**熔断器**、**重连**（最多 5 次重试，间隔 1s）、**心跳线程**、**服务发现**（通过 registry 拿到端点列表再连接）。

### 2.5 直接 gRPC 示例

`examples/grpc_ai_demo/grpc_server_main.cpp` 是最精简的 gRPC 用法：自己实现 `AIQueryService::Service`，内部用 libcurl 调 Qwen API，不经过 A2A。展示了一个完整的「gRPC Server + 同步 Query + 服务端流 QueryStream + 信号优雅关闭」范式。

---

## 三、JSON-RPC 在项目中的实现

项目有 **两套独立的 JSON-RPC 实现**，都遵循 JSON-RPC 2.0 规范。

### 3.1 A2A 模块的 JSON-RPC（HTTP 传输）

位于 `a2a/include/a2a/core/`：

- `jsonrpc_request.hpp` / `jsonrpc_request.cpp`：请求对象，字段 `jsonrpc`/`id`/`method`/`params`，用 nlohmann/json 序列化。
- `jsonrpc_response.hpp`：响应对象，`result` 与 `error` 二选一。
- `error_code.hpp`：标准错误码 `ParseError=-32700`、`InvalidRequest=-32600`、`MethodNotFound=-32601`、`InvalidParams=-32602`、`InternalError=-32603`，外加 A2A 专用 `-32001~-32005`。
- `a2a_methods.hpp`：方法名常量 `message/send`、`message/stream`、`tasks/get`、`tasks/cancel`、`tasks/resubscribe` 等。

客户端 `A2AClient`（`a2a/src/client/a2a_client.cpp`）通过 HTTP POST 把 `JsonRpcRequest::to_json()` 发给 Agent，再用 `JsonRpcResponse::from_json()` 解析。流式方法（`message/stream`）走 SSE。

### 3.2 MCP 模块的 JSON-RPC（STDIO/SSE/HTTP Stream）

位于 `mcp_server_integrated/`：

- 传输层抽象 `ITransport.h`，三个实现：`StdioTransport`、`SseTransport`、`HttpStreamTransport`。
- 服务端用 `unordered_map<string, function<json(const json&)>>` 做方法路由表，注册 `initialize`/`ping`/`tools/list`/`tools/call` 等。
- 客户端 `mcp_client.h` 用 `MCPTransportType` 枚举选择 STDIO 或 SSE。
- 错误同样遵循 JSON-RPC 2.0 标准码（见 `MCP模块问题整理.md` 中的 `ErrorCode` 枚举）。

MCP 模块选 JSON-RPC 的核心原因（见 `MCP模块问题整理.md` 问题 1）：**MCP 规范本身固定为 JSON-RPC 2.0**，且需要 STDIO 管道调试、零桩代码生成、跨语言互通。

---

## 四、gRPC 与 JSON-RPC 在本项目的对比

| 维度 | gRPC（用户接入层） | JSON-RPC（A2A/MCP 层） |
|------|-------------------|----------------------|
| 序列化 | Protobuf 二进制 | JSON 文本 |
| 传输 | HTTP/2 多路复用 | HTTP 1.1 / STDIO / SSE |
| IDL | `.proto` 文件 + protoc | 无（约定字段名） |
| 流式 | 原生四种流模式 | SSE 单向流模拟 |
| 类型安全 | 编译期 | 运行期 JSON 字段校验 |
| 性能 | 高（二进制 + HTTP/2） | 较低（文本解析） |
| 跨语言 | 需各语言 protoc | 任何能解析 JSON 的语言 |
| 服务发现 | Consul/etcd/Memory | 无（直连） |
| 错误码 | `grpc::StatusCode` | JSON-RPC 标准码 -32xxx |

---

## 五、gRPC 特点与使用方式总结

### 5.1 gRPC 的核心特点

1. **基于 HTTP/2**：多路复用、头部压缩、二进制分帧，单 TCP 连接可并发多个请求，延迟低。
2. **Protocol Buffers 序列化**：二进制紧凑编码，体积小、解析快、强类型；IDL 即契约，前后端用同一份 `.proto` 生成代码。
3. **四种调用模式**（本项目全部用到）：
   - Unary RPC：一元调用，`rpc Query(Req) returns (Resp)`，最常用。
   - Server Streaming：服务端流，`returns (stream Resp)`，本项目用于流式 AI 回答。
   - Client Streaming：客户端流，`stream Req`，本项目用于批量发消息。
   - Bidirectional Streaming：双向流，`stream Req returns (stream Resp)`，本项目用于实时通信。
4. **跨语言**：protoc 可生成 C++/Java/Go/Python/TS 等多语言桩代码。
5. **内置能力**：健康检查、服务反射、deadline/超时传播、认证（SSL/TLS、Token）、拦截器、元数据。
6. **强契约、弱耦合**：接口变更需改 proto 并重新生成代码，但天然保证前后端类型一致。

### 5.2 gRPC 的典型使用方式（以本项目为模板）

**第一步：定义契约 `.proto`**
```protobuf
syntax = "proto3";
service AIQueryService {
    rpc Query(AIQueryRequest) returns (AIQueryResponse);
    rpc QueryStream(AIQueryRequest) returns (stream AIStreamEvent);
}
```

**第二步：生成代码**（CMake 中调用）
```cmake
protoc --cpp_out=. --grpc_out=. --plugin=protoc-gen-grpc=/usr/bin/grpc_cpp_plugin xx.proto
```

**第三步：实现服务端**（继承 `Service` 基类，重写方法）
```cpp
class AIQueryServiceImpl final : public AIQueryService::Service {
    Status Query(ServerContext*, const AIQueryRequest* req, AIQueryResponse* resp) override {
        // 业务逻辑
        return Status::OK;
    }
};
// 启动
ServerBuilder builder;
builder.AddListeningPort("0.0.0.0:50051", grpc::InsecureServerCredentials());
builder.RegisterService(&service);
auto server = builder.BuildAndStart();
server->Wait();
```

**第四步：实现客户端**（用 `Stub`）
```cpp
auto channel = grpc::CreateChannel(addr, grpc::InsecureChannelCredentials());
auto stub = AIQueryService::NewStub(channel);
ClientContext ctx;
ctx.set_deadline(now + 30s);          // 设置超时
Status s = stub->Query(&ctx, req, &resp);
```

**第五步：生产级增强**（本项目都做了）
- 用 `ServerBuilder::SetMaxReceiveMessageSize` 调大消息上限（AI 场景常 64MB）
- 开启 `EnableDefaultHealthCheckService` + 反射插件，便于运维和调试
- 配置 keepalive 参数防止长连接被中间网关断开
- 用 `context->IsCancelled()` 响应客户端取消
- 加 SSL/TLS 凭证做传输加密
- 集成熔断器、负载均衡器、服务注册中心做高可用
- `Shutdown(deadline)` 优雅关闭而非直接 `Wait()` 阻塞

### 5.3 gRPC 适用场景

- 内部微服务间高性能通信（本项目 RPC Client ↔ RPC Server）
- 需要流式传输（AI 流式回答、实时消息）
- 强类型契约、多语言协同
- 不适合：浏览器直连（需 gRPC-Web 网关）、对协议规范有外部约束的场景（如 MCP 必须 JSON-RPC）、需要 STDIO 等非 HTTP 传输的场景

---

## 六、总结

本项目把 **gRPC 用作「外部入口」的高性能 RPC 通道**，把 **JSON-RPC 用作「内部协议规范」的合规通道**（A2A、MCP），两者通过 `rpc_server` 中的 `A2AAdapter` 桥接，是典型的「gRPC 接入 + JSON-RPC 协议适配」混合架构。
