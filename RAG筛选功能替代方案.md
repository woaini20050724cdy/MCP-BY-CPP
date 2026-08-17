# RAG-MCP 工具筛选替代实现方案

## 概述

本文档针对项目当前 MCP 模块中用于工具筛选的 RAG 实现进行分析，并给出若干替代方案，供在不同工具规模、部署环境、性能要求下选型参考。

> 阅读本文前建议先阅读 [rag-mcp-guide.md](./rag-mcp-guide.md) 与 [MCP模块问题整理.md](../MCP模块问题整理.md) 第 8~10 节。

---

## 一、当前实现定位

当前 RAG 本质上是「**Embedding + 余弦相似度 Top-K 暴力搜索**」的最简 Retrieve 环节，应用于工具筛选场景，而非完整 RAG 流水线。

### 1.1 组件构成

| 组件 | 文件 | 职责 |
|------|------|------|
| `EmbeddingService` | [mcp/include/agent_rpc/mcp/rag/embedding_service.h](../mcp/include/agent_rpc/mcp/rag/embedding_service.h) | 调用阿里 DashScope `text-embedding-v2`（1536 维），带指数退避重试 |
| `EmbeddingCache` | [mcp/include/agent_rpc/mcp/rag/embedding_cache.h](../mcp/include/agent_rpc/mcp/rag/embedding_cache.h) | LRU 缓存，TTL=3600s |
| `VectorIndex` | [mcp/src/rag/vector_index.cpp](../mcp/src/rag/vector_index.cpp) | 内存 `unordered_map` + 遍历算余弦相似度，O(N) 暴力搜索 |
| `ToolRetriever` | [mcp/src/rag/tool_retriever.cpp](../mcp/src/rag/tool_retriever.cpp) | `buildToolText` 拼接 name+description+参数名作为向量化文本 |

### 1.2 工作流程

```
建索引阶段（启动时一次性）:
  for tool in tools:
      text = buildToolText(tool)        // name + description + 参数名
      vec  = EmbeddingService.embed(text)
      VectorIndex.addTool({tool, vec})

检索阶段（每次用户查询）:
  q_vec = EmbeddingService.embed(query)
  results = VectorIndex.search(q_vec, top_k=5, threshold=0.3)
```

### 1.3 核心瓶颈

