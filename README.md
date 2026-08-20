<div align='center'>
  <h1 style="margin-top: 15px;">Deepsearch-Agents · 对话式多智能体深度研究系统</h1>
  <h4><b>基于 DeepAgents 的一主三从多智能体架构，支持网络搜索、数据库查询、私有知识库、文件读取与报告生成的全链路研究助手</b></h4>
</div>

<div align='center'>

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![DeepAgents](https://img.shields.io/badge/DeepAgents-0.5.7-1C3C3C)](https://github.com/langchain-ai/deepagents)
[![FastAPI](https://img.shields.io/badge/FastAPI-WebSocket-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**多智能体调度 · 多来源检索 · 文件交付 · WebSocket 实时推送**

</div>

---

## 项目简介

Deepsearch-Agents 是一个面向深度研究场景的**对话式多智能体研究系统**。用户只需提出研究任务（如"结合公开资料和数据库信息，整理一份药品行业研究报告并生成PDF"），系统便能自动完成任务规划、助手调度、多来源信息检索、文件读取、报告撰写与格式转换，最终通过 WebSocket 实时推送执行过程和交付物。

本项目的核心价值不在于"调用一次搜索API做问答"，而在于构建了一条**从多智能体规划 → 工具接入 → 上下文隔离 → 文件交付 → 前后端实时联动**的完整工程链路，涵盖了企业级 AI Agent 应用开发中最关键的架构决策与工程实践。

## 解决的核心问题

在真实的研究场景中，用户的需求往往不是简单的问答，而是包含多步骤、多来源、多交付物的复杂任务：

| 痛点 | 表现 | 本项目的解决方案 |
|------|------|-----------------|
| **任务复杂** | 需要查网络、查数据库、读文件、写报告，单智能体难以胜任 | 一主三从多智能体架构，主智能体规划调度，专家助手分工执行 |
| **信息来源多** | 公开资料、内部数据库、私有知识库、上传附件分散在不同系统 | 统一工具层封装，Tavily网络搜索 + MySQL结构化查询 + RAGFlow知识库 + 文件读取 |
| **长任务不可观测** | 用户提交任务后不知道进度，只能干等 | WebSocket实时推送工具调用、助手调用、结果和异常事件 |
| **上下文混乱** | 多个任务同时执行时文件和数据互相干扰 | 会话级隔离（thread_id + session_dir），每个任务有独立的工作目录 |
| **交付物单一** | 只能返回文本回答，无法生成结构化文档 | 支持生成Markdown报告，并可转换为PDF交付 |
| **工程化缺失** | 玩具项目没有接口、文件管理、异常处理 | FastAPI完整接口（任务/取消/上传/下载/文件列表），前后端联调闭环 |

## 核心亮点

### 1. 一主三从的多智能体架构（Orchestrator-Workers）

项目采用 DeepAgents 中典型的主从架构：

```
                    ┌──────────────┐
                    │  主智能体     │
                    │ (Orchestrator)│
                    └──────┬───────┘
                           │ 任务规划与调度
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │网络搜索   │ │数据库查询 │ │RAGFlow   │
        │助手       │ │助手       │ │知识库助手│
        └──────────┘ └──────────┘ └──────────┘
```

- **主智能体**：理解任务、规划步骤、调度助手、汇总结果、生成交付物
- **网络搜索助手**：调用 Tavily API 查询互联网公开信息
- **数据库查询助手**：发现表名、预览表结构、执行SQL查询结构化数据
- **RAGFlow助手**：查询内部私有知识库，获取非结构化文档信息

> **个人理解**：多智能体不是为了炫技，而是因为不同信息来源的查询逻辑差异很大——网络搜索需要关键词扩展和结果筛选，数据库查询需要Schema理解和SQL生成，知识库查询需要检索增强。把这些能力封装成独立的子智能体，主智能体只负责调度，职责清晰，便于独立优化和扩展。这也是企业级Agent系统的常见架构模式。

### 2. 多来源检索，而非模型裸答

系统同时接入四种信息来源：

| 来源 | 技术 | 适用场景 |
|------|------|---------|
| **互联网公开资料** | Tavily Search API | 最新新闻、政策、行业动态、公开报告 |
| **结构化业务数据** | MySQL + 自定义工具 | 药品库存、销售记录、企业内部数据 |
| **私有知识库** | RAGFlow + ragflow-sdk | 内部文档、技术资料、非结构化知识 |
| **用户上传附件** | pypdf/python-docx/pandas | PDF/Word/Excel/Markdown文件读取 |

> **个人理解**：不同信息来源有不同的时效性、权限和格式要求。互联网信息最新但可能不准确，数据库信息准确但只覆盖内部业务，知识库信息专业但更新慢，上传附件是用户特定的输入。多来源协同才能覆盖真实研究场景的信息需求。这也是RAG（检索增强生成）思想的延伸——不只是向量检索，而是多源异构数据的统一检索与融合。

### 3. 从检索到交付的完整可运行链路

项目不停留在"调用工具返回结果"，而是完整覆盖了研究任务的全流程：

```
用户任务
  → 主智能体分析与规划
  → 分派子智能体执行检索
  → 主智能体汇总多来源信息
  → 判断信息是否充分（不充分则继续检索）
  → 生成Markdown研究报告
  → 转换为PDF（可选）
  → WebSocket推送执行过程
  → 前端展示事件流、回答和文件列表
  → 用户可下载生成的文件
```

### 4. 长任务执行过程可观察

通过 `monitor` 模块，系统将以下事件实时推送到前端：

- **assistant_call**：主智能体调用子智能体
- **tool_start** / **tool_end**：工具开始/结束执行
- **result**：子智能体返回结果
- **final_answer**：主智能体最终回答
- **error**：异常信息

前端以时间线形式展示这些事件，用户可以看到AI的"思考过程"和每一步的执行结果，而非干等最终答案。

> **个人理解**：可观察性是Agent系统区别于普通API调用的关键。在长任务中，用户需要知道"系统在做什么"、"卡在哪一步"、"是否需要干预"。WebSocket实时推送不仅提升了用户体验，也为调试和优化Agent提供了关键的可观测数据。

### 5. 会话级上下文隔离

每个任务都有独立的：
- **thread_id**：会话唯一标识，用于WebSocket连接和任务追踪
- **session_dir**：独立的工作目录，存放上传文件和生成的交付物
- **ContextVar**：Python上下文变量，让深层工具调用也能获取当前会话身份

> **个人理解**：在多用户并发场景下，如果没有会话隔离，用户A上传的文件可能被用户B的任务读取，生成的报告也可能混淆。会话级隔离是生产级Agent系统的基本要求。使用Python的ContextVar而非全局变量，是因为异步框架中全局变量会被多个协程共享，而ContextVar能保证每个协程有独立的上下文。

### 6. 工程化前后端结构清晰

后端基于 `FastAPI + WebSocket + DeepAgents + LangGraph` 组织：
- **API层**：任务启动/取消、文件上传/下载/列表、WebSocket连接
- **Agent层**：主智能体、子智能体、LLM封装、Prompt管理
- **工具层**：Tavily、MySQL、RAGFlow、文件读取、Markdown/PDF生成
- **监控层**：事件收集与WebSocket推送
- **工具层**：路径解析、文件操作等通用工具

前端基于 `React + Vite + Ant Design + Tailwind CSS`：
- 对话式交互界面
- 事件流时间线展示
- 文件上传与下载
- 任务示例快捷入口

## 系统架构

![系统架构图](docs/images/deepsearch-system-architecture.svg)

### 两条核心主线

| 主线 | 做什么 | 关键模块 |
|------|--------|---------|
| **多智能体深度研搜** | 任务规划、助手调度、多来源检索、文件读取、报告生成 | DeepAgents / LangGraph / Tavily / MySQL / RAGFlow |
| **前后端实时闭环** | 后台任务启动、文件上传、执行过程推送、结果展示、文件下载 | FastAPI / WebSocket / React / Vite |

### 智能体与工具清单

| 归属 | 能力 | 工具 |
|------|------|------|
| **主智能体** | 任务规划、助手调度、结果汇总、文件交付 | `read_file_content`、`generate_markdown`、`convert_md_to_pdf` |
| **网络搜索助手** | 互联网公开信息检索 | `internet_search`（Tavily） |
| **数据库查询助手** | 结构化数据查询 | `list_sql_tables`、`get_table_data`、`execute_sql_query` |
| **RAGFlow助手** | 私有知识库问答 | `get_assistant_list`、`create_ask_delete` |

## 技术栈

| 模块 | 技术 | 作用 |
|------|------|------|
| **智能体框架** | DeepAgents 0.5.7 | 主从多智能体编排、长任务管理 |
| **图运行时** | LangGraph 1.1.10 | 底层运行时和会话检查点 |
| **模型抽象** | LangChain / langchain-core | OpenAI兼容模型、工具声明、Agent结构 |
| **大模型接入** | OpenAI兼容接口 | 硅基流动/通义千问/DeepSeek等 |
| **网络搜索** | Tavily | 互联网公开资料检索 |
| **结构化数据** | MySQL 8.4 + mysql-connector-python | 药品/库存/销售教学数据 |
| **私有知识库** | RAGFlow + ragflow-sdk | 内部文档问答 |
| **文件处理** | pypdf / python-docx / pandas / openpyxl / ReportLab | PDF/Word/Excel读取，Markdown转PDF |
| **后端接口** | FastAPI + Uvicorn | 任务/取消/上传/下载/WebSocket接口 |
| **实时通信** | WebSocket | 工具调用、助手调用、结果、异常事件推送 |
| **前端** | React 19 + Vite + Ant Design + Tailwind CSS | 对话式研搜界面、事件流、文件管理 |
| **依赖管理** | uv + pnpm | Python/Node依赖管理 |

## 项目结构

```
Deepsearch-Agents/
├── app/
│   ├── agent/                  # 智能体层
│   │   ├── subagents/          # 三个子智能体（网络搜索/数据库/RAGFlow）
│   │   ├── main_agent.py       # 主智能体组装与执行入口
│   │   ├── llm.py              # 大模型初始化
│   │   └── prompts.py          # Prompt加载
│   ├── api/                    # API层
│   │   ├── server.py           # FastAPI应用与路由
│   │   ├── monitor.py          # 事件监控与WebSocket推送
│   │   └── context.py          # ContextVar会话上下文
│   ├── prompt/                 # Prompt模板
│   ├── ragflow/                # RAGFlow配置与调用
│   ├── tools/                  # 工具层
│   │   ├── tavily_search.py    # 网络搜索工具
│   │   ├── mysql_tools.py      # 数据库查询工具
│   │   ├── ragflow_tools.py    # RAGFlow知识库工具
│   │   ├── file_tools.py       # 文件读取工具
│   │   └── report_tools.py     # Markdown/PDF生成工具
│   ├── utils/                  # 通用工具（路径解析、文件操作等）
│   ├── output/                 # 运行时生成：会话工作目录与交付物
│   └── updated/                # 运行时生成：用户上传文件暂存
├── docker/                     # Docker相关
│   ├── docker-compose.yaml     # MySQL教学环境
│   └── mysql/mysql.sql         # 药品/库存/销售模拟数据
├── docs/                       # 项目文档
│   ├── architecture.md         # 架构设计详解
│   ├── deploy.md               # 部署指南
│   ├── demo.md                 # 演示指南
│   ├── configuration.md        # 配置说明
│   ├── knowledge_base/         # RAGFlow知识库示例PDF
│   └── images/                 # 文档图片
├── examples/                   # DeepAgents学习示例脚本
├── frontend/                   # React前端项目
├── tests/                      # 测试目录
├── .env.example                # 环境变量模板
├── pyproject.toml              # Python依赖配置
├── requirements.txt            # 依赖清单
└── README.md
```

## 快速开始

完整部署步骤请参考 [部署指南](docs/deploy.md)，简要流程如下：

```bash
# 1. 克隆项目
git clone <your-repo-url>
cd Deepsearch-Agents

# 2. 安装后端依赖
uv sync

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env，填入 LLM_API_KEY、TAVILY_API_KEY 等

# 4. 启动 MySQL 教学库
cd docker
docker compose up -d
cd ..

# 5. 启动后端
uv run uvicorn app.api.server:app --host 0.0.0.0 --port 8000

# 6. 启动前端
cd frontend
pnpm install
pnpm dev
```

访问 http://localhost:5173 即可使用。

## 演示效果

![深度研搜首页](docs/images/deepsearch-agent-home.jpg)

![网络搜索任务执行](docs/images/deepsearch-network-search-result.jpg)

更多演示细节请参考 [演示指南](docs/demo.md)。

## 核心流程详解

一次完整的深度研究任务经历以下阶段：

### 阶段一：任务接收与会话创建
- 前端调用 `POST /api/task` 提交任务
- 后端创建 `thread_id` 和独立的 `session_dir`
- 建立 WebSocket 连接用于实时推送

### 阶段二：主智能体规划
- 主智能体分析任务需求
- 判断需要哪些信息来源（网络/数据库/知识库/上传文件）
- 决定调用哪些子智能体，以及调用顺序

### 阶段三：子智能体并行/串行执行
- **网络搜索助手**：调用 Tavily 搜索互联网，返回相关网页摘要
- **数据库查询助手**：先查看有哪些表，预览表结构，然后生成并执行SQL
- **RAGFlow助手**：查询可用的知识库助手，向内部知识库提问

### 阶段四：信息汇总与判断
- 主智能体汇总所有子智能体的返回结果
- 判断信息是否充分，不充分则继续检索
- 整理成结构化的研究内容

### 阶段五：报告生成与交付
- 调用 `generate_markdown` 工具生成 Markdown 报告
- 如需PDF，调用 `convert_md_to_pdf` 转换格式
- 文件保存在会话工作目录中

### 阶段六：结果推送与下载
- 通过 WebSocket 推送最终回答和文件列表
- 前端展示回答和可下载文件
- 用户通过 `GET /api/download` 下载生成的文件

## 可扩展方向

本项目聚焦于多智能体深度研究的核心链路，以下方向可作为扩展学习：

- [ ] **多轮对话**：引入会话记忆，支持追问和上下文继承
- [ ] **用户权限**：用户登录、角色权限、数据行级权限
- [ ] **任务队列**：引入 Celery/RQ 等任务队列，支持大规模并发
- [ ] **事件持久化**：将执行事件存入数据库，支持历史会话回溯
- [ ] **评测体系**：构建研究任务评测集，自动化评估Agent质量
- [ ] **报告编辑**：支持在线编辑生成的Markdown报告
- [ ] **更多数据源**：接入更多API（如企业内部API、第三方数据平台）
- [ ] **流式输出**：支持Markdown报告的流式生成展示

## 学习收获

通过本项目可以掌握：

1. **DeepAgents实战**：主从多智能体架构设计、子智能体封装、工具调用
2. **LangGraph进阶**：检查点、Backend存储、中断恢复、中间件机制
3. **多工具集成**：Tavily搜索、MySQL查询、RAGFlow知识库、文件处理
4. **Agent工程化**：会话隔离、上下文管理、事件监控、错误处理
5. **实时通信**：WebSocket双向通信、事件推送、前端实时展示
6. **文件交付**：Markdown生成、PDF转换、文件上传下载管理
7. **前后端联调**：FastAPI接口设计、React前端交互、Ant Design组件使用

## 能力边界

本项目适合入门到进阶阶段学习多智能体工程主链路，但它不是一个完整企业级生产系统。当前版本重点覆盖 DeepAgents 多智能体调度、真实工具接入、文件交付、FastAPI 接口、WebSocket 实时推送和前后端联调。

它没有刻意展开以下生产治理能力：

- 用户登录、角色权限和多租户隔离；
- 文件上传安全扫描和内容审核；
- 任务队列、分布式执行和大规模并发治理；
- 全量事件持久化、历史会话恢复和审计追踪；
- 系统化评测集、自动化回归和 Agent 质量评估；
- 生产监控、告警、链路追踪和灰度发布；
- 复杂报告编辑、协同工作流和权限化文件管理。

这些能力适合在主链路跑通之后继续扩展。本项目先承担一个清晰角色：把 DeepAgents 多智能体项目最关键、最必要、最值得学习的工程骨架讲清楚、跑起来，并为后续企业级扩展打基础。

## License

MIT License - 详见 [LICENSE](LICENSE)

---

> 本项目基于 [didilili/deepsearch-agents](https://github.com/didilili/deepsearch-agents) 学习并二次整理，在此基础上补充了文档、适配了国内可用的大模型服务，并对多智能体架构设计做了个人理解的梳理。
