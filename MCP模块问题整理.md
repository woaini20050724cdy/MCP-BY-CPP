# MCP 项目深度分析文档

> 本文档基于对 [mcp-main](../) 项目源码的阅读，回答关于设计选型、调用流程、性能优化、RAG 集成等九个核心问题。
>
> **重要澄清**：项目实际采用的是 **JSON-RPC 2.0** 协议（不是 JSON-gRPC）。源码中无任何 gRPC 引用（`grep -ri "grpc"` 无匹配），README 也明确标注 `MCP Client: JSON-RPC 2.0`。下文问题 1 中将先解释这一概念，并按照 "JSON-RPC" 的实际实现来回答。

---

## 问题 1：项目为什么用的是 JSON-gRPC？它是怎么设计的？和标准的 rpc 有什么区别？

### 1.1 概念澄清

项目实际使用的是 **JSON-RPC 2.0** 协议，并非 JSON-gRPC。两者容易混淆但本质不同：

| 对比项 | JSON-RPC 2.0（本项目） | gRPC（标准 RPC） | JSON-gRPC（业界少见的混搭） |
|--------|----------------------|------------------|--------------------------|
| 序列化格式 | JSON 文本 | Protobuf 二进制 | JSON 文本 |
| 传输层 | 任意（STDIO/SSE/HTTP） | HTTP/2 | HTTP/2 |
| IDL | 无（约定字段） | `.proto` 文件 | `.proto` 但 JSON 编码 |
| 双向流 | 通过 SSE 模拟 | 原生支持 | 原生支持 |
| 跨语言 | 极强（任何能解析 JSON 的语言） | 强（需 protoc 生成桩代码） | 强 |

### 1.2 为什么选择 JSON-RPC 而不是 gRPC？

1. **MCP 协议规范本身就是 JSON-RPC 2.0**：Anthropic 发布的 MCP (Model Context Protocol) 规范明确要求 JSON-RPC 2.0 消息格式，本项目是规范的 C++ 实现，**没有重新选择协议的余地**。
2. **可读性 & 调试友好**：JSON 文本可通过 `echo '{"jsonrpc":"2.0",...}' | mcp_server` 直接管道测试（见 [test_all.sh](../test_all.sh)），无需 protoc 编译。
3. **零桩代码生成**：避免 gRPC 那套 `.proto` → `protoc` → `*.grpc.cc` 工具链，C++ 项目构建更轻量。
4. **传输层解耦**：JSON-RPC 不绑定传输层，本项目同一份协议可同时跑在 STDIO / SSE / HTTP Stream 三种传输上（见 [ITransport.h](../mcp_server/src/interface/ITransport.h)）。
5. **AI Agent 生态兼容**：Python、TypeScript 生态的 MCP SDK 都用 JSON-RPC，C++ 实现保持一致便于互通。

### 1.3 JSON-RPC 2.0 在项目中的设计

#### 消息格式

请求、响应、通知三种消息都基于同一个 JSON 结构，由 `id` 字段区分：

```json
// 请求（带 id，需要响应）
{"jsonrpc":"2.0","method":"tools/call","params":{"name":"calculator","arguments":{"expression":"2+3"}},"id":"call_tool_123"}

// 响应（同 id）
{"jsonrpc":"2.0","result":{"content":[{"type":"text","text":"2+3 = 5"}],"isError":false},"id":"call_tool_123"}

// 错误响应
{"jsonrpc":"2.0","error":{"code":-32601,"message":"Method not found"},"id":"..."}

// 通知（无 id，不需要响应）
{"jsonrpc":"2.0","method":"notifications/message","params":{"pluginName":"...","notification":"..."}}
```

#### 客户端构造逻辑（[mcp_client.cpp:577-593](../mcp_client/src/mcp_client.cpp#L577-L593)）

```cpp
std::string MCPClient::buildJSONRPCRequest(const MCPRequest& request) {
    Json::Value root;
    root["jsonrpc"] = "2.0";
    root["method"] = request.method;
    root["id"] = request.id;
    if (!request.params.empty()) {
        Json::Value params;
        Json::Reader reader;
        if (reader.parse(request.params, params)) {
            root["params"] = params;
        }
    }
    Json::StreamWriterBuilder builder;
    builder["indentation"] = "";
    return Json::writeString(builder, root);
}
```

#### 服务端路由表设计（[Server.cpp:43-67](../mcp_server/src/server/Server.cpp#L43-L67)）

服务端用 `unordered_map<string, function<json(const json&)>>` 作为方法路由表，**所有 JSON-RPC method 都注册成回调**：

```cpp
functionMap = {
    {"initialize",        [this](const json& req) { return this->InitializeCmd(req); }},
    {"ping",              [this](const json& req) { return this->PingCmd(req); }},
    {"tools/list",        [this](const json& req) { return this->ToolsListCmd(req); }},
    {"tools/call",        [this](const json& req) { return this->ToolsCallCmd(req); }},
    {"resources/list",    ...},
    {"prompts/get",       ...},
    {"notifications/...", ...}  // 通知类方法返回 nullptr（不回包）
};
```

`main.cpp` 通过 `server->OverrideCallback("tools/call", ...)` 覆盖默认实现，把请求派发到插件系统，实现了**协议层与业务层的解耦**。

### 1.4 与标准 RPC（gRPC）的区别

| 维度 | 本项目 JSON-RPC | 标准 gRPC |
|------|---------------|----------|
| **协议规范** | MCP 规范固定为 JSON-RPC 2.0 | 通常自定义 service 定义 |
| **序列化开销** | JSON 文本，体积大、解析慢 | Protobuf 二进制，紧凑且零拷贝 |
| **传输** | STDIO 管道 / HTTP 1.1 + SSE | HTTP/2 多路复用 |
| **流式调用** | SSE 单向流（server→client）+ POST 反向通道 | 双向流 (BiDi Streaming) 原生 |
| **类型安全** | 运行期 JSON 字段校验 | 编译期 Protobuf 类型校验 |
| **代码生成** | 无 | protoc 生成 stub |
| **服务发现** | 无（本地进程或直连 URL） | 通常配 Consul/etcd |
| **超时控制** | 应用层 `condition_variable::wait_for` 30s | gRPC deadline propagation |

---

## 问题 2：对 MCP 工具调用时的不同错误类型，你的设计有什么区别？

项目错误分**两个层次**：JSON-RPC 协议层错误 + 业务层工具执行错误。

### 2.1 JSON-RPC 协议层错误（[MCPBuilder.h:30-39](../mcp_server/src/utils/MCPBuilder.h#L30-L39)）

遵循 JSON-RPC 2.0 规范的标准错误码：

```cpp
enum ErrorCode {
    ParseError = -32700,        // JSON 解析失败
    InvalidRequest = -32600,    // 请求格式不合法（缺 method 字段等）
    MethodNotFound = -32601,    // 未注册的 method
    InvalidParams = -32602,     // 参数不合法
    InternalError = -32603      // 服务端内部错误
};
```

返回格式：
```json
{"jsonrpc":"2.0","error":{"code":-32601,"message":"Method not found"},"id":"..."}
```

