# RAG-MCP 混合检索改进设计

> 本文档落地「方案 A（本地 Embedding）+ 方案 B（Hybrid Retrieval 混合检索）」的组合设计，
> 并附录与 Claude Code 四层检索架构的对比评估，说明为何混合检索方案更适合本项目。

## 1. 背景与动机

### 1.1 现状回顾

当前 RAG-MCP 筛选链路（见 [rag-mcp-guide.md](./rag-mcp-guide.md)）：

```
用户 query → DashScope 在线 Embedding API → VectorIndex 暴力遍历余弦相似度 → Top-K
```

### 1.2 核心痛点

| 痛点 | 现状 | 影响 |
|------|------|------|
| 强在线依赖 | 每次查询/索引都打 DashScope API | 延迟百毫秒级、有成本、可用性受外网影响 |
| 单路召回 | 仅 dense vector | 精确工具名/关键词命中场景召回率低 |
| 暴力遍历 | `VectorIndex::search` O(N×D) | 工具数 >200 时劣化 |
| 缓存策略不合理 | 工具向量与查询向量混用 LRU+TTL | 工具向量稳定却每次重启重算 |
| 无完整性校验 | 持久化只存 version | 换模型/改描述后复用过期向量 |

### 1.3 改进目标

- **延迟**：单次检索 < 5ms（本地推理 + 内存检索）
- **成本**：零在线 API 调用（工具向量）/ 极低（查询向量本地推理）
- **可用性**：完全离线可用
- **精度**：精确命中 + 语义召回双提升

## 2. 总体架构

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          ToolRetriever (改造后)                          │
│                                                                          │
│   retrieve(query)                                                        │
│        │                                                                 │
│        ├───────────────────────┬─────────────────────────┐               │
│        ▼                       ▼                         ▼               │
│  ┌──────────────┐      ┌──────────────┐        ┌──────────────┐        │
│  │  Dense 路    │      │  Sparse 路   │        │  Schema 预过滤 │        │
│  │ (本地向量)   │      │ (BM25/TF-IDF)│        │ (参数类型匹配)│        │
│  └──────┬───────┘      └──────┬───────┘        └──────┬───────┘        │
│         │                     │                       │                 │
│         │     RRF 融合         │                       │                 │
│         └──────────┬──────────┘                       │                 │
│                    ▼                                   │                 │
│           ┌────────────────┐                           │                 │
│           │  Top-N 候选集  │◄──────────────────────────┘                 │
│           │   (N=20)       │                                             │
│           └───────┬────────┘                                             │
│                   │                                                     │
│                   ▼                                                     │
│           ┌────────────────┐                                             │
│           │  Rerank 精排   │ (可选, cross-encoder / LLM)                │
│           └───────┬────────┘                                             │
│                   │                                                     │
│                   ▼                                                     │
│           ┌────────────────┐                                             │
│           │  Top-K 最终结果 │                                            │
│           └────────────────┘                                             │
└──────────────────────────────────────────────────────────────────────────┘

Embedding 服务层（方案 A）:
┌──────────────────────────────────────────────────────────────────────────┐
│                   IEmbeddingService (抽象接口)                            │
│   ┌──────────────────────┐        ┌──────────────────────────┐           │
│   │ LocalEmbeddingService │        │ DashScopeEmbeddingService│          │
│   │ (ONNX Runtime, 默认)  │        │ (保留, 在线降级备选)      │          │
│   │ bge-small-zh / MiniLM │        │ text-embedding-v2        │          │
│   └──────────────────────┘        └──────────────────────────┘           │
└──────────────────────────────────────────────────────────────────────────┘

缓存层（拆分）:
┌──────────────────────────────────────────────────────────────────────────┐
│  ToolEmbeddingStore        │  QueryEmbeddingCache                         │
│  (工具向量, 持久化, content_hash 校验) │  (查询向量, LRU+TTL)              │
└──────────────────────────────────────────────────────────────────────────┘
```

## 3. 详细设计

### 3.1 方案 A：本地 Embedding 服务

#### 3.1.1 抽象接口

新增 `IEmbeddingService` 接口，解耦具体实现：

```cpp
// mcp/include/agent_rpc/mcp/rag/i_embedding_service.h
#pragma once
#include <string>
#include <vector>

