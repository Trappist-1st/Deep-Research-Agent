# Deep Research Agent —— 深度技术解析文档

> 作者：GitHub Copilot  
> 版本：v1.0  
> 日期：2026-02-27

---

## 目录

- [Deep Research Agent —— 深度技术解析文档](#deep-research-agent--深度技术解析文档)
  - [目录](#目录)
  - [1. 项目概述](#1-项目概述)
    - [项目定位](#项目定位)
    - [典型使用场景](#典型使用场景)
  - [2. 技术栈全景](#2-技术栈全景)
    - [2.1 AI / LLM 层](#21-ai--llm-层)
    - [2.2 数据采集层](#22-数据采集层)
    - [2.3 计算与并发](#23-计算与并发)
    - [2.4 工程基础设施](#24-工程基础设施)
  - [3. 系统架构](#3-系统架构)
    - [3.1 整体架构图](#31-整体架构图)
    - [3.2 执行流程](#32-执行流程)
  - [4. 核心模块深度解析](#4-核心模块深度解析)
    - [4.1 主控入口 — `research_agent.py`](#41-主控入口--research_agentpy)
    - [4.2 智能规划器 — `planner.py`](#42-智能规划器--plannerpy)
    - [4.3 Web 爬虫 — `crawler.py`](#43-web-爬虫--crawlerpy)
    - [4.4 内容分析器 — `analyzer.py`](#44-内容分析器--analyzerpy)
    - [4.5 报告生成器 — `report.py`](#45-报告生成器--reportpy)
    - [4.6 搜索客户端 — `search.py`](#46-搜索客户端--searchpy)
  - [5. 工具层 (utils) 解析](#5-工具层-utils-解析)
    - [5.1 多提供商文本生成 — `text_generation.py`](#51-多提供商文本生成--text_generationpy)
    - [5.2 缓存管理器 — `cache_manager.py`](#52-缓存管理器--cache_managerpy)
    - [5.3 恢复管理器 — `recovery_manager.py`](#53-恢复管理器--recovery_managerpy)
    - [5.4 配置中心 — `config.py`](#54-配置中心--configpy)
    - [5.5 来源验证器 — `source_validator.py`](#55-来源验证器--source_validatorpy)
    - [5.6 进度展示 — `progress_display.py`](#56-进度展示--progress_displaypy)
    - [5.7 研究上下文 — `research_context.py`](#57-研究上下文--research_contextpy)
  - [6. 并发与性能设计](#6-并发与性能设计)
    - [6.1 两层并发模型](#61-两层并发模型)
    - [6.2 可调并发参数](#62-可调并发参数)
  - [7. 容错与可靠性机制](#7-容错与可靠性机制)
    - [7.1 重试策略（tenacity）](#71-重试策略tenacity)
    - [7.2 三级容错层次](#72-三级容错层次)
    - [7.3 相关性过滤](#73-相关性过滤)
  - [8. 数据流全链路分析](#8-数据流全链路分析)
  - [9. 多模态能力分析](#9-多模态能力分析)
    - [9.1 文本通道](#91-文本通道)
    - [9.2 视觉通道](#92-视觉通道)
  - [10. 现有设计的局限性](#10-现有设计的局限性)
  - [11. 未来可扩展方向](#11-未来可扩展方向)
    - [11.1 信息采集层扩展](#111-信息采集层扩展)
    - [11.2 内容理解层扩展](#112-内容理解层扩展)
    - [11.3 Agent 推理层扩展](#113-agent-推理层扩展)
    - [11.4 LLM 层扩展](#114-llm-层扩展)
    - [11.5 缓存与持久化扩展](#115-缓存与持久化扩展)
    - [11.6 部署架构扩展](#116-部署架构扩展)
    - [11.7 报告质量扩展](#117-报告质量扩展)
    - [11.8 监控与可观测性扩展](#118-监控与可观测性扩展)
  - [12. 部署与运维建议](#12-部署与运维建议)
    - [12.1 环境准备](#121-环境准备)
    - [12.2 最小依赖 API Key](#122-最小依赖-api-key)
    - [12.3 性能调优建议](#123-性能调优建议)
    - [12.4 生产环境注意事项](#124-生产环境注意事项)

---

## 1. 项目概述

**Deep Research Agent** 是一个自主 AI 研究代理（Autonomous AI Agent），能够接收自然语言查询，自动制定研究计划、并行抓取互联网资源、通过多模态 LLM 分析内容，并最终生成结构化的深度研究报告。

### 项目定位

| 维度       | 描述                                           |
|----------|----------------------------------------------|
| 类型       | 多步骤 AI Agent（Plan → Act → Observe → Report） |
| 输入       | 自由格式自然语言查询（支持多语言自动检测）                        |
| 输出       | Markdown 格式的深度研究报告（含引用来源）                    |
| 核心能力     | 多源信息检索 + 多模态内容理解 + 结构化报告生成                   |
| 运行模式     | 命令行工具（CLI），支持断点续推                             |

### 典型使用场景

```bash
python research_agent.py \
  --query "量子计算对非对称加密算法的威胁与应对策略" \
  --output-dir ./reports
```

---

## 2. 技术栈全景

### 2.1 AI / LLM 层

| 技术                   | 用途                     | 提供商            |
|----------------------|------------------------|----------------|
| OpenAI o3-mini       | 研究规划、内容文本分析            | OpenAI         |
| GPT-4o               | 多模态视觉内容理解（截图分析）        | OpenAI         |
| DeepSeek-R1          | 文本生成备用推理引擎             | SiliconFlow 托管 |
| DeepSeek-Reasoner    | 文本生成备用推理引擎             | DeepSeek 官方    |
| Doubao (ep-*)        | 字节跳动 Ark 平台备用语言模型      | 字节跳动 Ark       |

> 系统实现了四层 LLM 提供商瀑布式降级（Cascade Fallback），保障服务高可用。

### 2.2 数据采集层

| 技术                        | 版本要求     | 用途                   |
|---------------------------|----------|----------------------|
| Google Custom Search API  | v1       | 初始 URL 发现与多关键词检索      |
| Selenium WebDriver        | ≥ 4.0.0  | 无头浏览器动态页面渲染          |
| BeautifulSoup4            | ≥ 4.0.0  | HTML 解析与内容提取         |
| Markdownify               | ≥ 0.11.0 | HTML → Markdown 格式转换 |
| Requests                  | ≥ 2.0.0  | HTTP API 调用          |

### 2.3 计算与并发

| 技术                    | 用途              |
|-----------------------|-----------------|
| ThreadPoolExecutor    | URL 并行爬取        |
| ProcessPoolExecutor   | 内容批次分析隔离（进程级并发） |
| asyncio + httpx       | 异步 LLM API 调用   |
| functools.lru_cache   | 进程内 Analyzer 实例复用 |

### 2.4 工程基础设施

| 技术            | 用途             |
|---------------|----------------|
| tenacity      | 指数退避重试（API 调用） |
| rich          | 终端 UI（进度、面板、颜色） |
| python-dotenv | 环境变量管理         |
| Pillow        | 截图图像处理         |
| hashlib (MD5) | 缓存键生成          |
| json + 文件系统   | 轻量级持久化缓存与检查点   |

---

## 3. 系统架构

### 3.1 整体架构图

```
┌─────────────────────────────────────────────────────────┐
│                    CLI Entry Point                       │
│                  research_agent.py                       │
└──────────────────────┬──────────────────────────────────┘
                       │
          ┌────────────▼────────────┐
          │     ResearchAgent        │   主控协调器
          │  (Orchestrator)          │
          └──┬──────┬───────┬───────┘
             │      │       │
   ┌─────────▼──┐ ┌─▼───┐ ┌▼──────────┐ ┌──────────────┐
   │  Planner   │ │ Web │ │ Analyzer  │ │   Report     │
   │            │ │Crawl│ │           │ │  Generator   │
   │ • LLM规划  │ │ er  │ │• 文本分析  │ │              │
   │ • 查询生成  │ │     │ │• 视觉分析  │ │• 大纲生成    │
   │ • 搜索验证  │ │• 无 │ │• 相关性过滤│ │• 逐节写作    │
   └──────┬─────┘ │头浏 │ │• 多源综合  │ │• 引用注入    │
          │       │览器 │ │• 多提供商  │ └──────────────┘
   ┌──────▼──┐    │     │ │  Fallback  │
   │ Google  │    │• BS4│ └────────────┘
   │ Search  │    │解析 │
   │  API    │    │• 截图│
   └─────────┘    └─────┘
             │
   ┌─────────▼──────────────────────────────────────────┐
   │                    Utils Layer                      │
   │  CacheManager │ RecoveryManager │ ResearchContext   │
   │  SourceValidator │ ProgressDisplay │ ApiErrorHandler│
   └─────────────────────────────────────────────────────┘
```

### 3.2 执行流程

```
query
  │
  ▼
[1] 初始化/恢复上下文 (ResearchContext + RecoveryManager)
  │
  ▼
[2] 生成研究计划 (ResearchPlanner → o3-mini → JSON Plan)
  │   包含：search_queries / required_sections / analysis_steps / response_language
  ▼
[3] 并行爬取 URL (WebCrawler + ThreadPoolExecutor)
  │   每个 URL：headless Chrome → BS4解析 → Markdown转换 → 视觉需求检测
  ▼
[4] 多批次并行分析 (ContentAnalyzer + ProcessPoolExecutor)
  │   文本分析：相关性过滤 → 批次摘要 → 多源综合
  │   视觉分析：Base64截图 → GPT-4o理解
  ▼
[5] 生成报告 (ReportGenerator)
  │   大纲生成 → 逐节 LLM 写作 → 进度持久化 → 最终合并
  ▼
[6] 输出 Markdown 报告 + 清除检查点
```

---

## 4. 核心模块深度解析

### 4.1 主控入口 — `research_agent.py`

`ResearchAgent` 是系统的协调枢纽，负责生命周期管理和各子系统编排。

**关键设计亮点：**

- **上下文初始化与断点恢复**：通过 `RecoveryManager` 在程序崩溃后从检查点恢复，避免重复计算。
- **响应语言自动路由**：从规划结果中提取 `response_language`，动态调整输出目录命名（`research_report_zh`、`research_report_ja` 等）。
- **结构化日志**：日志文件写入 `<output_dir>/logs/research.log`，同时输出到终端。
- **进度可视化**：依托 `Rich` 库实时展示步骤、耗时和当前详情。

```python
# 体现关注点分离的对象初始化
self.planner   = ResearchPlanner(config)    # 规划
self.crawler   = WebCrawler(config)         # 采集
self.analyzer  = ContentAnalyzer(config)   # 分析
self.report_gen = ReportGenerator(config)  # 报告
self.cache     = CacheManager(...)          # 缓存
self.recovery  = RecoveryManager(...)       # 恢复
self.progress  = ResearchProgress()         # 进度
```

### 4.2 智能规划器 — `planner.py`

**核心职责**：将自由语言查询转化为结构化执行计划（JSON Schema）。

**提示词工程**：要求 LLM 输出严格的 JSON，包含：
- `primary_search_queries`：优化过的搜索词组
- `required_sections`：报告章节规划
- `analysis_steps`：分析步骤优先级（1-5）
- `response_language`：自动检测的查询语言

**健壮性设计**：
- `@retry(stop_after_attempt(3), wait=wait_exponential(...))` 确保 LLM 调用失败时自动退避重试
- `_validate_plan()` 做 Schema 校验，防止结构不完整的计划流入下游
- `_test_search_queries()` 在计划生成后立即验证搜索词的有效性

### 4.3 Web 爬虫 — `crawler.py`

**技术选型理由**：选用 Selenium + headless Chrome 而非 requests + BeautifulSoup 直接抓取，是为了正确处理 JavaScript 渲染的动态页面（SPA、懒加载等）。

**进程安全设计**：`process_url()` 被设计为静态方法，每次调用时独立创建 ChromeDriver 实例（不共享状态），天然适合 `ProcessPoolExecutor` 跨进程调用。

**智能视觉检测逻辑**：
```python
def _needs_visual_analysis(soup):
    if soup.find_all('table'):       # 含表格 → 需截图
        return True
    for img in soup.find_all('img'):
        alt = img.get('alt', '').lower()
        if any(t in alt for t in ['chart', 'graph', 'diagram', 'figure']):
            return True  # 含图表类图片 → 需截图
    return False
```

**内容清洗流程**：移除 `<script>`, `<style>`, `<nav>`, `<footer>`, `<header>` 等噪音标签后，通过 `markdownify` 转换为结构化 Markdown，降低 Token 消耗并提升分析质量。

### 4.4 内容分析器 — `analyzer.py`

这是系统中最复杂的模块，承担相关性过滤、文本理解、视觉理解和多源综合四项职责。

**多提供商依赖注入**：通过 `TextGenerator` 接收四个不同平台的 API Key，实现无缝降级。

**LRU 缓存的进程级单例**：
```python
@classmethod
@lru_cache(maxsize=None)
def _get_process_analyzer(cls, api_key: str) -> 'ContentAnalyzer':
    ...
```
在 `ProcessPoolExecutor` 多进程场景下，每个子进程通过 `lru_cache` 复用 Analyzer 实例，避免反复初始化带来的开销。

**内容哈希缓存键**：对分析输入内容做哈希（MD5），作为 `CacheManager` 的 key，内容相同则直接返回缓存结果，极大节省 LLM Token 消耗。

**两阶段分析流程**：
1. **过滤阶段**：`_filter_irrelevant_content()` 对每个来源的前 1000 字符做相关性二分类，剔除无关内容
2. **综合阶段**：`synthesize_findings()` 将多批次分析结果合并，生成最终结构化输出

### 4.5 报告生成器 — `report.py`

**大纲优先策略（Outline-First）**：
先通过 LLM 生成包含以下固定结构的大纲：
- Executive Summary → Introduction → 主题章节 → Methodology → Findings → Conclusions → References

然后逐节调用 LLM 写作，每节写完后立即更新 `progress.json`，实现写作进度持久化，方便长时间任务监控。

**进度文件结构示例**：
```json
{
  "start_time": "2026-02-27T10:00:00",
  "sections": {
    "Executive Summary": {"status": "completed", "completed_at": "..."},
    "Introduction": {"status": "pending"}
  }
}
```

### 4.6 搜索客户端 — `search.py`

封装 Google Custom Search JSON API，提供：
- 单页搜索（`search()`，默认每页 10 条）
- 多页翻页搜索（`search_all()`，最多 30 条结果）
- 来源类型自动分类：`academic` / `research_paper` / `official` / `article` / `other`
- 重试装饰器保证网络抖动下的成功率

---

## 5. 工具层 (utils) 解析

### 5.1 多提供商文本生成 — `text_generation.py`

**瀑布式降级策略**是该模块最核心的设计：

```
OpenAI (o3-mini / GPT-4o)
    ↓ 失败
Doubao / ByteDance Ark (ep-20250206...)
    ↓ 失败
SiliconFlow (deepseek-ai/DeepSeek-R1)
    ↓ 失败
DeepSeek Official (deepseek-reasoner)
```

- 视觉请求（含 `image_data`）：强制使用 `gpt-4o`（只有 OpenAI 支持）
- 文本请求：依次尝试四个提供商，任一成功即返回

使用 `httpx` 异步客户端而非 `openai` SDK 直接调用，实现统一的 HTTP 层管理，且通过 `asyncio.run()` 在同步上下文中桥接异步函数 (`generate_text_sync`)。

### 5.2 缓存管理器 — `cache_manager.py`

**三层缓存命名空间**：

| 命名空间   | 目录                   | 缓存内容        |
|--------|----------------------|-------------|
| plans  | `.cache/plans/`      | 研究执行计划      |
| crawled | `.cache/crawled/`   | URL 爬取结果    |
| analyzed | `.cache/analyzed/` | 内容分析结果      |

**TTL 机制**：默认 24 小时，读取时检查 `timestamp`，过期则自动删除并返回 `None`。

**缓存键生成**：使用 `hashlib.md5(key.encode()).hexdigest()` 将任意字符串（URL 或内容哈希）映射为固定长度文件名，避免文件系统路径问题。

### 5.3 恢复管理器 — `recovery_manager.py`

实现轻量级的 **检查点（Checkpoint）机制**：
- `save_checkpoint(state)` → 将当前执行状态序列化为 JSON
- `load_checkpoint()` → 程序重启时恢复上次状态
- `clear_checkpoint()` → 成功完成后清理

这使得长时间研究任务（可能需要数分钟至数十分钟）在发生网络中断或进程崩溃后，不需要从头重新执行。

### 5.4 配置中心 — `config.py`

使用 Python `dataclasses` 统一管理所有配置项，通过 `from_env()` 工厂方法从 `.env` 文件读取，具备 `validate()` 方法在启动前校验必填项，及时暴露配置缺失错误。

支持的多平台 API Key：
- `OPENAI_API_KEY`
- `GOOGLE_API_KEY` + `SEARCH_ENGINE_ID`
- `DEEPSEEK_API_KEY`
- `SILICONFLOW_API_KEY`
- `ARK_API_KEY`（字节跳动 Ark）

### 5.5 来源验证器 — `source_validator.py`

基于规则的来源质量评分，生成 `[0.0, 1.0]` 的质量分：

| 规则              | 得分  |
|-----------------|-----|
| 域名为学术机构（.edu/.ac）| +0.4 |
| 使用 HTTPS            | +0.1 |
| URL 中包含年份         | +0.2 |

并维护黑名单（pinterest、facebook、twitter）过滤低质量来源。

### 5.6 进度展示 — `progress_display.py`

使用 `Rich` 库的 `Panel`、`Text`、`Traceback` 组件，实现：
- 步骤更新面板（显示当前步骤、已用时间、详情）
- 完成面板（总耗时、报告路径）
- **结构化错误面板**（包含 HTTP 状态码、异常类型、局部变量的完整 Traceback）

### 5.7 研究上下文 — `research_context.py`

持久化维护单次研究会话的状态，自动将上下文序列化为 `research_context.json`，记录来源数量、当前章节、研究状态等，便于长任务监控和状态恢复。

---

## 6. 并发与性能设计

### 6.1 两层并发模型

```
任务层级      并发机制              目的
─────────────────────────────────────────────
URL 爬取     ThreadPoolExecutor    I/O 密集型，适合线程
内容分析     ProcessPoolExecutor   CPU 密集型 + 内存隔离
LLM 调用     asyncio + httpx       网络 I/O 异步化
```

**设计权衡**：
- **爬虫用线程池**：因为 ChromeDriver 本质上在等待 HTTP 响应（I/O 密集），GIL 影响不大
- **分析用进程池**：规避 GIL 限制，且进程间隔离防止 Chrome 驱动实例泄漏

### 6.2 可调并发参数

通过环境变量 `MAX_CONCURRENT_THREADS`（默认 5）统一控制线程/进程池大小，便于在不同机器上调优。

---

## 7. 容错与可靠性机制

### 7.1 重试策略（tenacity）

```python
@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=4, max=10)
)
```
等待时间序列：4s → 8s → 10s（上限），适用于 LLM API 和 Google Search API 调用。

### 7.2 三级容错层次

| 层次 | 机制 | 覆盖范围 |
|------|------|--------|
| API 层 | tenacity 重试 + 瀑布降级 | LLM 调用、搜索 API |
| 任务层 | try/except + 记录日志，返回 None/跳过 | 单个 URL 失败不影响整体 |
| 会话层 | CheckpointRecovery | 进程崩溃恢复 |

### 7.3 相关性过滤

在分析前对每个来源做轻量级相关性预检，降低无关内容对 LLM 分析结果的干扰，同时减少 Token 消耗。

---

## 8. 数据流全链路分析

```
用户查询 (str)
    │
    ├─► [Planner] → JSON Plan {queries, sections, language}
    │
    ├─► [Search] → List[{title, link, snippet, source_type, date}]
    │
    ├─► [Crawler] → List[{content: str, screenshot: base64|None, needs_visual: bool}]
    │                   每个 URL 独立，失败返回 None
    │
    ├─► [Analyzer] → {summary: str, sources: List[metadata], visual_analysis: str}
    │                   多批次 → 综合为单一 analyzed_data
    │
    └─► [ReportGenerator] → Markdown 文件
                             + progress.json（写作进度）
```

**序列化格式**：
- Plan / Cache / Checkpoint / Progress：JSON
- 爬取内容：Markdown 字符串 + Base64 截图
- 最终报告：Markdown 文件

---

## 9. 多模态能力分析

系统实现了 **文本 + 视觉双通道分析**：

### 9.1 文本通道

- 对多个来源文本批量拼接后送入 LLM
- 支持多语言输出（根据 `response_language` 动态调整提示词语言）
- 使用 o3-mini 推理模型获取高质量摘要

### 9.2 视觉通道

触发条件（满足任一即触发截图 + 视觉分析）：
- 页面包含 `<table>` 标签
- 图片 `alt` 属性包含 `chart`、`graph`、`diagram`、`figure`

截图以 Base64 编码后传入 GPT-4o 的多模态接口，提升对数据图表、可视化内容的理解能力。

---

## 10. 现有设计的局限性

| 限制 | 描述 |
|------|------|
| **ChromeDriver 依赖** | 需手动安装 ChromeDriver，且版本需与 Chrome 浏览器匹配，部署门槛高 |
| **搜索来源单一** | 仅支持 Google Custom Search，无学术数据库（arXiv, Semantic Scholar 等）直接集成 |
| **本地文件缓存** | 缓存使用文件系统，无法在分布式环境中共享 |
| **LLM Token 上限** | 多来源拼接文本可能超出模型上下文窗口 |
| **缺乏向量检索** | 没有 Embedding 和向量数据库支持，相关性判断完全依赖 LLM 推理 |
| **无流式输出** | 报告生成时无实时流式展示，长报告体验较差 |
| **无 Web UI** | 仅命令行界面，缺少可视化前端 |
| **进程池隔离开销** | 每次分析都启动新进程，在小批量任务下开销较高 |

---

## 11. 未来可扩展方向

### 11.1 信息采集层扩展

**增加多源搜索引擎支持**
```
当前：Google Custom Search
扩展：
  ├── Bing Search API（微软生态）
  ├── Tavily API（专为 AI Agent 设计的搜索）
  ├── arXiv API（学术论文直接检索）
  ├── Semantic Scholar API（引文图谱）
  └── Wikipedia API（百科知识基础层）
```

**增加结构化数据源**
- 连接 SEC EDGAR（财务数据）
- 接入 PubMed（生物医学）
- 支持 RSS / Atom 订阅源解析

### 11.2 内容理解层扩展

**引入 RAG（检索增强生成）架构**
```python
# 当前：直接拼接文本 → LLM
combined_text = "\n\n".join(sources)
analysis = llm.analyze(combined_text)

# 未来：Embedding + 向量检索 → 精准检索 → LLM
embeddings = embed_model.encode(sources)
vector_db.upsert(embeddings)  # 如 ChromaDB / Qdrant / Pinecone
relevant_chunks = vector_db.query(query_embedding, top_k=20)
analysis = llm.analyze(relevant_chunks)
```

**支持更丰富的多模态输入**
- PDF 全文解析（PyMuPDF / pdfplumber）
- 视频内容理解（YouTube 字幕 + 关键帧分析）
- 音频转录（Whisper API）

### 11.3 Agent 推理层扩展

**引入 ReAct / Reflexion 模式**

当前架构是线性的 Plan-Execute 流程，未来可升级为反思迭代架构：
```
Query
  → Plan
  → Execute
  → Observe（检查结果质量）
  → Reflect（自我评估：信息是否充分？是否有矛盾？）
  → Re-Plan（若不足则补充搜索）
  → Generate Report
```

**工具调用框架集成**

迁移到 LangChain / LlamaIndex / AutoGen 等 Agent 框架，获得：
- 工具注册与路由
- 对话历史管理
- 内置 Agent 推理循环
- 丰富的第三方工具生态

### 11.4 LLM 层扩展

**支持本地开源模型**
```python
# 通过 Ollama 或 vLLM 接入本地模型
providers = [
    "openai",         # 当前支持
    "doubao",         # 当前支持
    "siliconflow",    # 当前支持
    "deepseek",       # 当前支持
    "ollama_local",   # 新增：本地 Llama3 / Qwen2.5
    "vllm_local",     # 新增：企业私有化部署
]
```

**结构化输出增强**
- 统一使用 Pydantic 模型约束 LLM 输出 Schema
- 使用 `instructor` 库增强 JSON 格式化可靠性

### 11.5 缓存与持久化扩展

| 当前方案 | 扩展方案 | 优势 |
|---------|---------|------|
| 本地文件 JSON | Redis | 跨进程/跨机器共享，TTL 原生支持 |
| 本地文件 JSON | SQLite + SQLAlchemy | 可查询历史研究记录 |
| 无向量存储 | ChromaDB / Qdrant | 语义缓存（相似查询复用） |

### 11.6 部署架构扩展

**容器化部署**
```dockerfile
FROM python:3.11-slim
RUN apt-get install -y chromium chromium-driver
# 解决 ChromeDriver 手动安装问题
COPY requirements.txt .
RUN pip install -r requirements.txt
```

**API 服务化**（FastAPI）
```python
@app.post("/research")
async def create_research(query: ResearchRequest) -> ResearchResponse:
    task_id = str(uuid4())
    background_tasks.add_task(run_research, task_id, query)
    return ResearchResponse(task_id=task_id, status="queued")

@app.get("/research/{task_id}/status")
async def get_status(task_id: str) -> ResearchStatus:
    ...
```

**任务队列集成**
```
Client → FastAPI → Celery + Redis → Worker(s) → 结果存储
                                              ↓
                                   WebSocket 推送进度
```

### 11.7 报告质量扩展

- **事实核验层**：集成 Google Fact Check API 或专用事实核查 LLM
- **引用格式化**：自动生成 APA / MLA / GB/T 7714 标准引用
- **报告多格式导出**：Markdown → PDF（WeasyPrint）、DOCX（python-docx）、HTML（Jinja2）
- **质量评分**：生成后自动对报告的完整性、一致性、引用密度进行自评估打分

### 11.8 监控与可观测性扩展

```python
# 集成 OpenTelemetry
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("llm_call") as span:
    span.set_attribute("provider", "openai")
    span.set_attribute("model", "o3-mini")
    span.set_attribute("prompt_tokens", token_count)
    result = await llm.generate(prompt)
```

- Prometheus + Grafana：LLM 调用延迟、成功率、Token 消耗仪表盘
- LangSmith / LangFuse：LLM 调用链追踪与调试

---

## 12. 部署与运维建议

### 12.1 环境准备

```bash
# 1. 安装 Python 依赖
pip install -r requirements.txt

# 2. 安装 ChromeDriver（与本机 Chrome 版本匹配）
# Windows: 下载对应版本放入 PATH
# Linux:   apt-get install chromium-driver

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 填入各平台 API Key
```

### 12.2 最小依赖 API Key

| API Key | 必填 | 替代方案 |
|---------|------|---------|
| OPENAI_API_KEY | **是** | 无（规划/视觉必须） |
| GOOGLE_API_KEY + SEARCH_ENGINE_ID | **是** | 无 |
| DEEPSEEK_API_KEY | 否 | fallback 用，可留空 |
| SILICONFLOW_API_KEY | 否 | fallback 用，可留空 |
| ARK_API_KEY | 否 | fallback 用，可留空 |

### 12.3 性能调优建议

```ini
# .env 调优参数
MAX_CONCURRENT_THREADS=10   # 加速爬取（受限于本机 Chrome 实例数）
CRAWL_TIMEOUT=60            # 页面加载超时（慢速网站适当放大）
CACHE_DIR=./.cache          # 开发阶段保留缓存加速迭代
```

### 12.4 生产环境注意事项

1. ChromeDriver 在 Docker 中需要 `--no-sandbox` + `--disable-dev-shm-usage`（已在代码中处理）
2. ProcessPoolExecutor 在 Windows 上需要 `if __name__ == '__main__':` 保护（入口已有）
3. API Key 不得硬编码，务必通过 `.env` 或 Secrets Manager 注入
4. 设置合理的 `CRAWL_TIMEOUT`，避免 Selenium 因页面无响应阻塞整个分析流程
5. 长期运行时定期清理 `.cache` 目录（默认 TTL 24h，但文件不会主动上限控制大小）

---

*本文档由 GitHub Copilot 自动生成，基于对 Deep Research Agent 完整源码的静态分析。*