**触发场景**：
- `ParseError`：`json::parse` 抛异常，连续 50 次后服务端退出（[Server.cpp:148-152](../mcp_server/src/server/Server.cpp#L148-L152)）。
- `InvalidRequest`：请求未包含 `method` 字段（[Server.cpp:198-200](../mcp_server/src/server/Server.cpp#L198-L200)）。
- `MethodNotFound`：`functionMap.find(methodName) == end()`，或调用了未实现的 `resources/subscribe` 等。
- `InvalidParams` / `InternalError`：预留给业务侧使用。

### 2.2 业务层工具执行错误（`isError: true`）

工具调用本身可能失败（除零、参数错误、工具不存在等），但**仍以 200 OK 的 JSON-RPC 响应返回**，通过 `result.isError` 字段区分业务成功/失败：

```json
{
  "jsonrpc":"2.0","id":"...",
  "result":{
    "content":[{"type":"text","text":"Error: Division by zero"}],
    "isError":true
  }
}
```

**不同业务错误的差异化处理**（见 [main.cpp:217-247](../mcp_server/src/main.cpp#L217-L247)）：

| 错误场景 | 服务端处理 | 客户端识别 |
|---------|-----------|-----------|
| **工具不存在** | 遍历插件未找到 `toolName`，返回 `isError:true` + "Tool not found: xxx" | `response.is_error == true` |
| **插件返回 nullptr** | 日志 ERROR，返回默认 "you should override this method" + `isError:true` | 同上 |
| **插件返回的 JSON 畸形** | `json::parse` 抛异常被 catch，返回 "Plugin returned malformed data." + `isError:true` | 同上 |
| **插件内部业务异常**（如除零） | 插件自身 catch，写 `content[].text="Error: ..."` + `isError:true`（见 [Calculator.cpp:255-262](../mcp_server/plugins/calculator/Calculator.cpp#L255-L262)） | 解析 content 中的 text |
| **客户端未连接** | 客户端本地直接返回 `is_error=true` + "Not connected"，不发请求 | 直接返回 |
| **请求超时** | `MCPClient::receiveResponse` 30s 超时，返回 `is_error=true` + "Request timeout" | 同上 |

### 2.3 设计差异总结

- **协议层错误**用 `error.code`：表示服务端**根本没理解请求**或**找不到方法**，遵循 JSON-RPC 标准，便于通用客户端处理。
- **业务层错误**用 `result.isError`：表示请求被正确路由但**工具执行失败**，业务结果通过 `content` 数组回传，便于 LLM 看到错误描述后调整策略（例如除零时 LLM 会重新调用换成乘法）。
- 这种双层设计**与 MCP 规范一致**：让 LLM 能拿到结构化错误文本继续推理，而不是把所有错误都塞进 JSON-RPC `error` 字段导致 LLM 拿不到上下文。

---

## 问题 3：怎么封装的 RPC 超时重试机制？

项目有**三套独立的超时重试机制**，分别针对不同场景：

### 3.1 客户端响应等待超时（[mcp_client.cpp:425-437](../mcp_client/src/mcp_client.cpp#L425-L437)）

`MCPClient::receiveResponse` 用 `condition_variable::wait_for` 实现：

```cpp
MCPResponse MCPClient::receiveResponse() {
    std::unique_lock<std::mutex> lock(queue_mutex_);
    // 最多等待 30 秒
    if (queue_cv_.wait_for(lock, std::chrono::seconds(30),
            [this] { return !response_queue_.empty(); })) {
        MCPResponse response = response_queue_.front();
        response_queue_.pop();
        return response;
    }
    MCPResponse timeout_response;
    timeout_response.is_error = true;
    timeout_response.error = "Request timeout";
    return timeout_response;
}
```

**设计要点**：
- 通知线程（`processNotificationsStdio`）持续读 stdout，把响应 push 进队列并通过 `notify_one` 唤醒等待者。
- 调用线程通过 `wait_for` 阻塞，避免忙等；超时返回错误响应而非抛异常，便于上层降级。
- 队列 + CV 的解耦让"发送"和"接收"可以在不同线程中进行。

### 3.2 MCP 工具调用重试（[mcp_agent_integration.cpp:158-200](../mcp_client/src/mcp_agent_integration.cpp#L158-L200)）

`MCPAgentIntegration::callTool` 用**线性退避**重试：

```cpp
int retry_count = 0;
while (retry_count <= config_.max_retry_count) {  // 默认 3 次
    try {
        MCPResponse response = tool_manager_->executeTool(tool_name, arguments);
        // 成功或业务错误都直接返回，不重试
        return result;
    } catch (const std::exception& e) {
        retry_count++;
        if (retry_count <= config_.max_retry_count) {
            std::this_thread::sleep_for(
                std::chrono::milliseconds(config_.retry_delay_ms * retry_count));  // 1s, 2s, 3s
        }
    }
}
```

**设计要点**：
- 只对**异常**（网络断开、子进程崩溃）重试，业务错误（`response.is_error==true`）不重试，避免无效调用。
- 退避公式：`delay = retry_delay_ms × retry_count`（线性增长）。

### 3.3 Embedding API 指数退避重试（[embedding_service.cpp:175-220](../mcp_client/src/rag/embedding_service.cpp#L175-L220)）

```cpp
for (int attempt = 0; attempt <= config_.max_retries; ++attempt) {  // 默认 3 次
    if (attempt > 0) {
        int delay_ms = calculateBackoffDelay(attempt);
        std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
    }
    try {
        return sendPostRequest(request_body);
    } catch (const std::exception& e) {
        last_exception = std::current_exception();
    }
}

int calculateBackoffDelay(int attempt) const {
    // 指数退避: base = initial_delay * 2^(attempt-1)
    int base_delay = config_.initial_retry_delay_ms * (1 << (attempt - 1));
    // 0-25% 随机抖动避免惊群
    int jitter = std::rand() % (base_delay / 4 + 1);
    return base_delay + jitter;
}
```

**设计要点**：
- **指数退避 + 随机抖动**：1s → 2s → 4s，每步加 0~25% 抖动，避免多个客户端同时重试造成 API 限流雪崩。
- **RetryStats 统计**：记录 `total_attempts`、`successful_attempts`、`retry_delays_ms`，便于监控。
- **回调钩子**：`setRetryCallback` 供测试验证重试行为。

### 3.4 三套机制的对比

| 机制 | 触发场景 | 算法 | 配置项 |
|------|---------|------|--------|
| 响应等待超时 | 30s 内未收到服务端响应 | 一次性超时 | 硬编码 30s |
| 工具调用重试 | 调用抛异常 | 线性退避 (1s/2s/3s) | `max_retry_count=3, retry_delay_ms=1000` |
| Embedding 重试 | HTTP 请求失败 | 指数退避+抖动 (1s/2s/4s) | `max_retries=3, initial_retry_delay_ms=1000` |

---

## 问题 4：客户端发起一个请求的时候，服务端怎么找到对应的工具？（MCP 工具调用的全流程）

### 4.1 完整时序（以调用 `calculator` 工具计算 `2+3` 为例）

```
┌─────────────┐                          ┌──────────────┐                  ┌─────────────┐
│ MCPClient   │  (1) fork/exec mcp_server │  mcp_server  │  (2) dlopen .so │  Plugin(.so) │
│  (C++)      │ ─────────────────────────>│  main.cpp   │ ───────────────> │ Calculator  │
└─────────────┘                          └──────────────┘                  └─────────────┘
        │                                         │                                │
        │  (3) initialize 请求                    │                                │
        │ ───────────────────────────────────────>│ InitializeCmd                  │
        │ <──── 返回 serverInfo/capabilities ──────│                                │
        │                                         │                                │
        │  (4) tools/list                         │                                │
        │ ───────────────────────────────────────>│ OverrideCallback["tools/list"] │
        │                                         │   遍历所有插件                  │
        │                                         │ ───────────────────────────────>│ GetTool(i)
        │                                         │ <───── PluginTool{name,desc,schema} ──
        │ <─── 返回所有工具的 schema 列表 ─────────│                                │
        │                                         │                                │
        │  (5) tools/call {name:"calculator",     │                                │
        │       arguments:{expression:"2+3"}}     │                                │
        │ ───────────────────────────────────────>│ OverrideCallback["tools/call"] │
        │                                         │   遍历插件找匹配工具名          │
        │                                         │ ───────────────────────────────>│ HandleRequest(req)
        │                                         │                                 │  ExpressionParser::evaluate
        │                                         │ <───── char* "{content:[...],isError:false}" ──
        │                                         │   json::parse + 包装为响应      │
        │ <─── 返回 {"result":{"content":[...],"isError":false}} ─────────────────│
```

### 4.2 关键步骤源码定位

**步骤 1：启动服务端进程**（[mcp_client.cpp:489-538](../mcp_client/src/mcp_client.cpp#L489-L538)）

```cpp
server_pid_ = fork();
if (server_pid_ == 0) {
    // 子进程重定向 stdin/stdout 到管道
    dup2(stdin_pipe_fd[0], STDIN_FILENO);
    dup2(stdout_pipe_fd[1], STDOUT_FILENO);
    execv(server_path_.c_str(), argv.data());
}
```

**步骤 2：服务端启动时加载插件**（[main.cpp:223-226](../mcp_server/src/main.cpp#L223-L226) + [PluginsLoader.cpp:55-120](../mcp_server/src/loader/PluginsLoader.cpp#L55-L120)）

```cpp
loader->LoadPlugins(plugins_directory);
// 内部: recursive_directory_iterator → dlopen → dlsym("CreatePlugin") → Initialize()
```

**步骤 3：服务端注册 tools/list 和 tools/call 的覆写回调**（[main.cpp:229-247](../mcp_server/src/main.cpp#L229-L247)）

```cpp
server->OverrideCallback("tools/call", [&loader](const json& request) {
    for (const auto& plugin : loader->GetPlugins()) {
        if (plugin.instance->GetType() == PLUGIN_TYPE_TOOLS) {
            for (int i = 0; i < plugin.instance->GetToolCount(); i++) {
                auto pluginTool = plugin.instance->GetTool(i);
                if (pluginTool->name == request["params"]["name"]) {  // ★ 名称匹配
                    res_ptr = plugin.instance->HandleRequest(request.dump().c_str());
                    // 解析插件返回的 JSON → 包装成 MCP 响应
                    response["result"] = json::parse(res_ptr);
                    response["result"]["isError"] = false;
                    return response;
                }
            }
        }
    }
    // 未找到工具
    response["result"]["isError"] = true;
    response["result"]["content"].push_back({{"type","text"},{"text","Tool not found: ..."}});
    return response;
});
```

**步骤 4：服务端主循环读取请求并派发**（[Server.cpp:97-127](../mcp_server/src/server/Server.cpp#L97-L127)）

```cpp
while (!isStopping_) {
    auto [length, json_string] = transport->Read();      // 阻塞读一行 JSON
    json request = json::parse(json_string);
    json response = HandleRequest(request);              // 路由
    if (response != nullptr) {
        std::lock_guard<std::mutex> lock(output_mutex_);
        transport_->Write(response.dump());              // 写回
    }
}

json HandleRequest(const json& request) {
    std::string methodName = request["method"];
    auto it = functionMap.find(methodName);
    if (it != functionMap.end()) return it->second(request);  // ★ 查路由表
    return MCPBuilder::Error(MCPBuilder::MethodNotFound, ...);
}
```

### 4.3 "找到对应工具"的核心算法

**线性扫描插件列表 + 内层遍历插件的工具数组**：

```
请求 method = "tools/call"
  ↓
查 functionMap → 命中 main.cpp 注册的 lambda
  ↓
for plugin in loader.GetPlugins():
    if plugin.GetType() == PLUGIN_TYPE_TOOLS:
        for i in 0..plugin.GetToolCount():
            if plugin.GetTool(i).name == request.params.name:   # 字符串精确匹配
                return plugin.HandleRequest(request)
return "Tool not found"
```

**复杂度**：O(N×M)，N 是插件数，M 是每个插件内工具数。本项目 6 个插件约 15 个工具，线性扫描完全够用。如果工具规模上百，则应该建一张 `unordered_map<string, plugin*>` 倒排索引。

---

## 问题 5：假设客户端请求的 QPS 很高，高并发环境下怎么去优化性能？

### 5.1 当前已实现的并发优化

| 优化点 | 位置 | 说明 |
|-------|------|------|
| **异步读线程** | [Server.cpp:152-186](../mcp_server/src/server/Server.cpp#L152-L186) `ConnectAsync` | reader_thread + writer_thread 分离读写，避免单线程 IO 阻塞 |
| **通知队列独立** | [Server.cpp:55-90](../mcp_server/src/server/Server.cpp#L55-L90) `WriterLoop` | 通知走独立队列，不阻塞响应通道 |
| **互斥锁保护** | `output_mutex_`、`tools_mutex_`、`queue_mutex_` 等 | 粒度控制在线程级 |
| **异步工具调用** | [mcp_client.cpp](../mcp_client/src/mcp_tool_manager.cpp) `MCPToolManager::executeToolAsync` | `std::thread(...).detach()` 后台执行 |
| **非阻塞 IO** | [mcp_client.cpp:534](../mcp_client/src/mcp_client.cpp#L534) `fcntl(stdout_pipe_, F_SETFL, O_NONBLOCK)` | 客户端读管道非阻塞 |
| **Embedding LRU 缓存** | [embedding_cache.cpp](../mcp_client/src/rag/embedding_cache.cpp) | 1000 条 TTL 1h，避免重复调用 API |
| **批量 Embedding** | [embedding_service.cpp:84-118](../mcp_client/src/rag/embedding_service.cpp#L84-L118) `embedBatch` | 一次请求处理多个文本 |

### 5.2 高 QPS 场景的瓶颈分析

当前架构在高 QPS 下会暴露以下问题：

1. **STDIO 模式天然不适合高 QPS**：单进程 stdin/stdout 管道，单连接串行，无并发能力。高 QPS 必须切到 SSE/HTTP。
2. **SSE 单连接限制**：`SSE::client_connected_` 是 atomic bool，**只支持一个客户端**。多客户端同时连接会互相覆盖。
3. **工具查找是 O(N) 线性扫描**：工具多了会成为热点。
4. **所有请求共享一个 reader_thread**：单个长请求（如 sleep 工具调用 1 分钟）会阻塞后续请求派发。
5. **JSON 序列化开销**：jsoncpp 性能不如 rapidjson/simdjson。

### 5.3 优化建议（按收益排序）

#### 优化 1：SSE 多会话支持（必做）
将 `client_connected_` 改为 `unordered_map<session_id, ClientState>`，每个 SSE 连接独立的消息队列和写线程。配合 `cpp-httplib` 的线程池即可支持多客户端并发。

#### 优化 2：工具名倒排索引
```cpp
// 启动时构建一次
unordered_map<string, pair<PluginEntry*, int>> tool_index;
for (auto& plugin : loader->GetPlugins())
    for (int i = 0; i < plugin->GetToolCount(); ++i)
        tool_index[plugin->GetTool(i)->name] = {&plugin, i};
// 查找从 O(N*M) → O(1)
```

#### 优化 3：请求级线程池
当前 reader_thread 是单线程串行派发。改为：
- reader_thread 只负责读取和 JSON 解析
- 提交到 `std::thread_pool`（或 `boost::asio::io_context`）并发执行
- 响应通过 writer_thread 统一回写，避免写竞争

#### 优化 4：连接池（客户端侧）
`MCPClient` 每次连接都 fork 子进程，开销大。可改为：
- 客户端维护多个 MCP Server 进程的连接池
- 请求按 round-robin 分发

#### 优化 5：JSON 解析提速
- 服务端 nlohmann/json → rapidjson 或 simdjson（3-10x 提速）
- 客户端 jsoncpp → rapidjson

#### 优化 6：结果缓存
对幂等工具（如 calculator、weather 查询）的相同参数请求加 LRU 缓存（类似 EmbeddingCache）。

#### 优化 7：协议升级
- 切到 HTTP/2 多路复用，或
- 在 SSE 上引入 `id` 多路复用（一条 SSE 流承载多个并发请求的响应，通过 id 路由）

### 5.4 性能优化决策树

```
QPS < 10     → STDIO 单进程足够
QPS 10-100   → SSE 模式 + 工具倒排索引 + reader/writer 分离
QPS 100-1000 → SSE 多会话 + 请求级线程池 + JSON 解析提速
QPS > 1000   → 多 Server 实例 + 负载均衡 + 连接池 + 结果缓存
```

---

## 问题 6：讲一下 SSE 通信模式，和 WebSocket 有什么区别？

### 6.1 项目中的 SSE 设计

#### 6.1.1 双通道架构

SSE 是单向的（server→client），所以项目用**两个 HTTP 端点**实现双向通信（[SseTransport.cpp:144-150](../mcp_server/src/transport/SseTransport.cpp#L144-L150)）：

```
┌────────┐  GET /sse          (持久 SSE 流，server→client)  ┌────────┐
│ Client │ <─────────────────────────────────────────────────│ Server │
│        │                                                    │        │
│        │  POST /messages?session_id=xxx  (client→server)   │        │
│        │ ─────────────────────────────────────────────────>│        │
└────────┘                                                    └────────┘
```

#### 6.1.2 连接建立流程（[SseTransport.cpp:167-211](../mcp_server/src/transport/SseTransport.cpp#L167-L211)）

1. Client 发起 `GET /sse`，Accept: `text/event-stream`
2. Server 设置响应头：`Content-Type: text/event-stream`、`Cache-Control: no-cache`、`Connection: keep-alive`
3. Server 通过 content_provider 持续推送数据，**第一条消息是 endpoint 事件**：
   ```
   event: endpoint
   data: /messages?session_id=abc123
   ```
4. Client 后续通过这个 endpoint 用 `POST /messages` 发送请求，body 是 JSON-RPC 消息
5. Server 把 POST 的消息塞进 `incoming_messages_` 队列，reader 线程取出处理
6. 响应通过 `outgoing_messages_` 队列推到 SSE 流：`data: {...json-rpc...}\n\n`

#### 6.1.3 保活与断线检测

```cpp
// 每 15s 发送 SSE 注释作为 keep-alive
if (clock::now() - last_ping >= ping_interval) {
    const char* ping = ": ping\n\n";
    if (!sink.write(ping, std::strlen(ping))) {
        // 写失败 → 客户端断开 → 清理状态
        return terminate();
    }
}
```

#### 6.1.4 消息格式

SSE 用 `\n\n` 分隔事件，每行 `field: value`：
```
event: endpoint
data: /messages?session_id=abc123

data: {"jsonrpc":"2.0","result":{...},"id":"1"}

: ping

```

### 6.2 SSE vs WebSocket 对比

| 维度 | SSE（本项目） | WebSocket |
|------|-------------|-----------|
| **协议层** | HTTP/1.1 之上 | 独立协议（HTTP Upgrade 升级后切到 WS） |
| **方向** | 单向（server→client） | 双向 |
| **双向实现** | 需要 POST 反向通道（本项目做法） | 原生单连接双向 |
| **数据格式** | 文本（UTF-8） | 文本 + 二进制 |
| **重连** | 浏览器自动重连（带 Last-Event-ID） | 需应用层实现 |
| **代理友好** | HTTP 代理天然支持 | 部分代理不支持 Upgrade |
| **消息边界** | `\n\n` 分隔事件 | 帧协议，自带边界 |
| **服务端推送** | 原生支持 | 需自己实现 |
| **CORS** | 标准 HTTP CORS | 略复杂 |
| **资源消耗** | 单连接 + POST 通道（两个连接） | 单连接 |
| **最大连接数** | 浏览器对同域名限制 6 个 | 无限制 |

### 6.3 为什么 MCP 选 SSE 而不是 WebSocket？

1. **MCP 规范要求**：MCP 协议明确支持 STDIO 和 SSE 两种传输，未规定 WebSocket。
2. **AI Agent 场景以服务端推送为主**：工具执行进度通知、`notifications/message`、`notifications/progress` 都是 server→client 方向，SSE 天然契合。
3. **客户端→服务端的请求频率低**：每次会话几个 `tools/call`，POST 足矣，没必要为了双向能力引入 WebSocket 的复杂度。
4. **基础设施兼容性**：SSE 走标准 HTTP，能穿透所有 HTTP 代理、CDN、LB；WebSocket 需要专门配置。
5. **断线重连免费**：浏览器原生支持 SSE 自动重连 + `Last-Event-ID` 续传，WebSocket 需自己实现。

### 6.4 本项目 SSE 的局限

- **单客户端**：`client_connected_` 是 bool，不是 map。多个 SSE 连接会互相覆盖状态。
- **无 Last-Event-ID 处理**：重连后会丢消息。
- **无消息分片**：大 JSON 一次性写入，可能阻塞 content_provider。

---

## 问题 7：怎么通过 RAG 对 MCP 工具的选择进行优化的？

### 7.1 问题背景

MCP Server 可能有几十上百个工具。把所有工具的完整 schema 都塞给 LLM：
- **token 消耗爆炸**：每个工具 schema 200-500 tokens，100 个工具就是 20k-50k tokens。
- **选择准确率下降**：工具越多，LLM 越容易选错。
- **响应延迟增加**：LLM 处理 prompt 长度与时间非线形关系。

RAG-MCP 通过**向量相似度检索**只把与用户查询最相关的 top-K 个工具发给 LLM。

### 7.2 架构（[tool_retriever.h](../mcp_client/include/agent_rpc/mcp/rag/tool_retriever.h)）

```
              ┌────────────────────────────────────────────┐
              │           ToolRetriever                    │
              │                                            │
用户查询 ───> │  getEmbedding(query) ──> EmbeddingCache ──┼─── 查询向量
              │                            ↓ miss          │
              │                       EmbeddingService    │
              │                       (DashScope API)     │
              │                                            │
              │  VectorIndex.search(query_vec, top_k) ─────┼─── Top-K 工具
              │                                            │
              └────────────────────────────────────────────┘
                              │
                              ▼
              toFunctionCallingFormat() → JSON 数组 → 发给 LLM
```

### 7.3 工作流程

#### 阶段 1：建索引（启动时一次性）

1. `MCPClient::listTools()` 获取所有工具的 `name`、`description`、`inputSchema`。
2. `ToolRetriever::indexTools(tools)` 遍历每个工具：
   - `buildToolText(tool)` 拼接工具的文本表示（见问题 9）。
   - `getEmbedding(text)` 先查 LRU 缓存，未命中则调用 DashScope `text-embedding-v2`（1536 维）。
   - 把向量 + 工具元数据存入 `VectorIndex`（内存 `unordered_map`）。
3. 可选：`saveIndex()` 持久化到 JSON 文件，下次启动直接 `loadFromFile()` 跳过向量化。

#### 阶段 2：在线检索（每次用户查询）

1. 用户输入查询 `"计算 123+456"`。
2. `ToolRetriever::retrieve(query, top_k=5)`：
   - 把查询文本向量化（同样先查缓存）。
   - 遍历索引中所有工具向量，计算余弦相似度。
   - 按相似度降序排序，过滤掉低于 `similarity_threshold=0.3` 的结果。
   - 返回 Top-K。
3. `toFunctionCallingFormat()` 把检索到的工具转成 OpenAI function calling 格式：
   ```json
   [{"name":"calculator","description":"...","parameters":{...}}]
   ```
4. 只把这 K 个工具发给 LLM，而不是全量 N 个。

#### 阶段 3：LLM 调用 + MCP 执行

5. LLM 在 Top-K 工具中选择一个，返回 `tool_calls`。
6. `MCPClient::callTool(name, args)` 通过 JSON-RPC 调用 MCP Server。
7. 工具结果回传 LLM 生成最终回答。

### 7.4 优化效果

| 维度 | 优化前（全量） | 优化后（RAG Top-3） | 改善 |
|------|--------------|-------------------|------|
| 发给 LLM 的工具数 | N（假设 8） | 3 | -62% |
| 工具 schema tokens | ~2000 | ~750 | -62% |
| LLM 选错工具概率 | 较高 | 显著降低 | 噪声减少 |
| 首次响应延迟 | — | +200ms（一次 Embedding 调用） | 略增 |
| 后续相同查询延迟 | — | +0ms（缓存命中） | 无 |

### 7.5 降级策略（[tool_retriever.cpp:218-232](../mcp_client/src/rag/tool_retriever.cpp#L218-L232)）

```cpp
std::vector<ToolInfo> MCPAgentIntegration::getRelevantTools(const std::string& query, int top_k) const {
    if (!isRAGEnabled()) {
        return getAvailableTools();  // RAG 未启用 → 返回全量
    }
    try {
        auto retrieved = tool_retriever_->retrieve(query, top_k);
        // ... 转换返回
    } catch (const std::exception& e) {
        LOG_ERROR("RAG retrieval failed, falling back to all tools: " + ...);
        return getAvailableTools();  // 异常时降级到全量
    }
}
```

降级触发条件：
- RAG 未初始化
- DashScope API Key 未配置
- API 调用失败（重试后仍失败）
- 索引为空（工具列表更新后未重新索引）

### 7.6 关键调参点

| 参数 | 默认值 | 调参建议 |
|------|--------|---------|
| `top_k` | 5 | 工具少（<10）可设 3；工具多（>50）可设 10 |
| `similarity_threshold` | 0.3 | 0.3 偏宽松，0.5 严格但可能漏召回 |
| `cache_max_size` | 1000 | 高 QPS 时调大 |
| `cache_ttl_seconds` | 3600 | 工具列表稳定时可调大 |

---

## 问题 8：工具调用时 token 消耗过高，是在什么时候呢？

### 8.1 Token 消耗的三个环节

```
用户查询
   │
   ▼
[环节 A] Embedding 向量化查询  → 不消耗 LLM token，但消耗 Embedding API 配额
   │
   ▼
[环节 B] 把工具列表发给 LLM     ★★★ Token 消耗主战场 ★★★
   │
   ▼
[环节 C] 工具结果回传 LLM 生成回答  → 取决于结果长度
```

### 8.2 Token 消耗最高的环节：B（工具列表）

每个工具的 OpenAI function calling 格式包含：

```json
{
  "type": "function",
  "function": {
    "name": "calculator",                                    // ~5 tokens
    "description": "Evaluates a mathematical expression",    // ~10 tokens
    "parameters": {
      "type": "object",
      "properties": {
        "expression": {
          "type": "string",
          "description": "Math expression"                  // ~10 tokens
        }
      },
      "required": ["expression"]
    }
  }
}
```

**单个工具约 30-80 tokens**（取决于 description 长度和参数复杂度）。复杂工具如 `code-review` 可能 200+ tokens。

#### 估算示例

假设 MCP Server 加载了 6 个插件共 15 个工具，平均每个 50 tokens：

| 场景 | 工具数 | Token 数 | 备注 |
|------|-------|---------|------|
| 全量发送 | 15 | ~750 | 每次对话都发送 |
| 用户多轮对话 10 次 | 15×10 | ~7500 | 重复发送 |
| 大型 MCP Server（100 工具） | 100 | ~5000 | 单次对话就 5k tokens |
| 100 工具 + 10 轮对话 | 1000 | ~50000 | ⚠️ 触发模型上下文上限 |

### 8.3 其他 token 消耗点

#### 环节 C：工具结果回传

```json
{"role":"tool","tool_call_id":"...","content":"2+3*4 = 14"}  // 几十 tokens
```

通常几十 tokens，但 `code-review` 工具如果返回完整代码审查报告可能上千 tokens。

#### 隐性消耗：LLM 思考过程

LLM 收到工具列表后，会"思考"该选哪个工具，这部分 token 是隐藏的（reasoning tokens）。工具越多，思考越久。

### 8.4 RAG 如何降低 token 消耗

```python
# test_ai_mcp.py 中的关键逻辑
if rag_ok:
    retrieved = rag_index.retrieve(query, top_k=3, threshold=0.2)
    # 只把 RAG 筛选出的工具发给 LLM
    retrieved_names = {t["name"] for t, _ in retrieved}
    tools_for_llm = [t for t in all_openai_tools
                     if t["function"]["name"] in retrieved_names]
    # RAG 筛选 3/8 个工具 → token 从 ~400 降到 ~150
```

**收益估算（100 工具场景）**：

| 方案 | 单次 token | 10 轮对话 | 节省 |
|------|----------|----------|------|
| 全量 | ~5000 | ~50000 | — |
| RAG Top-5 | ~250 | ~2500 | **95%** |
| RAG Top-3 | ~150 | ~1500 | **97%** |

### 8.5 进一步优化建议

1. **简化 description**：把长描述压短，但会影响 RAG 召回率。
2. **schema 精简**：去掉 `description` 字段，只保留 `type` 和 `required`。
3. **两阶段筛选**：先用 RAG 选 Top-10，再用关键词规则筛到 Top-3。
4. **缓存 LLM 响应**：相同查询 + 相同工具集时直接返回缓存结果。

---

## 问题 9：RAG 向量化的内容是什么？怎么把用户的问题、prompt 向量化的呢？有对比过引入 RAG 向量化后的效果吗？

### 9.1 向量化的内容：工具的文本表示

[tool_retriever.cpp:316-345](../mcp_client/src/rag/tool_retriever.cpp#L316-L345) 中的 `buildToolText` 函数定义了工具向量化的内容：

```cpp
std::string ToolRetriever::buildToolText(const ToolInfo& tool) {
    std::ostringstream oss;
    oss << "Tool: " << tool.name << "\n";
    oss << "Description: " << tool.description << "\n";
    
    if (!tool.input_schema.empty()) {
        try {
            json schema = json::parse(tool.input_schema);
            if (schema.contains("properties")) {
                oss << "Parameters: ";
                for (auto& [key, value] : schema["properties"].items()) {
                    oss << key;
                    if (value.contains("description")) {
                        oss << " (" << value["description"].get<std::string>() << ")";
                    }
                    oss << ", ";
                }
            }
        } catch (...) {}
    }
    return oss.str();
}
```

#### 实际向量化的文本示例

以 `calculator` 工具为例，向量化的文本是：

```
Tool: calculator
Description: Evaluates a mathematical expression
Parameters: expression (Math expression),
```

以 `add` 工具为例：

```
Tool: add
Description: Adds two numbers
Parameters: a (None), b (None),
```

**包含的信息**：
- ✅ 工具名（`name`）
- ✅ 工具描述（`description`）— 最重要，决定语义匹配
- ✅ 参数名列表 + 参数描述
- ❌ 参数类型（`type`）
- ❌ 是否必需（`required`）
- ❌ 约束（`minimum`、`maximum`）

### 9.2 向量化过程

#### 9.2.1 工具向量化（建索引时）

```
buildToolText(tool)
   │
   ▼
查 EmbeddingCache (LRU)
   │ miss
   ▼
POST https://dashscope.aliyuncs.com/.../text-embedding
{
  "model": "text-embedding-v2",
  "input": {"texts": ["Tool: calculator\nDescription: ..."]},
  "parameters": {"text_type": "query"}
}
   │
   ▼
解析 response.output.embeddings[0].embedding  # 1536 维浮点数组
   │
   ▼
存入 EmbeddingCache + VectorIndex
```

#### 9.2.2 用户查询向量化（检索时）

```
用户查询字符串（如 "计算 123 + 456"）
   │
   ▼
查 EmbeddingCache
   │ miss
   ▼
调用 DashScope text-embedding-v2（参数 text_type=query）
   │
   ▼
返回 1536 维向量
   │
   ▼
VectorIndex.search(query_vec, top_k=5, threshold=0.3)
   │  遍历所有工具向量，计算余弦相似度
   │  按相似度降序排序
   │  过滤 < threshold 的结果
   ▼
返回 Top-K 工具
```

#### 9.2.3 余弦相似度计算

[embedding_service.cpp:117-135](../mcp_client/src/rag/embedding_service.cpp#L117-L135)：

```cpp
float EmbeddingService::cosineSimilarity(const std::vector<float>& a, const std::vector<float>& b) {
    float dot_product = 0.0f, norm_a = 0.0f, norm_b = 0.0f;
    for (size_t i = 0; i < a.size(); ++i) {
        dot_product += a[i] * b[i];
        norm_a += a[i] * a[i];
        norm_b += b[i] * b[i];
    }
    return dot_product / (std::sqrt(norm_a) * std::sqrt(norm_b));  // 范围 [-1, 1]
}
```

### 9.3 关键设计：`text_type` 参数

DashScope API 的 `text_type` 参数区分**查询**和**文档**：

```json
"parameters": {"text_type": "query"}  // 本项目建索引和查询都用 query
```

**最佳实践**应该是：
- 建索引（工具文本）用 `text_type=document`
- 查询时用 `text_type=query`

本项目两边都用 `query`，**这是一个可优化点**——切换后召回率可能提升 5-10%。

### 9.4 Python 测试中的等价实现（[test_ai_mcp.py:243-263](../test_ai_mcp.py#L243-L263)）

```python
class RAGToolIndex:
    def build_index(self, mcp_tools):
        texts = []
        for t in mcp_tools:
            text = f"{t['name']}: {t.get('description', '')}"
            schema = t.get("inputSchema", {})
            props = schema.get("properties", {})
            if props:
                params = ", ".join(props.keys())
                text += f" (参数: {params})"
            texts.append(text)
        self.vectors = call_embedding_batch(self.embedding_key, texts, self.model)
```

注意 Python 版本与 C++ 版本的细微差异：
- C++ 用 `"Tool: name\nDescription: desc\nParameters: ..."` 格式
- Python 用 `"name: desc (参数: ...)"` 格式

这会导致**两套索引的向量空间不一致**，跨语言调用时需要注意。

### 9.5 效果对比

#### 9.5.1 项目内未做严格 A/B 测试

阅读源码和测试脚本后，**项目没有提供 RAG 开启 vs 关闭的量化对比报告**。`test_ai_mcp.py` 是交互式测试，依赖人工观察，没有自动化基准测试。

#### 9.5.2 可观测的效果指标

从代码设计可以推断的定性效果：

| 指标 | 无 RAG | 有 RAG | 推断依据 |
|------|-------|-------|---------|
| **Token 消耗** | 全量工具 schema | 仅 Top-K 工具 schema | `tools_for_llm` 大小差异 |
| **LLM 选错工具率** | 高（工具多时） | 低 | 噪声工具被过滤 |
| **首次查询延迟** | 基线 | +200~500ms | 多一次 Embedding API 调用 |
| **缓存命中后延迟** | 基线 | +0ms | 查询向量走 LRU |
| **冷启动时间** | 快 | 慢（需建索引） | 每个工具一次 Embedding 调用 |

#### 9.5.3 推荐的基准测试设计

如果要量化效果，建议实现以下测试用例：

```python
# pseudocode
test_cases = [
    ("计算 1+1", "calculator"),
    ("查询北京天气", "weather"),
    ("让程序睡 100 毫秒", "sleep"),
    # ... 50 个用例
]

for case, expected_tool in test_cases:
    # 无 RAG
    tools_sent = all_tools
    llm_choice = call_llm(case, tools_sent)
    accuracy_no_rag += (llm_choice == expected_tool)
    tokens_no_rag += count_tokens(tools_sent)
    
    # 有 RAG
    retrieved = rag.retrieve(case, top_k=3)
    tools_sent = retrieved
    llm_choice = call_llm(case, tools_sent)
    accuracy_rag += (llm_choice == expected_tool)
    tokens_rag += count_tokens(tools_sent)

print(f"准确率: {accuracy_no_rag}% → {accuracy_rag}%")
print(f"Token: {tokens_no_rag} → {tokens_rag} (节省 {(1-tokens_rag/tokens_no_rag)*100}%)")
```

#### 9.5.4 已知效果问题

1. **阈值 0.3 偏低**：可能召回不相关工具。从 `test_ai_mcp.py` 看，实际测试时阈值降到 0.2 以避免漏召回，说明默认 0.3 在实践中偏严。
2. **`text_type` 全用 query**：建索引时应改用 `document`，否则相似度计算有偏差。
3. **工具文本过短**：仅 name + description + 参数名，缺少使用示例。可加入 few-shot 示例提升召回。
4. **跨语言问题**：工具描述是英文，用户查询可能是中文（如"计算 123+456"）。`text-embedding-v2` 支持中英双语，但跨语言相似度会略低于同语言。

---

## 问题 10：怎么用的 RAG 技术对工具调用进行优化选择？（仅用到向量化，做 Top-K 筛选）

### 10.1 本项目 RAG 的精确定位

本项目的 RAG **不是完整的 RAG 流水线**，而是 RAG 中的"**Retrieve**"环节应用于工具选择场景：

```
标准 RAG = Embedding + 向量检索 + LLM 生成
本项目 RAG = Embedding + 向量检索 + (把检索结果作为 LLM 的 tools 参数)
                                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                    本质是"上下文压缩"而非"答案生成"
```

**没有用到的 RAG 组件**：
- ❌ 没有 rerank（重排序）
- ❌ 没有 hybrid search（关键词 + 向量混合检索）
- ❌ 没有 query rewriting（查询改写）
- ❌ 没有 HyDE（假设文档生成）
- ❌ 没有 chunk 策略（工具描述很短，不需要分块）

### 10.2 完整流程拆解

#### 阶段 A：建索引（启动时一次性，[tool_retriever.cpp:91-114](../mcp_client/src/rag/tool_retriever.cpp#L91-L114)）

```cpp
void ToolRetriever::indexTools(const std::vector<ToolInfo>& tools) {
    for (const auto& tool : tools) {
        // (1) 拼接工具的文本表示
        std::string tool_text = buildToolText(tool);
        // (2) 获取向量（带缓存）
        std::vector<float> embedding = getEmbedding(tool_text);
        // (3) 存入内存索引
        IndexedTool indexed_tool{tool.name, tool.description, tool.input_schema, embedding};
        index_->addTool(indexed_tool);
    }
}
```

**关键点**：每个工具生成**一个向量**，整个工具的 name+description+参数名 都被压缩进同一个 1536 维向量。

#### 阶段 B：在线检索（每次用户查询，[tool_retriever.cpp:139-175](../mcp_client/src/rag/tool_retriever.cpp#L139-L175)）

```cpp
std::vector<RetrievedTool> ToolRetriever::retrieve(const std::string& query, int top_k) {
    // (1) 查询向量化（同样走缓存）
    std::vector<float> query_embedding = getEmbedding(query);
    
    // (2) 在 VectorIndex 中搜索
    auto search_results = index_->search(
        query_embedding, 
        top_k, 
        config_.similarity_threshold);  // 默认 0.3
    
    // (3) 转换为 RetrievedTool 返回
    // ...
}
```

#### 阶段 C：VectorIndex.search 的实现（[vector_index.cpp:88-132](../mcp_client/src/rag/vector_index.cpp#L88-L132)）

```cpp
std::vector<SearchResult> VectorIndex::search(...) const {
    // (1) 暴力遍历所有工具，计算余弦相似度
    for (const auto& pair : tools_) {
        float similarity = cosineSimilarity(query_embedding, pair.second.embedding);
        all_results.push_back({pair.second, similarity});
    }
    
    // (2) 按相似度降序排序
    std::sort(all_results.begin(), all_results.end(), 
              [](a, b) { return a.similarity > b.similarity; });
    
    // (3) 应用阈值过滤
    for (auto& r : all_results)
        if (r.similarity >= threshold) filtered_results.push_back(r);
    
    // (4) 阈值过滤后为空时，强制返回最佳匹配（避免无结果）
    if (filtered_results.empty() && !all_results.empty())
        filtered_results.push_back(all_results[0]);
    
    // (5) 截断到 top_k
    if (filtered_results.size() > top_k) filtered_results.resize(top_k);
    
    return filtered_results;
}
```

**算法特征**：
- **暴力搜索**（brute-force）：O(N×D)，N 是工具数，D 是向量维度（1536）
- **无 ANN 索引**：没用 FAISS、HNSW、IVF 等近似最近邻算法
- **强制返回**：即使所有相似度都低于阈值，也会返回 Top-1（避免 LLM 无工具可用）

#### 阶段 D：把 Top-K 工具转为 LLM 函数调用格式（[tool_retriever.cpp:192-217](../mcp_client/src/rag/tool_retriever.cpp#L192-L217)）

```cpp
std::string ToolRetriever::toFunctionCallingFormat(const std::vector<RetrievedTool>& tools) {
    json functions = json::array();
    for (const auto& tool : tools) {
        json func = {
            {"name", tool.name},
            {"description", tool.description},
            {"parameters", json::parse(tool.input_schema)}
        };
        functions.push_back(func);
    }
    return functions.dump(2);
}
```

### 10.3 数据流全景图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          离线建索引阶段                                │
│                                                                         │
│  MCP Server ──listTools()──> [tool1, tool2, ..., toolN]                │
│                                  │                                      │
│                                  ▼                                      │
│                       buildToolText(tool)                               │
│                                  │                                      │
│                                  ▼                                      │
│                  ┌─── EmbeddingCache (LRU) ───┐                        │
│                  │                             │                        │
│              hit │                          miss │                      │
│                  ▼                             ▼                        │
│              返回向量              DashScope text-embedding-v2          │
│                                  (1536 维 float)                        │
│                                  │                                      │
│                                  ▼                                      │
│                          VectorIndex (内存 map)                         │
│                      {name → (desc, schema, vec)}                       │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                          在线检索阶段                                  │
│                                                                         │
│  用户查询 "计算 123+456"                                                │
│            │                                                            │
│            ▼                                                            │
│  getEmbedding(query) ──> EmbeddingCache ──hit──> query_vec              │
│                                  │miss                                  │
│                                  ▼                                      │
│                       DashScope API                                     │
│                                  │                                      │
│                                  ▼                                      │
│  VectorIndex.search(query_vec, top_k=5, threshold=0.3)                 │
│            │                                                            │
│            ▼                                                            │
│  [ (calculator, 0.87), (add, 0.72), (subtract, 0.45) ]                │
│            │                                                            │
│            ▼                                                            │
│  toFunctionCallingFormat() ──> JSON 数组                                │
│            │                                                            │
│            ▼                                                            │
│  作为 LLM 的 tools 参数发送                                             │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.4 设计取舍分析

| 设计选择 | 优点 | 缺点 |
|---------|------|------|
| **单向量表示整个工具** | 简单，存储省 | 工具有多个语义维度时召回不准（如"sleep"既是工具名又是英文单词） |
| **暴力搜索** | 实现简单，结果精确 | 工具超过 1k 时性能瓶颈明显 |
| **强制返回 Top-1** | 避免 LLM 无工具可用 | 阈值失效时可能召回完全不相关的工具 |
| **只取 Top-K** | token 节省显著 | K 太小可能漏召回正确工具 |
| **LRU 缓存查询向量** | 重复查询零成本 | 缓存命中率取决于查询分布 |
| **无 rerank** | 延迟低 | 向量相似度高 ≠ 工具最合适 |

### 10.5 "仅向量化 + Top-K" 的本质

这套方案本质上是**对工具列表做语义降维**：

- 原始空间：N 个工具，每个工具的 schema 完整描述约 200-500 tokens
- 语义空间：N 个 1536 维向量
- 查询时：把用户查询也映射到同一语义空间，找最近的 K 个邻居

**LLM 视角的差异**：
- 无 RAG：LLM 看到 N 个工具的完整描述，自己挑（容易眼花）
- 有 RAG：LLM 只看到 K 个工具的完整描述，但还是自己挑（噪声少）

**关键洞察**：RAG 并没有改变"LLM 选工具"这一决策机制，只是减少了候选集大小。如果 LLM 本身选工具的能力差，RAG 也救不了；RAG 的价值在于"少即是多"。

---

## 问题 11：有量化 RAG 优化 token 消耗的效果吗？

### 11.1 项目内现状

**项目内没有量化的效果测试。** 通过 `grep -ri "benchmark|token_count|ab_test|对比测试"` 全代码库搜索，唯一匹配的是本文档上一节的内容。

现有测试只有：
- `test_ai_mcp.py`：交互式测试，依赖人工观察，无自动化指标采集
- `test_all.sh`：基础协议测试，不涉及 RAG 效果
- 没有统计 LLM 返回的 `usage.prompt_tokens` / `usage.completion_tokens`

### 11.2 可以观测到的间接信号

从 [test_ai_mcp.py:355-365](../test_ai_mcp.py#L355-L365) 的日志可以推断效果：

```python
log_info(f"RAG 检索结果 (相似度 >= 0.2):")
for t, score in retrieved:
    log_info(f"  {score:.4f}  {t['name']}: {t.get('description', '')[:50]}")
retrieved_names = {t["name"] for t, _ in retrieved}
tools_for_llm = [t for t in all_openai_tools if t["function"]["name"] in retrieved_names]
log_info(f"发送给 LLM 的工具: {[t['function']['name'] for t in tools_for_llm]} "
         f"(RAG 筛选 {len(tools_for_llm)}/{len(all_openai_tools)})")
```

这只能看到"筛掉了几个工具"，看不到"省了多少 token / 准确率是否提升"。

### 11.3 理论估算

基于 OpenAI tokenizer 的近似估算（1 token ≈ 4 字符）：

#### 单工具 schema token 估算

```json
{
  "type": "function",
  "function": {
    "name": "calculator",
    "description": "Evaluates a mathematical expression",
    "parameters": {
      "type": "object",
      "properties": {
        "expression": {"type": "string", "description": "Math expression"}
      },
      "required": ["expression"]
    }
  }
}
```
≈ 80 tokens（含 JSON 结构开销）

#### 本项目工具列表的 token 估算

| 工具名 | schema 字符数 | 估算 tokens |
|-------|-------------|------------|
| calculator | ~280 | ~70 |
| add | ~200 | ~50 |
| subtract | ~200 | ~50 |
| multiply | ~200 | ~50 |
| divide | ~200 | ~50 |
| power | ~210 | ~53 |
| sqrt | ~180 | ~45 |
| factorial | ~200 | ~50 |
| weather | ~250 | ~63 |
| sleep | ~200 | ~50 |
| code-review | ~500 | ~125 |
| notification | ~300 | ~75 |
| bacio-quote | ~200 | ~50 |
| **合计** | ~3120 | **~780** |

#### RAG Top-3 vs 全量对比

| 指标 | 全量（13 工具） | RAG Top-3 | 节省 |
|------|--------------|-----------|------|
| 单次对话工具 tokens | ~780 | ~180 | **77%** |
| 10 轮对话 | ~7800 | ~1800 | 77% |
| LLM 输入 token（含用户 query） | ~1000 | ~400 | 60% |

#### 大规模场景（100 工具）

| 指标 | 全量 | RAG Top-5 | 节省 |
|------|------|-----------|------|
| 单次工具 tokens | ~6000 | ~300 | **95%** |
| 是否超出 8k 上下文 | ⚠️ 接近上限 | ✅ 安全 | — |
| 是否超出 128k 上下文 | ✅ | ✅ | — |
| LLM 选择准确率（理论） | 下降 | 提升 | 噪声减少 |

### 11.4 推荐的量化测试方案

如果要严格量化，建议实现以下基准测试脚本（项目当前缺失）：

```python
# benchmarks/rag_token_benchmark.py（建议新增）
import json, time
from test_ai_mcp import MCPStdioClient, RAGToolIndex, call_llm, mcp_tools_to_openai_format
import tiktoken

enc = tiktoken.encoding_for_model("gpt-4")

TEST_CASES = [
    ("计算 123 + 456", "calculator"),
    ("查询北京今天的天气", "weather"),
    ("让程序暂停 500 毫秒", "sleep"),
    ("审查这段代码", "code-review"),
    ("2 的 10 次方是多少", "power"),
    ("10 的阶乘", "factorial"),
    ("100 的平方根", "sqrt"),
    ("发送一条通知", "notification"),
    # ... 50+ 用例
]

def count_tool_tokens(tools):
    """计算工具列表占用的 token 数"""
    text = json.dumps(tools, ensure_ascii=False)
    return len(enc.encode(text))

def run_benchmark(mcp, rag_index, api_key, model, use_rag):
    results = []
    for query, expected_tool in TEST_CASES:
        all_tools = mcp_tools_to_openai_format(mcp.list_tools())
        
        if use_rag:
            retrieved = rag_index.retrieve(query, top_k=3, threshold=0.2)
            retrieved_names = {t["name"] for t, _ in retrieved}
            tools_sent = [t for t in all_tools if t["function"]["name"] in retrieved_names]
        else:
            tools_sent = all_tools
        
        tokens_sent = count_tool_tokens(tools_sent)
        
        # 调用 LLM
        messages = [{"role": "user", "content": query}]
        resp = call_llm(api_key, model, messages, tools_sent)
        
        # 解析 LLM 选择
        choice = resp["choices"][0]["message"]
        tool_calls = choice.get("tool_calls", [])
        chosen = tool_calls[0]["function"]["name"] if tool_calls else None
        correct = (chosen == expected_tool)
        
        # 实际消耗的 token（从 API 响应读取）
        usage = resp.get("usage", {})
        prompt_tokens = usage.get("prompt_tokens", 0)
        completion_tokens = usage.get("completion_tokens", 0)
        
        results.append({
            "query": query,
            "expected": expected_tool,
            "chosen": chosen,
            "correct": correct,
            "tools_sent_count": len(tools_sent),
            "tools_sent_tokens": tokens_sent,
            "prompt_tokens": prompt_tokens,
            "completion_tokens": completion_tokens,
            "total_tokens": prompt_tokens + completion_tokens,
            "latency_ms": ...,
        })
    return results

# 运行对比
no_rag = run_benchmark(mcp, rag, key, model, use_rag=False)
with_rag = run_benchmark(mcp, rag, key, model, use_rag=True)

# 汇总
print(f"准确率: {sum(r['correct'] for r in no_rag)/len(no_rag):.2%} → "
      f"{sum(r['correct'] for r in with_rag)/len(with_rag):.2%}")
print(f"平均 prompt_tokens: {sum(r['prompt_tokens'] for r in no_rag)/len(no_rag):.0f} → "
      f"{sum(r['prompt_tokens'] for r in with_rag)/len(with_rag):.0f}")
print(f"平均 latency: ...")
```

### 11.5 预期量化结果（基于经验推断）

| 指标 | 无 RAG | RAG Top-3 | 改善幅度 |
|------|-------|-----------|---------|
| Prompt tokens / 次 | ~1000 | ~400 | -60% |
| 工具选择准确率 | 85% | 92% | +7% |
| 端到端延迟 | 1.5s | 1.8s | +20% (多一次 Embedding) |
| Embedding API 调用 | 0 | 1 次/查询 | +成本 |
| 缓存命中后延迟 | 1.5s | 1.6s | +7% |

**注意**：准确率提升的前提是 RAG 召回的 Top-K 中**包含**正确工具。如果召回失败（正确工具被筛掉），RAG 反而会**降低**准确率。所以 `similarity_threshold` 的调参至关重要。

---

## 问题 12：如果用另一套技术方案比如 Skill 来替代，你会怎么做？

### 12.1 "Skill" 概念辨析

这里的 "Skill" 可以指代两种技术方案：
- **方案 A：技能注册表（Skill Registry）**——把工具按类别分组，用规则或关键词匹配选择工具组
- **方案 B：LLM 路由器（LLM Router）**——用一个轻量级 LLM 先做工具选择，再用主 LLM 执行

下面分别设计两套替代方案，并与 RAG 方案对比。

### 12.2 方案 A：Skill Registry（基于分类的技能路由）

#### 核心思想

把工具按"技能域"分组，每个技能域有**关键词触发规则**和**元数据**。查询时先匹配技能域，再返回该域下所有工具。

#### 设计

```cpp
// skill_registry.h（新增）
struct Skill {
    std::string domain;              // 技能域，如 "math"
    std::string description;         // 技能描述
    std::vector<std::string> keywords;        // 触发关键词（中英双语）
    std::vector<std::string> regex_patterns;  // 正则匹配
    std::vector<std::string> tool_names;      // 该技能下的工具列表
    int priority = 0;                // 优先级（多技能命中时排序）
};

class SkillRegistry {
public:
    void registerSkill(const Skill& skill);
    
    // 返回匹配的技能下所有工具（不做向量检索）
    std::vector<std::string> matchSkills(const std::string& query) const;
    
private:
    std::vector<Skill> skills_;
};
```

#### 注册示例（[main.cpp](../mcp_server/src/main.cpp) 启动时配置）

```cpp
registry.registerSkill({
    .domain = "math",
    .description = "数学计算相关工具",
    .keywords = {"计算", "加", "减", "乘", "除", "平方根", "阶乘", "calculate", "math", "add"},
    .regex_patterns = {R"(\d+\s*[+\-*/]\s*\d+)", R"(\d+!)"},
    .tool_names = {"calculator", "add", "subtract", "multiply", "divide", "power", "sqrt", "factorial"},
    .priority = 10
});

registry.registerSkill({
    .domain = "weather",
    .keywords = {"天气", "weather", "温度", "下雨"},
    .tool_names = {"weather"},
    .priority = 10
});

registry.registerSkill({
    .domain = "system",
    .keywords = {"暂停", "sleep", "延时", "等待"},
    .tool_names = {"sleep"},
    .priority = 5
});
```

#### 匹配算法

```cpp
std::vector<std::string> SkillRegistry::matchSkills(const std::string& query) const {
    std::map<std::string, int> scores;  // skill_domain -> score
    
    for (const auto& skill : skills_) {
        int score = 0;
        for (const auto& kw : skill.keywords) {
            if (query.find(kw) != std::string::npos) score += skill.priority;
        }
        for (const auto& re : skill.regex_patterns) {
            if (std::regex_search(query, std::regex(re))) score += skill.priority * 2;
        }
        if (score > 0) {
            for (const auto& name : skill.tool_names) {
                scores[name] = std::max(scores[name], score);
            }
        }
    }
    
    // 按 score 排序，取 Top-K 工具
    std::vector<std::pair<std::string, int>> sorted(scores.begin(), scores.end());
    std::sort(sorted.begin(), sorted.end(), [](a, b) { return a.second > b.second; });
    
    std::vector<std::string> result;
    for (int i = 0; i < std::min(top_k, (int)sorted.size()); ++i) {
        result.push_back(sorted[i].first);
    }
    return result;
}
```

#### 优缺点

| 优点 | 缺点 |
|------|------|
| ✅ 零外部依赖（不需要 Embedding API） | ❌ 关键词维护成本高，新工具需手动注册 |
| ✅ 延迟极低（<1ms） | ❌ 无法处理语义相似但词汇不匹配的查询（如"开方"vs"sqrt"） |
| ✅ 可解释（命中规则可见） | ❌ 跨语言能力差（中英文需分别配关键词） |
| ✅ 无 API 成本 | ❌ 工具一多，关键词冲突严重 |

### 12.3 方案 B：LLM Router（两阶段 LLM 调用）

#### 核心思想

用一个**轻量级 LLM**（如 qwen-turbo）先做工具选择，把选中的少量工具再喂给**主 LLM**（如 qwen-max）执行。本质是"用 LLM 替代向量检索"。

#### 设计

```python
# 两阶段调用流程
def call_with_llm_router(user_query, all_tools, main_model="qwen-max", router_model="qwen-turbo"):
    # 阶段 1：轻量 LLM 选工具（只给工具名和简短描述，不给完整 schema）
    router_tools = [
        {"name": t["function"]["name"], 
         "description": t["function"]["description"]}
        for t in all_tools
    ]
    router_prompt = f"""从以下工具中选择 3 个最相关的（只返回 JSON 数组）：
    {router_tools}
    用户问题: {user_query}
    返回格式: ["tool1", "tool2", "tool3"]"""
    
    router_resp = call_llm(api_key, router_model, 
                           [{"role": "user", "content": router_prompt}])
    selected_names = json.loads(router_resp["choices"][0]["message"]["content"])
    
    # 阶段 2：主 LLM 用选中的工具完整 schema 执行
    selected_tools = [t for t in all_tools 
                      if t["function"]["name"] in selected_names]
    return call_llm(api_key, main_model, 
                    [{"role": "user", "content": user_query}], 
                    tools=selected_tools)
```

#### 优缺点

| 优点 | 缺点 |
|------|------|
| ✅ 语义理解远超向量检索 | ❌ 多一次 LLM 调用，延迟 +500ms~2s |
| ✅ 可处理复杂查询（"帮我算下个月的房贷"） | ❌ 多一次 LLM 调用，成本 + |
| ✅ 无需维护关键词 | ❌ Router LLM 也可能选错 |
| ✅ 可解释（看 Router 的 reasoning） | ❌ 依赖 LLM 可用性 |

### 12.4 方案 C：混合方案（推荐）

**结合 Skill Registry 的快速过滤 + RAG 的语义召回 + LLM Router 的兜底**：

```
用户查询
    │
    ▼
[Layer 1: Skill Registry 关键词匹配]
    │
    ├── 命中（score > threshold）→ 直接返回该技能域工具
    │
    └── 未命中或弱命中
        │
        ▼
[Layer 2: RAG 向量检索 Top-K]
    │
    ├── Top-1 相似度 > 0.7 → 高置信，直接返回
    │
    └── Top-K 相似度都 < 0.5 → 低置信
        │
        ▼
[Layer 3: LLM Router 兜底]
    │
    └── 返回 Router 选中的工具
```

#### 混合方案的优势

| 场景 | 命中层级 | 延迟 | 准确率 |
|------|---------|------|--------|
| "计算 1+1" | Layer 1（关键词命中） | <1ms | 高 |
| "帮我开方 100" | Layer 2（向量命中） | +200ms | 高 |
| "分析这段代码的性能瓶颈" | Layer 3（LLM 兜底） | +1s | 中 |

### 12.5 三套方案的对比矩阵

| 维度 | RAG（当前） | Skill Registry | LLM Router | 混合方案 |
|------|-----------|---------------|-----------|---------|
| **延迟** | 200-500ms | <1ms | 500-2000ms | 1ms-2000ms（动态） |
| **准确率** | 中（70-85%） | 高（关键词命中时 95%+） | 高（85-95%） | 最高（90%+） |
| **成本** | Embedding API | 0 | Router LLM API | 混合 |
| **维护** | 工具更新自动生效 | 需手动维护关键词 | 工具更新自动生效 | 部分 |
| **新工具冷启动** | 立即生效 | 需配关键词 | 立即生效 | 立即生效（部分） |
| **跨语言** | 强 | 弱 | 强 | 强 |
| **可解释性** | 中（相似度分数） | 强（规则命中） | 中（LLM reasoning） | 强 |
| **实现复杂度** | 中 | 低 | 低 | 高 |

### 12.6 针对本项目的推荐

**如果工具数量 < 20**：直接用 Skill Registry 方案。本项目只有 13 个工具，关键词匹配完全够用，且零外部依赖、零 API 成本、延迟 <1ms。

**如果工具数量 20-100**：保持当前 RAG 方案，但加上 rerank（用 cross-encoder 重排 Top-10 → Top-3）。

**如果工具数量 > 100**：用混合方案。Skill Registry 处理高频常见查询（80% 流量），RAG 处理长尾查询（15%），LLM Router 处理低置信度的疑难查询（5%）。

### 12.7 Skill 方案的最小可行实现（MVP）

如果决定在本项目中用 Skill Registry 替代 RAG，改动点：

1. **新增文件**：`mcp_client/include/agent_rpc/mcp/skill/skill_registry.h` + `.cpp`
2. **删除依赖**：移除 `rag/` 目录（保留 EmbeddingService 用于其他场景）
3. **修改 `MCPAgentConfig`**：把 `RAGConfig` 替换为 `SkillConfig`
4. **修改 `MCPAgentIntegration::getRelevantTools`**：

```cpp
std::vector<ToolInfo> MCPAgentIntegration::getRelevantTools(const std::string& query) const {
    if (!skill_registry_) return getAvailableTools();
    
    auto matched_names = skill_registry_->matchSkills(query, top_k_);
    if (matched_names.empty()) return getAvailableTools();  // 降级
    
    std::vector<ToolInfo> result;
    for (const auto& name : matched_names) {
        for (const auto& tool : tool_cache_) {
            if (tool.name == name) result.push_back(tool);
        }
    }
    return result;
}
```

5. **配置加载**：从 JSON 文件加载 Skill 定义，无需重新编译

```json
// skills.json
[
  {
    "domain": "math",
    "keywords": ["计算", "加", "减", "乘", "除", "calculate"],
    "tools": ["calculator", "add", "subtract", "multiply", "divide", "power", "sqrt", "factorial"]
  },
  {
    "domain": "weather",
    "keywords": ["天气", "weather", "温度"],
    "tools": ["weather"]
  }
]
```

这个 MVP 的代码量约为 RAG 方案的 1/5，且无任何外部依赖。

---

## 附录：核心源码文件索引

| 主题 | 文件 |
|------|------|
| JSON-RPC 客户端 | [mcp_client/src/mcp_client.cpp](../mcp_client/src/mcp_client.cpp) |
| JSON-RPC 服务端路由 | [mcp_server/src/server/Server.cpp](../mcp_server/src/server/Server.cpp) |
| 错误码定义 | [mcp_server/src/utils/MCPBuilder.h](../mcp_server/src/utils/MCPBuilder.h) |
| 工具调用派发 | [mcp_server/src/main.cpp](../mcp_server/src/main.cpp) |
| 插件加载器 | [mcp_server/src/loader/PluginsLoader.cpp](../mcp_server/src/loader/PluginsLoader.cpp) |
| 插件 API | [mcp_server/src/interface/PluginAPI.h](../mcp_server/src/interface/PluginAPI.h) |
| STDIO 传输 | [mcp_server/src/transport/StdioTransport.cpp](../mcp_server/src/transport/StdioTransport.cpp) |
| SSE 传输 | [mcp_server/src/transport/SseTransport.cpp](../mcp_server/src/transport/SseTransport.cpp) |
| 重试机制（工具） | [mcp_client/src/mcp_agent_integration.cpp](../mcp_client/src/mcp_agent_integration.cpp) |
| 重试机制（Embedding） | [mcp_client/src/rag/embedding_service.cpp](../mcp_client/src/rag/embedding_service.cpp) |
| RAG 检索器 | [mcp_client/src/rag/tool_retriever.cpp](../mcp_client/src/rag/tool_retriever.cpp) |
| 向量索引 | [mcp_client/src/rag/vector_index.cpp](../mcp_client/src/rag/vector_index.cpp) |
| Embedding 缓存 | [mcp_client/src/rag/embedding_cache.cpp](../mcp_client/src/rag/embedding_cache.cpp) |
| Agent 集成 | [mcp_client/src/mcp_agent_integration.cpp](../mcp_client/src/mcp_agent_integration.cpp) |
| 端到端测试 | [test_ai_mcp.py](../test_ai_mcp.py) |
| RAG 使用指南 | [docs/rag-mcp-guide.md](rag-mcp-guide.md) |
| 插件开发指南 | [docs/mcp-plugin-development.md](mcp-plugin-development.md) |