namespace agent_rpc::mcp::rag {

class IEmbeddingService {
public:
    virtual ~IEmbeddingService() = default;
    virtual std::vector<float> embed(const std::string& text) = 0;
    virtual std::vector<std::vector<float>> embedBatch(
        const std::vector<std::string>& texts) = 0;
    virtual std::string modelName() const = 0;
    virtual int dimension() const = 0;
    virtual bool isLocal() const = 0;  // 本地/在线标识
};

} // namespace
```

#### 3.1.2 LocalEmbeddingService 实现

```cpp
// mcp/include/agent_rpc/mcp/rag/local_embedding_service.h
#pragma once
#include "i_embedding_service.h"
#include <onnxruntime_cxx_api.h>
#include <memory>
#include <mutex>

namespace agent_rpc::mcp::rag {

struct LocalEmbeddingConfig {
    std::string model_path;          // ONNX 模型文件路径
    std::string tokenizer_path;      // tokenizer 目录
    std::string model_name = "bge-small-zh-v1.5";
    int dimension = 512;
    int max_seq_length = 512;
    int batch_size = 32;
    bool mean_pooling = true;        // BGE/E5 系列需 mean pooling + 归一化
    bool normalize = true;
};

class LocalEmbeddingService : public IEmbeddingService {
public:
    explicit LocalEmbeddingService(const LocalEmbeddingConfig& config);
    ~LocalEmbeddingService() = default;

    std::vector<float> embed(const std::string& text) override;
    std::vector<std::vector<float>> embedBatch(
        const std::vector<std::string>& texts) override;
    std::string modelName() const override { return config_.model_name; }
    int dimension() const override { return config_.dimension; }
    bool isLocal() const override { return true; }

private:
    // tokenization (简易实现或集成 sentencepiece)
    std::vector<std::vector<int64_t>> tokenize(const std::vector<std::string>& texts);
    // 后处理: mean pooling + L2 normalize
    std::vector<float> postProcess(const float* output, int seq_len);

    LocalEmbeddingConfig config_;
    std::unique_ptr<Ort::Env> env_;
    std::unique_ptr<Ort::Session> session_;
    std::mutex infer_mutex_;  // ONNX Runtime session 非线程安全
};

} // namespace
```

#### 3.1.3 推荐模型选型

| 模型 | 维度 | 大小 | 语言 | CPU 延迟 | 适用场景 |
|------|------|------|------|---------|---------|
| `bge-small-zh-v1.5` | 512 | ~95MB | 中文 | ~1ms/句 | **本项目首选** |
| `bge-base-zh-v1.5` | 768 | ~400MB | 中文 | ~3ms/句 | 精度优先 |
| `multilingual-e5-small` | 384 | ~120MB | 多语言 | ~1ms/句 | 中英混合 |
| `all-MiniLM-L6-v2` | 384 | ~22MB | 英文 | <1ms/句 | 纯英文极致轻量 |
| `bge-m3` | 1024 | ~2.3GB | 多语言 | ~10ms/句 | 稠密+稀疏一体（高级选项） |

**本项目默认推荐 `bge-small-zh-v1.5`**：中文场景、512 维足够区分 13 个工具、CPU 亚毫秒级推理。

#### 3.1.4 现有 EmbeddingService 改造

```cpp
// 现有 EmbeddingService 重命名为 DashScopeEmbeddingService, 实现新接口
class DashScopeEmbeddingService : public IEmbeddingService {
public:
    // ... 保留现有实现, 补充 modelName()/dimension()/isLocal()=false
};
```

#### 3.1.5 配置扩展

```cpp
// RetrieverConfig 增加字段
struct RetrieverConfig {
    enum class EmbeddingProvider { Local, DashScope };
    EmbeddingProvider provider = EmbeddingProvider::Local;  // 默认本地