| 瓶颈 | 描述 |
|------|------|
| 强依赖外部 API | 网络抖动直接拖慢首次查询 +200~500ms；Key 管理与降级逻辑复杂 |
| 暴力搜索 O(N×D) | 工具数到几千就成瓶颈；当前 `unordered_map` 全量遍历计算余弦 |
| 单路召回 | 无 rerank / 混合检索，召回率受文本短、跨语言影响 |
| `text_type` 误用 | 建索引与查询都用 `query`，违反最佳实践（详见 [MCP模块问题整理.md#9.3](../MCP模块问题整理.md)）|
| 文本过短 | 仅 name + description + 参数名，缺少使用示例 |

---

## 二、替代方案

按「是否依赖向量 / 是否依赖外部 API」分为五类，按推荐度排序。

---

### 方案 A：本地 Embedding + ANN 索引（推荐，平滑替换）

**思路**：保留向量检索架构，把外部 API 换成本地模型，把暴力搜索换成近似最近邻（ANN）。

| 替换点 | 原 | 新 |
|------|---|---|
| 向量化 | DashScope API | 本地模型：`bge-small-zh`（512 维）/ `gte-small`（ONNX，CPU 可跑）|
| 索引 | `unordered_map` 遍历 | HNSW（`hnswlib`，C++ 原生）或 IVF-PQ（`faiss`）|
| 缓存 | LRU | 保留 |

**架构示意**：

```
┌──────────────────────────────────────────────────┐
│                  ToolRetriever                   │
│  ┌────────────────────────────────────────────┐  │
│  │              retrieve(query)               │  │
│  └────────────────────────────────────────────┘  │
│                       │                          │
│         ┌─────────────┼─────────────┐            │
│         ▼             ▼             ▼            │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐    │
│  │  Local     │ │   HNSW     │ │  LRU Cache │    │
│  │ Embedding  │ │   Index    │ │ (可选)     │    │
│  │ (ONNX)     │ │ (hnswlib)  │ │            │    │
│  └────────────┘ └────────────┘ └────────────┘    │
└──────────────────────────────────────────────────┘
```

**优点**：
- 零网络延迟，首次查询从 +500ms 降到 <10ms
- 无 API 费用、无 Key 管理、无降级逻辑
- HNSW 在 1 万工具规模下查询 <1ms，召回率 >95%
- 完全离线，可打包部署

**代价**：
- 增加二进制体积（ONNX 模型约 50MB）
- CPU 占用略增（向量化时）
- 模型更新需要重新打包

**实现位置**：
- 替换 [embedding_service.cpp](../mcp/src/rag/embedding_service.cpp) 的 `sendPostRequest`，改用 `onnxruntime` 推理
- `VectorIndex` 内部用 `hnswlib::HierarchicalNSW` 替换 `unordered_map`
- `ToolRetriever` 对外接口不变

---

### 方案 B：混合检索（Hybrid Search: BM25 + 向量）

**思路**：当前只走向量召回，对短文本 / 术语不友好。加入稀疏检索做互补。

```
用户 query
   ├── BM25 (关键词 / 术语精确匹配) ──┐
   └── 向量检索 (语义匹配)            ──┤
                                       ▼
                          RRF 融合 (Reciprocal Rank Fusion)
                                       ▼
                                    Top-K
```

**优点**：
- 工具名 / 参数名是强关键词信号（如 `calculator`、`send_email`），BM25 对这种精确匹配远胜向量
- 跨语言问题缓解（关键词命中不受语言影响）
- 不需要 rerank 模型，RRF 是无监督融合

**实现要点**：
- 稀疏索引：`Tantivy`（Rust，有 C FFI）或自建倒排表（工具数少时直接 `std::map<token, vector<tool_id>>`）
- 融合公式：`score = 1/(60+rank_bm25) + 1/(60+rank_vec)`

**适用场景**：工具描述规范、命名清晰的项目。比纯向量方案在 Top-3 准确率上通常提升 10~20%。

---

### 方案 C：LLM 路由 / 函数调用自身筛选（无索引）

**思路**：完全去掉离线索引，让一个轻量 LLM 先做「工具路由」决策。

#### 变体 C1：两阶段 LLM 路由

```
Stage 1: 把所有工具的 name + 一句话描述（每个约 10 token）发给小模型
         prompt: "用户问：{query}，从下列工具中选最多 3 个：[add:加法, calc:计算器, ...]"
         小模型返回 tool_name 列表
Stage 2: 只把选中的工具的完整 schema 发给主 LLM 做函数调用
```

#### 变体 C2：工具分类树

```
预先把工具按域分类（数学类、文件类、网络类…）
Stage 1: 小模型先选类别 → 缩小候选集到 10 个以内
Stage 2: 主 LLM 在候选集内函数调用
```

**优点**：
- 零索引构建成本，工具增删即时生效
- 小模型（如 Qwen-7B / GLM-4-Flash）单次路由 <100ms，成本极低
- 天然支持模糊意图（如「帮我搞定这个数」也能路由）

**代价**：
- 引入新的 LLM 调用延迟和成本
- 强依赖网络（比 Embedding API 更依赖）
- 100+ 工具时 Stage 1 的 prompt 也会变长

**适用场景**：工具数 <50、对实时性要求不高、已有廉价 LLM 通道的项目。

---

### 方案 D：基于标签 / 分类的规则路由（最轻量）

**思路**：工具注册时人工 / 半自动打标签，检索时按标签过滤。

```cpp
struct ToolInfo {
    std::string name;
    std::string description;
    std::vector<std::string> tags;     // 新增：{"math","arithmetic"}
    std::string category;               // 新增："calculator"
    // ...
};

// 查询时
auto candidates = filterByTags(all_tools, extractTags(query));
```

**优点**：
- 实现成本最低，几十行代码
- 零延迟、零外部依赖、零成本
- 100% 可解释、可调试
- 工具少（<30）时准确率最高

**代价**：
- 标签需要人工维护，工具多了维护成本上升
- 无法处理语义模糊的查询
- `extractTags(query)` 本身又是个问题（可用关键词词典或小模型）

**适用场景**：工具数量稳定在几十个以内、领域固定的内部系统。这其实也是当前项目 8 个工具规模下最务实的方案——[MCP模块问题整理.md#8.4](../MCP模块问题整理.md) 显示 RAG 把 8 个工具筛到 3 个，收益有限。

---

### 方案 E：学习型路由（历史调用日志训练）

**思路**：记录 `(query, selected_tool, success)` 三元组，训练一个轻量分类器。

- 特征：query 的 TF-IDF 向量 + 工具的 TF-IDF 向量 → 拼接
- 模型：LightGBM / 逻辑回归（甚至内积打分）
- 在线推理：对每个工具打分，取 Top-K

**优点**：
- 越用越准，能学到用户特定习惯
- 推理零外部依赖（模型 <1MB）

**代价**：
- 冷启动期没有数据
- 需要日志收集基础设施
- 工具变更需要重训

**适用场景**：长期运行、调用量大、用户固定的生产系统。

---

## 三、方案对比

| 方案 | 首次延迟 | 工具数上限 | 外部依赖 | 实现复杂度 | 推荐度 |
|------|---------|-----------|---------|-----------|-------|
| 当前（向量 API） | +500ms | ~1k | DashScope | 中 | 基线 |
| **A 本地 Embedding + HNSW** | <10ms | 100k+ | 无 | 中高 | ★★★★★ |
| **B BM25 + 向量混合** | +10ms | 10k | 可选 | 中 | ★★★★ |
| C LLM 路由 | +100ms | ~50 | LLM API | 低 | ★★★ |
| D 标签规则 | <1ms | ~50 | 无 | 极低 | ★★★（小规模）|
| E 学习型 | <5ms | 不限 | 日志系统 | 高 | ★★（长期）|

---

## 四、选型建议

结合本项目实际工具规模与演进路径，推荐分阶段落地：

### 4.1 短期（当前 8 工具规模）

直接采用 **方案 D（标签规则）**。RAG 对 8 个工具的筛选是杀鸡用牛刀。
- 改动点：[mcp/src/mcp_agent_integration.cpp](../mcp/src/mcp_agent_integration.cpp) 的 `getRelevantTools` 改成按 tag 过滤
- 工作量：几十行代码，1~2 个文件

### 4.2 中期（工具扩展到几十 ~ 几百）

采用 **方案 A（本地 Embedding + HNSW）**。这是对当前架构改动最小、收益最大的方案：
- 消除外部 API 依赖（DashScope）
- 消除 O(N) 暴力搜索瓶颈
- `ToolRetriever` 对外接口不变，可平滑替换内部实现

### 4.3 长期（工具上千、跨领域）

在方案 A 基础上叠加 **方案 B 的 BM25** 做混合检索，解决短文本和术语精确匹配问题。
- 此时可考虑引入 rerank 模型（如 `bge-reranker`）做精排
- 若有调用日志积累，可并行试点 **方案 E** 做个性化优化

### 4.4 单一选型建议

如果只能选一个，**方案 A** 是最佳平衡点：保留向量检索的语义能力，又消除了当前实现最痛的两个问题——外部 API 依赖和 O(N) 搜索。

---

## 五、参考实现要点

### 5.1 方案 A 关键代码骨架

```cpp
// embedding_service.cpp 内部替换为本地推理
class EmbeddingService {
    std::unique_ptr<Ort::Session> session_;  // ONNX Runtime
public:
    std::vector<float> embed(const std::string& text) {
        auto tokens = tokenizer_.encode(text);
        auto tensor = buildInputTensor(tokens);
        auto output = session_->Run({}, {"last_hidden_state"}, tensor);
        return poolOutput(output);  // mean pooling
    }
};

// vector_index.cpp 内部替换为 HNSW
class VectorIndex {
    std::unique_ptr<hnswlib::HierarchicalNSW<float>> index_;
public:
    void addTool(const IndexedTool& tool) {
        index_->addPoint(tool.embedding.data(), tool_id_);
    }
    std::vector<SearchResult> search(
        const std::vector<float>& q, int top_k, float threshold) {
        auto result = index_->searchKnn(q.data(), top_k);
        // 转换并过滤阈值
    }
};
```

### 5.2 方案 D 关键代码骨架

```cpp
// mcp_agent_integration.cpp
std::vector<ToolInfo> MCPAgentIntegration::getRelevantTools(
    const std::string& query) const {
    auto tags = extractTags(query);  // 关键词词典匹配
    std::vector<ToolInfo> result;
    for (const auto& tool : tool_cache_) {
        if (hasIntersection(tags, tool.tags)) {
            result.push_back(tool);
        }
    }
    // 命中数过少时降级返回全部
    return result.empty() ? tool_cache_ : result;
}
```

---

## 六、相关文档

- [RAG-MCP 使用指南](./rag-mcp-guide.md)
- [MCP 模块问题整理](../MCP模块问题整理.md)（第 8~10 节为 RAG 分析）
- [架构设计](./architecture.md)
