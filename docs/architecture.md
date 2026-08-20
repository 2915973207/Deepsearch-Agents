# 架构设计详解

本文档深入解析 Deepsearch-Agents 项目的架构设计，包括多智能体架构、数据流、模块设计、关键技术选型和设计决策。

## 目录

- [整体架构](#整体架构)
- [多智能体架构](#多智能体架构)
- [数据流详解](#数据流详解)
- [后端模块设计](#后端模块设计)
- [前端架构](#前端架构)
- [关键技术选型](#关键技术选型)
- [设计决策与权衡](#设计决策与权衡)

---

## 整体架构

项目采用前后端分离架构，后端基于 FastAPI + DeepAgents + LangGraph，前端基于 React + Vite + Ant Design。

```
┌─────────────────────────────────────────────────────────────┐
│                        前端 (React)                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ 对话界面  │  │ 事件流   │  │ 文件上传 │  │ 文件下载 │  │
│  └────┬─────┘  └────▲─────┘  └────┬─────┘  └────▲─────┘  │
│       │               │              │               │       │
│       │ HTTP/REST     │ WebSocket    │ HTTP/REST     │       │
└───────┼───────────────┼──────────────┼───────────────┼───────┘
        │               │              │               │
┌───────▼───────────────┼──────────────▼───────────────┼───────┐
│                     后端 (FastAPI)                       │      │
│  ┌─────────────────────────────────────────────────┐    │      │
│  │                    API 层                         │    │      │
│  │  /api/task  /api/upload  /api/files  /api/download  │    │      │
│  │              WebSocket /ws/{thread_id}           │    │      │
│  └───────────────────────┬─────────────────────────┘    │      │
│                          │                                │      │
│  ┌───────────────────────▼─────────────────────────┐    │      │
│  │                  Agent 层                         │    │      │
│  │  ┌──────────┐  ┌──────────────────────────────┐ │    │      │
│  │  │ 主智能体  │  │       子智能体                │ │    │      │
│  │  │          │  │ ┌──────┐ ┌──────┐ ┌───────┐ │ │    │      │
│  │  │ 规划调度  │  │ │网络  │ │数据库│ │RAGFlow│ │ │    │      │
│  │  │ 汇总结果  │  │ │搜索  │ │查询  │ │知识库 │ │ │    │      │
│  │  │ 文件交付  │  │ └──────┘ └──────┘ └───────┘ │ │    │      │
│  │  └────┬─────┘  └──────────────┬───────────────┘ │    │      │
│  └───────┼─────────────────────────┼─────────────────┘    │      │
│          │                         │                        │      │
│  ┌───────▼─────────────────────────▼─────────────────┐    │      │
│  │                    工具层                           │    │      │
│  │  Tavily  MySQL  RAGFlow  文件读取  Markdown  PDF  │    │      │
│  └───────────────────────┬─────────────────────────┘    │      │
│                          │                                │      │
│  ┌───────────────────────▼─────────────────────────┐    │      │
│  │                  基础设施层                        │    │      │
│  │  ContextVar  Monitor  路径工具  文件管理          │    │      │
│  └─────────────────────────────────────────────────┘    │      │
└──────────────────────────────────────────────────────────┘      │
                                                                    │
┌───────────────────────────────────────────────────────────────────┘
│ 外部服务
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
│  │ 大模型  │  │ Tavily  │  │  MySQL  │  │ RAGFlow │
│  │ API     │  │ Search  │  │         │  │         │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘
└─────────────────────────────────────────────────────────────
```

### 架构分层

| 层级 | 职责 | 关键模块 |
|------|------|---------|
| **前端层** | 用户交互、事件展示、文件管理 | React + Vite + Ant Design |
| **API层** | 接口定义、请求处理、WebSocket连接 | FastAPI + Uvicorn |
| **Agent层** | 智能体编排、任务规划、工具调用 | DeepAgents + LangGraph + LangChain |
| **工具层** | 具体功能实现、外部服务调用 | Tavily/MySQL/RAGFlow/文件处理 |
| **基础设施层** | 会话管理、事件监控、路径解析 | ContextVar/Monitor/Utils |

---

## 多智能体架构

### Orchestrator-Workers 模式

项目采用 DeepAgents 中典型的主从（Orchestrator-Workers）架构模式：

```
                    ┌──────────────────┐
                    │    主智能体       │
                    │  (Orchestrator)   │
                    │                   │
                    │ • 理解任务需求    │
                    │ • 规划执行步骤    │
                    │ • 调度子智能体    │
                    │ • 汇总多源信息    │
                    │ • 生成交付物      │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │网络搜索   │  │数据库查询 │  │RAGFlow   │
        │助手       │  │助手       │  │知识库助手│
        │           │  │           │  │           │
        │• Tavily  │  │• 查表名   │  │• 助手列表 │
        │  搜索    │  │• 看结构   │  │• 知识库   │
        │• 结果筛选│  │• 执行SQL  │  │  问答     │
        └──────────┘  └──────────┘  └──────────┘
```

### 主智能体设计

主智能体是整个系统的调度中心，具备以下能力：

1. **任务理解与规划**：分析用户任务，判断需要哪些信息来源
2. **子智能体调度**：通过工具调用方式调用子智能体，传递任务描述
3. **信息汇总**：整合多个子智能体的返回结果
4. **充分性判断**：判断信息是否足够，决定是否继续检索
5. **文件交付**：调用文件工具生成 Markdown/PDF 报告

主智能体直接掌握的工具：
- `read_file_content`：读取用户上传的文件
- `generate_markdown`：生成 Markdown 报告
- `convert_md_to_pdf`：将 Markdown 转换为 PDF

### 子智能体设计

每个子智能体专注于特定的信息来源，具备独立的工具集和 Prompt：

#### 网络搜索助手

- **职责**：查询互联网公开信息
- **工具**：`internet_search`（基于 Tavily API）
- **特点**：擅长获取最新新闻、政策、行业动态
- **适用场景**：需要时效性信息的任务

#### 数据库查询助手

- **职责**：查询结构化业务数据
- **工具**：
  - `list_sql_tables`：查询数据库中有哪些表
  - `get_table_data`：预览表结构和前几行数据
  - `execute_sql_query`：执行 SQL 查询
- **特点**：Text-to-SQL 能力，支持复杂关联查询
- **适用场景**：需要查询内部业务数据的任务

#### RAGFlow 知识库助手

- **职责**：查询内部私有知识库
- **工具**：
  - `get_assistant_list`：获取可用的知识库助手列表
  - `create_ask_delete`：向知识库助手提问
- **特点**：基于 RAG 技术，检索非结构化文档
- **适用场景**：需要查询内部文档、技术资料的任务

### 多智能体协同流程

```
用户任务
  │
  ▼
主智能体分析任务
  │
  ├─ 需要网络信息？ ──是──▶ 调用网络搜索助手
  │
  ├─ 需要数据库信息？ ──是──▶ 调用数据库查询助手
  │
  ├─ 需要知识库信息？ ──是──▶ 调用 RAGFlow 助手
  │
  ├─ 需要读取上传文件？ ──是──▶ 调用文件读取工具
  │
  ▼
主智能体汇总多源信息
  │
  ├─ 信息充分？ ──否──▶ 继续检索（回到上面）
  │
  ▼ 是
生成 Markdown 报告
  │
  ├─ 需要 PDF？ ──是──▶ 转换为 PDF
  │
  ▼
返回最终回答 + 文件列表
```

---

## 数据流详解

### 完整请求生命周期

一次完整的深度研究任务经历以下阶段：

#### 阶段一：任务接收

```
前端 POST /api/task { query: "..." }
  │
  ▼
后端生成 thread_id (UUID)
  │
  ▼
创建会话目录 app/output/session_{thread_id}/
  │
  ▼
设置 ContextVar (thread_id, session_dir)
  │
  ▼
启动后台异步任务 run_deep_agent()
  │
  ▼
返回 { status: "started", thread_id: "..." }
```

#### 阶段二：WebSocket 连接

```
前端连接 WebSocket /ws/{thread_id}
  │
  ▼
后端验证 thread_id
  │
  ▼
建立 WebSocket 连接，加入连接池
  │
  ▼
等待事件推送
```

#### 阶段三：智能体执行

```
run_deep_agent() 执行中
  │
  ▼
主智能体接收任务
  │
  ▼
中间件捕获事件 → monitor 收集
  │
  ├─ assistant_call → 推送到前端
  ├─ tool_start → 推送到前端
  ├─ tool_end → 推送到前端
  ├─ result → 推送到前端
  └─ error → 推送到前端
  │
  ▼
子智能体执行工具调用
  │
  ├─ 网络搜索助手 → Tavily API
  ├─ 数据库查询助手 → MySQL
  └─ RAGFlow 助手 → RAGFlow 服务
  │
  ▼
主智能体汇总结果
  │
  ▼
调用文件工具生成报告
  │
  ▼
final_answer 事件推送到前端
```

#### 阶段四：结果展示与文件下载

```
前端接收 final_answer 事件
  │
  ▼
展示最终回答
  │
  ▼
展示文件列表（Markdown/PDF）
  │
  ▼
用户点击下载
  │
  ▼
前端请求 GET /api/download?thread_id=...&filename=...
  │
  ▼
后端返回文件
```

### 事件流设计

系统通过 WebSocket 推送以下类型的事件：

| 事件类型 | 触发时机 | 数据内容 |
|---------|---------|---------|
| `assistant_call` | 主智能体调用子智能体时 | assistant_name, args |
| `tool_start` | 工具开始执行时 | tool_name, args |
| `tool_end` | 工具执行完成时 | tool_name, result |
| `result` | 子智能体返回结果时 | assistant_name, result |
| `final_answer` | 主智能体最终回答时 | answer, files |
| `error` | 发生异常时 | error_message, traceback |

事件数据结构示例：
```json
{
  "type": "monitor_event",
  "event": "tool_start",
  "message": "开始执行工具: 数据库表名查询工具：list_sql_tables",
  "data": {
    "tool_name": "数据库表名查询工具：list_sql_tables",
    "args": {}
  },
  "timestamp": "2026-08-20T17:28:25.121849"
}
```

---

## 后端模块设计

### 目录结构与职责

```
app/
├── agent/              # 智能体层
│   ├── subagents/      # 子智能体实现
│   │   ├── network_search_agent.py   # 网络搜索助手
│   │   ├── database_query_agent.py   # 数据库查询助手
│   │   └── ragflow_agent.py          # RAGFlow 知识库助手
│   ├── main_agent.py   # 主智能体组装与执行入口
│   ├── llm.py          # 大模型初始化
│   └── prompts.py      # Prompt 加载
├── api/                # API 层
│   ├── server.py       # FastAPI 应用与路由
│   ├── monitor.py      # 事件监控与 WebSocket 推送
│   └── context.py      # ContextVar 会话上下文
├── prompt/             # Prompt 模板
│   └── prompts.yml     # 主智能体和子智能体提示词
├── ragflow/            # RAGFlow 配置与调用
├── tools/              # 工具层
│   ├── tavily_search.py    # 网络搜索工具
│   ├── mysql_tools.py      # 数据库查询工具
│   ├── ragflow_tools.py    # RAGFlow 知识库工具
│   ├── file_tools.py       # 文件读取工具
│   └── report_tools.py     # Markdown/PDF 生成工具
├── utils/              # 通用工具
│   ├── path_utils.py       # 路径解析
│   └── markdown_utils.py   # Markdown/PDF 转换
├── output/             # 运行时生成：会话工作目录
└── updated/            # 运行时生成：上传文件暂存
```

### 核心模块详解

#### 1. main_agent.py - 主智能体

**职责**：组装主智能体，提供执行入口 `run_deep_agent()`

**核心功能**：
- 创建 DeepAgents 主智能体实例
- 注册子智能体（网络搜索、数据库查询、RAGFlow）
- 注册主智能体工具（文件读取、Markdown生成、PDF转换）
- 提供异步执行入口，接收任务并返回结果

**关键设计**：
- 使用 `create_deep_agent()` 创建主智能体
- 子智能体以字典形式注册，主智能体通过工具调用方式调度
- 执行过程中通过中间件收集事件，推送到前端

#### 2. llm.py - 大模型初始化

**职责**：统一初始化大模型实例，供所有智能体复用

**核心功能**：
- 从 `.env` 读取模型配置（base_url, api_key, model_name）
- 使用 LangChain 的 `init_chat_model()` 创建模型实例
- 使用 OpenAI 兼容协议，支持多种大模型服务

**关键设计**：
- 模型实例全局单例，避免重复初始化
- 使用 `load_dotenv(find_dotenv())` 自动查找 `.env` 文件
- 通过环境变量切换模型服务，无需修改代码

#### 3. server.py - FastAPI 应用

**职责**：定义所有 HTTP 接口和 WebSocket 接口

**接口清单**：

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/task` | POST | 启动一次深度研究任务 |
| `/api/task/{thread_id}/cancel` | POST | 取消指定任务 |
| `/api/upload` | POST | 上传文件到当前会话 |
| `/api/files` | GET | 列出会话目录中的文件 |
| `/api/download` | GET | 下载指定文件 |
| `/ws/{thread_id}` | WebSocket | 实时推送执行事件 |

**关键设计**：
- 任务异步执行，立即返回 thread_id
- WebSocket 连接池管理，支持多会话并发
- 文件上传保存到会话独立目录

#### 4. monitor.py - 事件监控

**职责**：收集智能体执行过程中的事件，通过 WebSocket 推送到前端

**核心功能**：
- 定义事件类型（assistant_call, tool_start, tool_end, result, final_answer, error）
- 提供事件收集接口
- 管理 WebSocket 连接池
- 将事件推送到对应会话的前端连接

**关键设计**：
- 使用 DeepAgents 中间件机制捕获事件
- 事件按 thread_id 路由到对应 WebSocket 连接
- 事件包含时间戳，前端可按时间排序展示

#### 5. context.py - 会话上下文

**职责**：使用 ContextVar 管理当前会话的 thread_id 和 session_dir

**核心功能**：
- 定义 `thread_id_var` 和 `session_dir_var` 两个 ContextVar
- 提供设置和获取上下文的函数
- 确保异步任务中每个协程有独立的上下文

**关键设计**：
- 使用 Python `contextvars.ContextVar` 而非全局变量
- 异步框架中全局变量会被多个协程共享，ContextVar 能保证隔离
- 深层工具调用通过 ContextVar 获取当前会话身份，无需层层传参

#### 6. mysql_tools.py - 数据库工具

**职责**：封装 MySQL 数据库查询功能，供数据库查询助手调用

**工具清单**：

| 工具 | 功能 |
|------|------|
| `list_sql_tables` | 查询数据库中有哪些表 |
| `get_table_data` | 预览表结构和前几行数据 |
| `execute_sql_query` | 执行 SQL 查询语句 |

**关键设计**：
- 分步执行策略：先查表名，再看结构，最后执行 SQL
- 减少 SQL 幻觉：让模型先了解 Schema，再生成查询
- 只读查询：限制执行权限，避免数据修改

---

## 前端架构

### 技术栈

- **框架**：React 19
- **构建工具**：Vite 7
- **UI 组件库**：Ant Design
- **样式方案**：Tailwind CSS
- **状态管理**：React Hooks (useState, useEffect, useRef)
- **HTTP 客户端**：fetch API
- **WebSocket**：原生 WebSocket API

### 核心组件

| 组件 | 职责 |
|------|------|
| App | 主应用组件，管理全局状态 |
| ChatInput | 任务输入框，支持发送和清空 |
| EventTimeline | 事件流时间线，展示执行过程 |
| FileUpload | 文件上传区域，支持拖拽上传 |
| FileList | 文件列表，展示生成的文件并支持下载 |
| TaskExamples | 任务示例快捷按钮 |

### 数据流

```
用户输入任务
  │
  ▼
POST /api/task → 获取 thread_id
  │
  ▼
建立 WebSocket 连接 /ws/{thread_id}
  │
  ▼
监听 WebSocket 消息
  │
  ├─ assistant_call → 添加到事件流
  ├─ tool_start → 添加到事件流
  ├─ tool_end → 添加到事件流
  ├─ result → 添加到事件流
  ├─ final_answer → 展示最终回答 + 文件列表
  └─ error → 展示错误信息
  │
  ▼
用户点击下载文件
  │
  ▼
GET /api/download?thread_id=...&filename=...
```

### Vite 代理配置

前端开发环境通过 Vite 代理将请求转发到后端：

```typescript
// vite.config.ts
server: {
  port: 5173,
  proxy: {
    "/api": {
      target: "http://localhost:8000",
      changeOrigin: true
    },
    "/ws": {
      target: "ws://localhost:8000",
      ws: true
    }
  }
}
```

---

## 关键技术选型

### 1. DeepAgents vs 原生 LangGraph

**选择**：DeepAgents 0.5.7

**原因**：
- DeepAgents 是 LangChain 团队推出的高层框架，专门针对多智能体场景
- 内置主从架构、子智能体调度、长任务管理等能力
- 相比原生 LangGraph，减少了大量样板代码
- 提供中间件机制，便于事件监控和治理

**权衡**：
- 深度定制不如原生 LangGraph 灵活
- 框架更新较快，API 可能有变化

### 2. FastAPI vs Flask

**选择**：FastAPI

**原因**：
- 原生支持异步，适合长任务和 WebSocket
- 自动生成 API 文档（Swagger UI）
- 类型提示支持，开发体验好
- 性能优异，基于 Starlette 和 Pydantic

### 3. WebSocket vs SSE

**选择**：WebSocket

**原因**：
- 双向通信，前端可以发送取消指令
- 适合实时事件推送
- 连接建立后开销小
- 支持二进制数据传输

**权衡**：
- 相比 SSE，实现稍复杂
- 需要管理连接池和重连

### 4. MySQL vs PostgreSQL

**选择**：MySQL 8.4

**原因**：
- 教学场景，MySQL 更普及，用户更熟悉
- Docker 镜像启动快，资源占用小
- 项目使用 mysql-connector-python，兼容性好

### 5. uv vs pip/poetry

**选择**：uv

**原因**：
- 速度极快，比 pip 快 10-100 倍
- 同时管理 Python 版本和依赖
- 兼容 pyproject.toml 标准
- 锁文件机制，保证依赖一致性

### 6. Ant Design vs 其他 UI 库

**选择**：Ant Design

**原因**：
- 组件丰富，适合企业级应用
- 中文文档完善
- 与 Tailwind CSS 配合使用，样式灵活
- 时间线、上传、列表等组件适合本项目场景

---

## 设计决策与权衡

### 1. 为什么用主从架构而不是单智能体？

**决策**：采用一主三从的多智能体架构

**理由**：
- 不同信息来源的查询逻辑差异很大，单智能体难以同时优化
- 子智能体可以独立开发、测试和优化
- 主智能体只负责调度，职责单一，Prompt 更稳定
- 便于扩展新的信息来源（只需添加新的子智能体）

**权衡**：
- 系统复杂度增加
- 多智能体之间的信息传递有 Token 开销
- 调试难度增加

### 2. 为什么分步执行数据库查询而不是直接生成 SQL？

**决策**：数据库查询助手采用 list_sql_tables → get_table_data → execute_sql_query 的分步执行策略

**理由**：
- 减少 SQL 幻觉：让模型先了解 Schema，再生成查询
- 提高准确性：表名和字段名是真实的，不是模型编造的
- 可观察性：每一步都有事件推送，便于调试
- 适用于未知数据库：不需要预先知道表结构

**权衡**：
- 多次工具调用，增加延迟和 Token 消耗
- 对于简单查询，可能显得冗余

### 3. 为什么用 ContextVar 而不是全局变量？

**决策**：使用 Python contextvars.ContextVar 管理会话上下文

**理由**：
- 异步框架中，全局变量会被多个协程共享
- ContextVar 能保证每个协程有独立的上下文
- 深层工具调用可以直接获取当前会话身份，无需层层传参
- 这是 Python 异步编程的最佳实践

**权衡**：
- 理解成本稍高
- 需要注意上下文复制的时机

### 4. 为什么文件保存在会话目录而不是统一目录？

**决策**：每个会话有独立的工作目录 `app/output/session_{thread_id}/`

**理由**：
- 会话隔离：不同任务的文件不会混淆
- 便于清理：删除会话时只需删除对应目录
- 安全性：用户只能访问自己会话的文件
- 可追溯：每个任务的产物都有独立记录

**权衡**：
- 磁盘空间占用增加
- 需要定期清理过期会话目录

### 5. 为什么用 Markdown 作为中间格式？

**决策**：先生成 Markdown 报告，再按需转换为 PDF

**理由**：
- Markdown 格式简单，大模型生成质量高
- 便于编辑和版本控制
- 可以转换为多种格式（PDF、HTML、Word等）
- 前端可以直接渲染展示

**权衡**：
- PDF 转换需要额外的库和字体配置
- 复杂排版的 Markdown 转 PDF 可能有格式问题

---

## 总结

Deepsearch-Agents 项目的架构设计围绕以下核心原则：

1. **职责分离**：主智能体负责调度，子智能体负责执行，工具负责具体功能
2. **可观察性**：通过 WebSocket 实时推送执行过程，长任务不再是黑盒
3. **会话隔离**：每个任务有独立的上下文和工作目录，支持多用户并发
4. **可扩展性**：新增信息来源只需添加子智能体，新增交付格式只需添加工具
5. **工程化**：完整的接口设计、文件管理、错误处理，接近生产级应用

这些设计决策使得项目不仅是一个学习 DeepAgents 的实战案例，也是一个可以在此基础上继续扩展的企业级 Agent 应用骨架。