    LocalEmbeddingConfig local_embedding_config;  // 本地模型配置
    EmbeddingConfig embedding_config;             // 在线模型配置（降级用）
    // ... 其余字段不变
};
```

```bash
# 环境变量配置
export RAG_EMBEDDING_PROVIDER=local
export RAG_LOCAL_MODEL_PATH=/path/to/bge-small-zh-v1.5.onnx
export RAG_LOCAL_TOKENIZER_PATH=/path/to/tokenizer
```

### 3.2 方案 B：Hybrid Retrieval 混合检索

#### 3.2.1 关键词索引

新增 `KeywordIndex` 类，支持 BM25 评分：

```cpp
// mcp/include/agent_rpc/mcp/rag/keyword_index.h
#pragma once
#include "vector_index.h"
#include <unordered_map>
#include <unordered_set>
#include <map>

namespace agent_rpc::mcp::rag {

class KeywordIndex {
public:
    // 索引管理
    void addTool(const IndexedTool& tool);
    bool removeTool(const std::string& tool_name);
    void clear();

    // BM25 搜索, 返回 (tool_name, score) 列表
    struct KeywordSearchResult {
        std::string tool_name;
        float score;
    };
    std::vector<KeywordSearchResult> search(
        const std::string& query, int top_k) const;

    size_t size() const { return doc_count_; }

private:
    // 简易中文分词 (按字符 + 工具名分词 + 空白分词)
    std::vector<std::string> tokenize(const std::string& text) const;

    // 倒排索引: term -> {doc_name -> term_freq}
    std::unordered_map<std::string,
        std::unordered_map<std::string, int>> inverted_index_;

    // 文档长度 (token 数)
    std::unordered_map<std::string, size_t> doc_lengths_;
    size_t doc_count_ = 0;
    size_t avg_doc_length_ = 0;

    // BM25 参数
    const float k1_ = 1.5f;
    const float b_ = 0.75f;

    float bm25Score(const std::string& term, const std::string& doc_name,
                    int tf, int df) const;
};

} // namespace
```

#### 3.2.2 RRF 融合

```cpp
// mcp/include/agent_rpc/mcp/rag/hybrid_retriever.h
#pragma once
#include "vector_index.h"
#include "keyword_index.h"
#include <algorithm>

namespace agent_rpc::mcp::rag {

struct HybridConfig {
    int dense_top_n = 20;       // 稠密召回数量
    int sparse_top_n = 20;      // 稀疏召回数量
    int final_top_k = 5;        // 最终返回数量
    float rrf_k = 60.0f;        // RRF 常数
    bool enable_sparse = true;  // 是否启用稀疏路（可关闭降级为纯 dense）
    bool enable_schema_filter = true;  // 是否启用 schema 预过滤
};

class HybridRetriever {
public:
    HybridRetriever(VectorIndex& dense_index, KeywordIndex& sparse_index,
                    const HybridConfig& config);

    struct HybridResult {
        std::string tool_name;
        float fused_score;
        float dense_score;
        float sparse_score;
    };

    std::vector<HybridResult> retrieve(
        const std::vector<float>& query_embedding,
        const std::string& query_text,
        int top_k);

private:
    // RRF (Reciprocal Rank Fusion) 融合
    // score(d) = Σ 1/(k + rank_i(d))
    std::vector<HybridResult> fuseWithRRF(
        const std::vector<SearchResult>& dense_results,
        const std::vector<KeywordIndex::KeywordSearchResult>& sparse_results);

