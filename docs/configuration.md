# 配置说明

本文档详细说明 Deepsearch-Agents 项目的所有可配置项，包括环境变量、前端配置、Docker 配置和 Prompt 配置。

## 目录

- [环境变量配置 (.env)](#环境变量配置-env)
  - [LLM 配置](#llm-配置)
  - [Tavily 配置](#tavily-配置)
  - [RAGFlow 配置](#ragflow-配置)
  - [MySQL 配置](#mysql-配置)
- [前端配置](#前端配置)
  - [Vite 代理配置](#vite-代理配置)
  - [环境变量](#环境变量)
- [Docker 配置](#docker-配置)
  - [docker-compose.yaml](#docker-composeyaml)
  - [MySQL 初始化脚本](#mysql-初始化脚本)
- [Prompt 配置](#prompt-配置)
- [Python 依赖配置](#python-依赖配置)

---

## 环境变量配置 (.env)

项目通过 `.env` 文件管理所有环境变量。复制 `.env.example` 为 `.env` 后进行配置。

### LLM 配置

大模型使用 OpenAI 兼容接口，支持多种大模型服务。

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `OPENAI_BASE_URL` | 是 | - | OpenAI 兼容接口的 Base URL |
| `OPENAI_API_KEY` | 是 | - | 大模型 API Key |
| `LLM_QWEN_MAX` | 是 | - | 模型名称 |

#### 配置示例：硅基流动（推荐）

```bash
OPENAI_BASE_URL=https://api.siliconflow.cn/v1
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
LLM_QWEN_MAX=Pro/zai-org/GLM-5.1
```

**获取 API Key**：
1. 访问 https://cloud.siliconflow.cn/
2. 注册并登录
3. 在「API 密钥」页面创建新的 API Key
4. 复制 Key 填入 `.env`

**可用模型**：
- `Pro/zai-org/GLM-5.1`：智谱 GLM-5.1，综合能力强
- `Qwen/Qwen2.5-72B-Instruct`：通义千问 72B，开源模型
- `deepseek-ai/DeepSeek-V3`：DeepSeek V3，推理能力强

#### 配置示例：通义千问

```bash
OPENAI_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
LLM_QWEN_MAX=qwen-max
```

**获取 API Key**：
1. 访问 https://dashscope.console.aliyun.com/
2. 注册并登录阿里云
3. 开通 DashScope 服务
4. 在「API-KEY 管理」页面创建 API Key

**可用模型**：
- `qwen-max`：通义千问最大模型，综合能力最强
- `qwen-plus`：通义千问增强版，性价比高
- `qwen-turbo`：通义千问快速版，响应速度快

#### 配置示例：DeepSeek

```bash
OPENAI_BASE_URL=https://api.deepseek.com/v1
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
LLM_QWEN_MAX=deepseek-chat
```

**获取 API Key**：
1. 访问 https://platform.deepseek.com/
2. 注册并登录
3. 在「API Keys」页面创建 API Key

**可用模型**：
- `deepseek-chat`：DeepSeek 对话模型
- `deepseek-reasoner`：DeepSeek 推理模型，支持深度思考

### Tavily 配置

Tavily 是专为 AI Agent 设计的搜索 API，用于网络搜索功能。

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `TAVILY_API_KEY` | 推荐 | - | Tavily API Key |

#### 配置示例

```bash
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**获取 API Key**：
1. 访问 https://app.tavily.com/
2. 注册并登录
3. 在「API Keys」页面创建 API Key
4. 免费额度：每月 1000 次搜索，足够开发使用

**注意**：如果不配置 Tavily API Key，网络搜索助手功能将不可用，但数据库查询、文件读取等其他功能不受影响。

### RAGFlow 配置

RAGFlow 是开源的 RAG 引擎，用于私有知识库问答功能。

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `RAGFLOW_API_URL` | 可选 | - | RAGFlow 服务地址 |
| `RAGFLOW_API_KEY` | 可选 | - | RAGFlow API Key |

#### 配置示例

```bash
RAGFLOW_API_URL=http://localhost:9380
RAGFLOW_API_KEY=ragflow-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**获取 API Key**：
1. 部署 RAGFlow 服务（参考 https://ragflow.io/docs/dev/）
2. 登录 RAGFlow 管理界面
3. 在「设置」→「API Key」页面创建 API Key
4. 创建知识库和聊天助手

**注意**：如果不配置 RAGFlow，私有知识库助手功能将不可用，但其他功能不受影响。

### MySQL 配置

MySQL 用于存储结构化业务数据，供数据库查询助手使用。

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `MYSQL_USER` | 是 | `root` | 数据库用户名 |
| `MYSQL_PASSWORD` | 是 | `root` | 数据库密码 |
| `MYSQL_DATABASE` | 是 | `deepsearch_db` | 数据库名称 |
| `MYSQL_HOST` | 是 | `localhost` | 数据库主机地址 |
| `MYSQL_PORT` | 是 | `3307` | 数据库端口 |
| `MYSQL_CHARSET` | 否 | `utf8mb4` | 字符集 |
| `MYSQL_COLLATION` | 否 | `utf8mb4_unicode_ci` | 排序规则 |
| `MYSQL_SQL_MODE` | 否 | `TRADITIONAL` | SQL 模式 |

#### 配置示例

```bash
MYSQL_USER=root
MYSQL_PASSWORD=root
MYSQL_DATABASE=deepsearch_db
MYSQL_HOST=localhost
MYSQL_PORT=3307
MYSQL_CHARSET=utf8mb4
MYSQL_COLLATION=utf8mb4_unicode_ci
MYSQL_SQL_MODE=TRADITIONAL
```

**注意**：
- 项目默认使用 3307 端口，避免与本机 3306 端口的 MySQL 冲突
- 如果使用 Docker 启动 MySQL，配置需与 `docker/docker-compose.yaml` 一致
- 字符集建议使用 `utf8mb4`，支持完整的 Unicode 字符（包括 emoji）

---

## 前端配置

### Vite 代理配置

前端开发环境通过 Vite 代理将 API 和 WebSocket 请求转发到后端。

配置文件：`frontend/vite.config.ts`

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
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
});
```

#### 配置项说明

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `server.port` | 前端开发服务器端口 | `5173` |
| `server.proxy["/api"].target` | API 请求代理目标 | `http://localhost:8000` |
| `server.proxy["/ws"].target` | WebSocket 请求代理目标 | `ws://localhost:8000` |

#### 修改后端端口

如果后端端口不是 8000，需要修改代理目标：

```typescript
// 后端运行在 8001 端口
server: {
  port: 5173,
  proxy: {
    "/api": {
      target: "http://localhost:8001",  // 修改这里
      changeOrigin: true
    },
    "/ws": {
      target: "ws://localhost:8001",  // 修改这里
      ws: true
    }
  }
}
```

### 环境变量

前端支持通过环境变量配置 API 地址。

配置文件：`frontend/.env.local`（需自行创建）

```bash
VITE_API_BASE_URL=http://localhost:8000
VITE_WS_BASE_URL=ws://localhost:8000
```

| 变量名 | 说明 | 默认值 |
|--------|------|--------|
| `VITE_API_BASE_URL` | API 基础 URL | `http://localhost:8000` |
| `VITE_WS_BASE_URL` | WebSocket 基础 URL | `ws://localhost:8000` |

**注意**：
- 环境变量必须以 `VITE_` 开头，才能在前端代码中访问
- `.env.local` 不会被提交到 Git 仓库
- 修改环境变量后需要重启前端开发服务器

---

## Docker 配置

### docker-compose.yaml

配置文件：`docker/docker-compose.yaml`

```yaml
name: deepsearch-agents

services:
  mysql:
    image: mysql:8.4
    container_name: deepsearch-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_PASSWORD:-root}
      MYSQL_ROOT_HOST: "%"
      MYSQL_DATABASE: ${MYSQL_DATABASE:-deepsearch_db}
      TZ: Asia/Shanghai
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --default-time-zone=+08:00
      - --sql-mode=TRADITIONAL
    ports:
      - "${MYSQL_PORT:-3306}:3306"
    volumes:
      - deepsearch_mysql_data:/var/lib/mysql
      - ./mysql/mysql.sql:/docker-entrypoint-initdb.d/01-init-pharma.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$${MYSQL_ROOT_PASSWORD} --silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

volumes:
  deepsearch_mysql_data:
```

#### 配置项说明

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `image` | MySQL 镜像版本 | `mysql:8.4` |
| `container_name` | 容器名称 | `deepsearch-mysql` |
| `MYSQL_ROOT_PASSWORD` | root 用户密码 | `root` |
| `MYSQL_DATABASE` | 初始化数据库名称 | `deepsearch_db` |
| `ports` | 端口映射 | `3307:3306`（通过环境变量） |
| `volumes` | 数据卷挂载 | 数据持久化 + 初始化脚本 |

#### 修改端口

如果需要修改 MySQL 端口，可以通过环境变量指定：

```bash
# 在 docker 目录下创建 .env 文件
MYSQL_PORT=3307
MYSQL_PASSWORD=root
MYSQL_DATABASE=deepsearch_db
```

或在启动时指定：

```bash
MYSQL_PORT=3307 docker compose up -d
```

### MySQL 初始化脚本

配置文件：`docker/mysql/mysql.sql`

该脚本在 MySQL 容器首次启动时自动执行，创建数据库表并插入模拟数据。

#### 数据表结构

| 表名 | 说明 | 主要字段 |
|------|------|---------|
| `drugs` | 药品信息表 | drug_id, generic_name, brand_name, category, specification, manufacturer, price |
| `inventory` | 库存信息表 | inventory_id, drug_id, warehouse, quantity, unit, update_time |
| `sales_records` | 销售记录表 | record_id, drug_id, sale_date, quantity, unit_price, total_amount, customer |

#### 重新初始化数据

如果数据卷已存在，MySQL 不会重复执行初始化脚本。如需重新初始化：

```bash
# 停止容器并删除数据卷
docker compose -f docker/docker-compose.yaml down -v

# 重新启动
docker compose -f docker/docker-compose.yaml up -d
```

---

## Prompt 配置

Prompt 模板文件：`app/prompt/prompts.yml`

该文件定义了主智能体和各子智能体的系统提示词。

### 配置结构

```yaml
main_agent:
  system_prompt: |
    你是一个深度研究助手...
    你可以调用以下助手：
    - 网络搜索助手
    - 数据库查询助手
    - RAGFlow 知识库助手

network_search_agent:
  system_prompt: |
    你是一个网络搜索专家...
    使用 internet_search 工具查询互联网信息。

database_query_agent:
  system_prompt: |
    你是一个数据库查询专家...
    按照以下步骤执行查询：
    1. 先查看有哪些表
    2. 查看相关表的结构
    3. 生成并执行 SQL 查询

ragflow_agent:
  system_prompt: |
    你是一个知识库问答专家...
    使用 RAGFlow 工具查询内部知识库。
```

### 修改 Prompt

可以根据实际需求修改各智能体的系统提示词：

1. 编辑 `app/prompt/prompts.yml`
2. 修改对应智能体的 `system_prompt`
3. 重启后端服务使配置生效

**注意**：
- Prompt 修改会直接影响智能体的行为和输出质量
- 建议在修改前备份原文件
- 可以通过实验不断优化 Prompt，找到最佳效果

---

## Python 依赖配置

### pyproject.toml

配置文件：`pyproject.toml`

该文件定义了 Python 项目的元数据和依赖声明。

#### 核心依赖

| 依赖包 | 版本 | 说明 |
|--------|------|------|
| `deepagents` | 0.5.7 | 多智能体框架 |
| `langchain` | 1.2.17 | LLM 应用框架 |
| `langgraph` | 1.1.10 | 图运行时 |
| `langchain-openai` | 1.2.1 | OpenAI 兼容模型 |
| `tavily-python` | 0.7.24 | Tavily 搜索 API |
| `mysql-connector-python` | - | MySQL 驱动 |
| `ragflow-sdk` | - | RAGFlow SDK |
| `pypdf` | - | PDF 读取 |
| `python-docx` | - | Word 读取 |
| `pandas` | - | 数据处理 |
| `openpyxl` | - | Excel 读取 |
| `reportlab` | - | PDF 生成 |
| `fastapi` | - | Web 框架 |
| `uvicorn` | - | ASGI 服务器 |
| `python-dotenv` | 1.2.2 | 环境变量加载 |
| `websockets` | - | WebSocket 支持 |

#### Python 版本要求

```toml
[project]
requires-python = ">=3.12,<3.13"
```

项目要求 Python 3.12.x，不支持 3.13 及以上版本。

### 添加新依赖

如需添加新的 Python 依赖：

```bash
# 使用 uv 添加依赖
uv add package_name

# 或指定版本
uv add package_name==1.0.0

# 开发依赖
uv add --dev package_name
```

### 同步依赖

```bash
# 安装 pyproject.toml 中声明的所有依赖
uv sync

# 升级依赖
uv lock --upgrade
uv sync
```

---

## 配置检查清单

部署前，确认以下配置项已正确设置：

- [ ] `.env` 文件已创建
- [ ] `OPENAI_BASE_URL` 已配置（与 API Key 对应）
- [ ] `OPENAI_API_KEY` 已配置（有效且有额度）
- [ ] `LLM_QWEN_MAX` 已配置（模型名正确）
- [ ] `TAVILY_API_KEY` 已配置（如需网络搜索功能）
- [ ] `RAGFLOW_API_URL` 和 `RAGFLOW_API_KEY` 已配置（如需知识库功能）
- [ ] `MYSQL_PORT` 与 Docker 配置一致
- [ ] `frontend/vite.config.ts` 代理目标与后端端口一致
- [ ] Docker MySQL 容器已启动
- [ ] 数据库表已初始化（drugs, inventory, sales_records）

---

## 常见配置问题

### Q: 如何切换不同的大模型服务？

A: 修改 `.env` 中的 `OPENAI_BASE_URL`、`OPENAI_API_KEY` 和 `LLM_QWEN_MAX` 三个变量，然后重启后端。无需修改代码。

### Q: 后端端口被占用怎么办？

A: 启动后端时指定其他端口：
```bash
uv run uvicorn app.api.server:app --host 0.0.0.0 --port 8001
```
同时修改 `frontend/vite.config.ts` 中的代理目标为 8001。

### Q: 前端端口被占用怎么办？

A: 修改 `frontend/vite.config.ts` 中的 `server.port` 为其他端口（如 5174），然后重启前端。

### Q: MySQL 端口 3307 被占用怎么办？

A: 修改 `.env` 中的 `MYSQL_PORT` 和 `docker/docker-compose.yaml` 中的端口映射，然后重启 MySQL 容器。

### Q: 如何使用自己的数据库数据？

A: 有两种方式：
1. 修改 `docker/mysql/mysql.sql` 初始化脚本，替换为自己的数据
2. 连接已有的 MySQL 数据库，修改 `.env` 中的 MySQL 配置指向已有数据库

### Q: Prompt 修改后不生效怎么办？

A: 确保重启了后端服务。Prompt 在服务启动时加载，修改后需要重启才能生效。