    VectorIndex& dense_index_;
    KeywordIndex& sparse_index_;
    HybridConfig config_;
};

} // namespace
```

#### 3.2.3 RRF 融合算法

```cpp
std::vector<HybridResult> HybridRetriever::fuseWithRRF(
    const std::vector<SearchResult>& dense_results,
    const std::vector<KeywordIndex::KeywordSearchResult>& sparse_results) {

    std::unordered_map<std::string, HybridResult> score_map;

    // Dense 路: rank 从 1 开始
    for (size_t i = 0; i < dense_results.size(); ++i) {
        const auto& r = dense_results[i];
        float rrf_score = 1.0f / (config_.rrf_k + i + 1);
        score_map[r.tool.name].fused_score += rrf_score;
        score_map[r.tool.name].dense_score = r.similarity;
        score_map[r.tool.name].tool_name = r.tool.name;
    }

    // Sparse 路
    for (size_t i = 0; i < sparse_results.size(); ++i) {
        const auto& r = sparse_results[i];
        float rrf_score = 1.0f / (config_.rrf_k + i + 1);
        score_map[r.tool_name].fused_score += rrf_score;
        score_map[r.tool_name].sparse_score = r.score;
        score_map[r.tool_name].tool_name = r.tool_name;
    }

    // 排序取 Top-K
    std::vector<HybridResult> results;
    results.reserve(score_map.size());
    for (auto& [name, hr] : score_map) results.push_back(hr);

    std::sort(results.begin(), results.end(),
        [](const auto& a, const auto& b) { return a.fused_score > b.fused_score; });

    if (static_cast<int>(results.size()) > config_.final_top_k) {
        results.resize(config_.final_top_k);
    }
    return results;
}
```

#### 3.2.4 Schema 预过滤（可选增强）

利用 `input_schema` 的参数类型做硬过滤，缩小候选集：

```cpp
// 从 query 抽取实体类型
struct QueryEntityTypes {
    bool has_number = false;
    bool has_string = false;
    bool has_date = false;
    bool has_location = false;
    bool has_filepath = false;
};
QueryEntityTypes extractEntityTypes(const std::string& query);

// 工具的期望参数类型集合
struct ToolParamSignature {
    std::vector<std::string> param_types;  // ["number", "number"] for add
};
ToolParamSignature extractToolSignature(const std::string& input_schema);

// 过滤: query 期望类型与工具签名不兼容的工具剔除
// 例如 query 只有 string, 工具要求 (number, number) -> 降权或剔除
```

### 3.3 ToolRetriever 改造

```cpp
class ToolRetriever {
public:
    // retrieve 改为调用 HybridRetriever
    std::vector<RetrievedTool> retrieve(const std::string& query, int top_k);

private:
    // 替换原成员
    std::unique_ptr<IEmbeddingService> embedding_service_;  // 接口而非具体类
    std::unique_ptr<ToolEmbeddingStore> tool_embedding_store_;  // 工具向量持久化
    std::unique_ptr<QueryEmbeddingCache> query_cache_;          // 查询向量 LRU
    std::unique_ptr<VectorIndex> dense_index_;
    std::unique_ptr<KeywordIndex> sparse_index_;
    std::unique_ptr<HybridRetriever> hybrid_retriever_;
};
```

### 3.4 缓存层拆分

| 缓存 | 用途 | 策略 | 持久化 |
|------|------|------|--------|
| `ToolEmbeddingStore` | 工具向量（稳定） | content_hash 校验，命中即用 | 磁盘文件 |
| `QueryEmbeddingCache` | 查询向量（多变） | LRU + TTL | 仅内存 |

```cpp
// 工具向量持久化, 带 content_hash 校验
class ToolEmbeddingStore {
public:
    // 查询: tool_name + content_hash 命中才返回
    std::optional<std::vector<float>> get(
        const std::string& tool_name,
        const std::string& content_hash) const;

    void put(const std::string& tool_name, const std::string& content_hash,
             const std::vector<float>& embedding);

    bool loadFromFile(const std::string& path, const std::string& expected_model);
    bool saveToFile(const std::string& path) const;
};

// content_hash 计算: SHA-256(name + description + input_schema)
std::string computeContentHash(const ToolInfo& tool);
```

### 3.5 端到端检索流程

```
retrieve("用 calculator 算 2+3")
  │
  ├─ 1. 查询向量获取
  │   └─ QueryEmbeddingCache 命中?
  │       ├─ 命中: 直接用
  │       └─ 未命中: LocalEmbeddingService.embed(query) → 存入 cache
  │
  ├─ 2. Dense 路: VectorIndex.search(query_vec, top_n=20)
  │   └─ 返回 Top-20 (tool_name, similarity)
  │
  ├─ 3. Sparse 路: KeywordIndex.search("用 calculator 算 2+3", top_n=20)
  │   └─ BM25 评分, "calculator" 关键词强命中
  │
  ├─ 4. RRF 融合 Dense + Sparse → Top-20 候选
  │
  ├─ 5. (可选) Schema 预过滤
  │   └─ query 含数字 2,3 → 期望 number 类型 → calculator 兼容
  │
  ├─ 6. (可选) Rerank 精排
  │   └─ cross-encoder 对 (query, tool_text) 打分 → Top-K
  │
  └─ 7. 返回 Top-K 结果
```

## 4. 落地实施计划

### 4.1 依赖引入

```cmake
# mcp/CMakeLists.txt 增加依赖
# ONNX Runtime (本地 embedding 推理)
find_package(onnxruntime CONFIG REQUIRED)
target_link_libraries(agent_rpc_mcp PRIVATE onnxruntime)

# (可选) sentencepiece (BGE tokenizer)
find_package(sentencepiece CONFIG REQUIRED)
target_link_libraries(agent_rpc_mcp PRIVATE sentencepiece::sentencepiece)
```

### 4.2 新增文件清单

```
mcp/
├── include/agent_rpc/mcp/rag/
│   ├── i_embedding_service.h          # 抽象接口
│   ├── local_embedding_service.h       # 本地实现
│   ├── keyword_index.h                # BM25 稀疏索引
│   ├── hybrid_retriever.h             # 混合检索 + RRF
│   ├── tool_embedding_store.h         # 工具向量持久化
│   ├── schema_filter.h                # (可选) schema 预过滤
│   └── reranker.h                     # (可选) rerank 接口
├── src/rag/
│   ├── local_embedding_service.cpp
│   ├── keyword_index.cpp
│   ├── hybrid_retriever.cpp
│   ├── tool_embedding_store.cpp
│   └── schema_filter.cpp
└── models/                             # 预下载的 ONNX 模型
    └── bge-small-zh-v1.5.onnx
```

### 4.3 实施阶段

| 阶段 | 内容 | 依赖 | 验收标准 |
|------|------|------|---------|
| **P0-1** | 抽出 `IEmbeddingService` 接口，现有 `EmbeddingService` 改实现该接口 | 无 | 编译通过，现有测试通过 |
| **P0-2** | 实现 `LocalEmbeddingService`（ONNX Runtime） | P0-1、下载 ONNX 模型 | 本地推理延迟 <2ms，向量维度正确 |
| **P0-3** | `ToolEmbeddingStore` + content_hash 校验 | P0-1 | 工具不变时零 embedding 调用；改描述后自动重算 |
| **P0-4** | `ToolRetriever` 切换到本地 embedding + 持久化 | P0-2、P0-3 | 冷启动零 API 调用，查询延迟 <5ms |
| **P1-1** | `KeywordIndex` BM25 实现 | 无 | 关键词命中测试通过 |
| **P1-2** | `HybridRetriever` + RRF 融合 | P1-1、现有 `VectorIndex` | 精确命中场景召回率提升 |
| **P1-3** | `ToolRetriever::retrieve` 集成混合检索 | P1-2、P0-4 | 端到端测试通过 |
| **P2** | (可选) Schema 预过滤 | P1-3 | 类型不匹配工具被过滤 |
| **P2** | (可选) Rerank | P1-3 | Top-K 精度提升 |

### 4.4 配置兼容性

保留 `DashScopeEmbeddingService` 作为在线降级备选：

```cpp
// 启动时按优先级选择 provider
if (config_.provider == EmbeddingProvider::Local) {
    embedding_service_ = std::make_unique<LocalEmbeddingService>(config_.local_embedding_config);
} else {
    embedding_service_ = std::make_unique<DashScopeEmbeddingService>(config_.embedding_config);
}

// 运行时降级: 本地推理失败时 fallback 到在线
try {
    return embedding_service_->embed(text);
} catch (...) {
    LOG_WARN("Local embedding failed, fallback to online");
    fallback_online_service_->embed(text);
}
```

### 4.5 预期收益

| 指标 | 现状 | 改进后 |
|------|------|--------|
| 单次查询延迟 | ~200ms（在线 API） | <5ms（本地推理+内存检索） |
| 冷启动 embedding 调用 | 13 次 API | 0 次（命中持久化） |
| 在线 API 成本 | 每次查询 1 次 | 0 次 |
| 离线可用性 | 不可用 | 完全可用 |
| 精确工具名召回率 | 依赖语义相似度 | BM25 强命中 |

---

## 5. 附录：与 Claude Code 四层检索架构的对比评估

### 5.1 Claude Code 四层架构回顾

```
┌────────────────────────────────────────────────┐
│  Layer 3   子 Agent 委托检索                    │
│            Explore Agent (Haiku/独立上下文/防火墙)│
│                        ▲                        │
│  Layer 2   模型驱动检索 │                        │
│            Glob → Grep → Read (while 多轮循环)   │
│                        ▲                        │
│  Layer 1   智能预注入   │                        │
│            Memory Prefetch + @file + Skill       │
│                        ▲                        │
│  Layer 0   静态上下文   │                        │
│            System Prompt + CLAUDE.md + Git Status│
└────────────────────────────────────────────────┘
```

**核心思想**：LLM-as-a-router，由主 Agent 在 while 循环中自主决定下一步搜什么、读什么，
子 Agent 隔离上下文防火墙，最终只回精炼摘要给主 Agent。

### 5.2 场景特征对比

| 维度 | Claude Code 代码探索 | 本项目 MCP 工具筛选 |
|------|----------------------|---------------------|
| **检索对象** | 代码仓库（文件、符号、行） | MCP 工具元数据（name/desc/schema） |
| **内容稳定性** | 高度动态（代码随时变） | 高度稳定（工具定义很少变） |
| **检索频率** | 低（一次用户请求触发几次） | 高（每次用户 query 都要筛） |
| **内容规模** | 大（万级文件、百万级行） | 小（13 个工具，未来几百） |
| **延迟预算** | 秒级可接受（本身就是 LLM 任务） | 毫秒级（检索是 LLM 调用前的预处理） |
| **是否在 LLM loop 内** | 是（复用 LLM 能力成本低） | 否（检索本身不是 LLM 任务） |
| **结果形态** | 需要精炼摘要（避免上下文爆炸） | 直接返回工具定义（结构化） |
| **精度要求** | 召回率优先（漏了可多轮补） | 准确率优先（选错工具直接失败） |

### 5.3 适用性分析

#### 5.3.1 Claude Code 四层架构**不适合**本项目的原因

1. **延迟不可接受**
   - Layer 2 的 `Glob → Grep → Read` 多轮循环依赖 LLM 决策，每次循环秒级
   - Layer 3 子 Agent 委托又增加一次 LLM 调用
   - 用户每次提问都要等数秒才完成工具筛选，体验差

2. **过度设计**
   - 四层架构是为万级文件的代码仓库设计，13 个工具用不上分层检索
   - 子 Agent 上下文防火墙针对的是"原始结果体积大需要压缩"，工具元数据本身就很紧凑

3. **成本不划算**
   - 每次 query 都要 1-2 次 LLM 调用做工具筛选，而筛选本身不是用户要的最终结果
   - 本项目 LLM 调用应留给"理解用户意图 + 生成工具调用参数"这一核心任务

4. **场景错配**
   - Claude Code 的核心优势是**多轮迭代逼近**（找不到就换关键词再搜）
   - 工具筛选是**一次性精确匹配**，不需要多轮探索

#### 5.3.2 混合检索方案**更适合**本项目的原因

1. **延迟匹配**：本地 embedding + 内存 BM25，单次 <5ms，用户无感
2. **频率适配**：高频检索必须走预计算索引，不能每次都调 LLM
3. **内容特性匹配**：工具元数据稳定，适合预建索引（向量+倒排）；代码探索内容动态，适合 LLM 实时搜索
4. **精度匹配**：BM25 解决精确工具名命中，dense 解决语义召回，双路覆盖更准
5. **规模匹配**：13-几百个工具，混合检索绰绰有余；万级文件才需要分层

### 5.4 可借鉴的设计思想

虽然整体架构不适合，但 Claude Code 四层中的**局部思想**可融入本项目：

| Claude Code 思想 | 本项目对应落地 |
|-----------------|---------------|
| **Layer 0 静态上下文**（CLAUDE.md/MEMORY.md 索引） | 工具向量持久化 + content_hash 校验（方案 D），相当于工具的"MEMORY.md" |
| **Layer 1 智能预注入**（Memory Prefetch 挑 ≤5 条） | 高频工具预热缓存；启动时预加载常用工具向量到热路径 |
| **Layer 3 子上下文防火墙** | Rerank 阶段隔离：召回用轻量模型（快），精排用重模型（准），精排的中间结果不污染最终输出 |
| **多轮迭代逼近** | （可选）如果 Top-K 命中率低，可让 LLM 看到候选工具列表后自行 refine query 再检索一轮 |

### 5.5 决策结论

**对本项目（MCP 工具筛选）而言，混合检索方案（方案 A+B）显著优于 Claude Code 四层架构。**

核心判断依据是**场景匹配度**：

```
检索子系统 ≠ 代码探索 Agent
├─ 检索子系统: 高频、低延迟、内容稳定、规模有限、一次性精确匹配
│             → 预计算索引 + 双路召回 + RRF 融合 (混合检索)
│
└─ 代码探索 Agent: 低频、可容忍秒级、内容动态、规模大、需要多轮逼近
                  → LLM-as-router + 多轮循环 + 子上下文防火墙 (四层架构)
```

Claude Code 四层架构适用于**本项目未来的「Agent 自主探索代码库」场景**（如果有的话），
而非当前的**RAG-MCP 工具筛选子系统**。两者解决的是不同层次的问题，可共存于同一系统中：

```
┌──────────────────────────────────────────────────────────┐
│  Agent 主循环 (未来可演进)                                │
│  ├─ 工具筛选: 混合检索方案 (本文档)  ← 高频、低延迟      │
│  └─ 代码探索: 四层架构 (如需)        ← 低频、可容忍延迟   │
└──────────────────────────────────────────────────────────┘
```

### 5.6 何时考虑切换到四层架构

如果未来项目演进到以下场景，可重新评估四层架构：

- MCP 工具数膨胀到 **万级**（如动态注册的插件市场）
- 工具描述**高度动态**（每小时变化）
- 需要 Agent **自主探索**工具用法（不是被动筛选）
- 检索结果需要**精炼摘要**而非结构化定义

当前阶段（13 工具、稳定元数据、毫秒级延迟要求）下，混合检索方案是最佳选择。

---

## 6. 参考资料

- [BGE 模型系列](https://huggingface.co/BAAI/bge-small-zh-v1.5)
- [ONNX Runtime C++ API](https://onnxruntime.ai/docs/api/c/)
- [BM25 算法](https://en.wikipedia.org/wiki/Okapi_BM25)
- [Reciprocal Rank Fusion (RRF)](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [现有 RAG-MCP 使用指南](./rag-mcp-guide.md)
- [现有架构文档](./architecture.md)
