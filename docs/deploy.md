# 部署指南

本文档详细说明 Deepsearch-Agents 项目的本地开发环境搭建和生产部署流程。

## 目录

- [环境要求](#环境要求)
- [本地开发部署](#本地开发部署)
  - [1. 克隆项目](#1-克隆项目)
  - [2. 安装后端依赖](#2-安装后端依赖)
  - [3. 配置环境变量](#3-配置环境变量)
  - [4. 启动 MySQL 教学库](#4-启动-mysql-教学库)
  - [5. （可选）准备 RAGFlow 知识库](#5-可选准备-ragflow-知识库)
  - [6. 启动后端服务](#6-启动后端服务)
  - [7. 启动前端服务](#7-启动前端服务)
  - [8. 验证部署](#8-验证部署)
- [常见问题排查](#常见问题排查)
- [生产部署建议](#生产部署建议)

---

## 环境要求

### 必需软件

| 软件 | 版本要求 | 说明 |
|------|---------|------|
| Python | 3.12.x | 项目要求 `>=3.12,<3.13`，推荐 3.12.13 |
| uv | 最新版 | Python 包管理工具，替代 pip |
| Node.js | 20.x+ | 前端运行环境 |
| pnpm | 最新版 | 前端包管理工具 |
| Docker | 最新版 | 用于启动 MySQL 教学库 |
| Docker Compose | 最新版 | 随 Docker 一起安装 |

### API Key 准备

| 服务 | 是否必需 | 获取地址 | 说明 |
|------|---------|---------|------|
| 大模型 API | **必需** | 硅基流动 / 通义千问 / DeepSeek | 支持 OpenAI 兼容接口的大模型服务 |
| Tavily API | **推荐** | https://app.tavily.com/ | 网络搜索功能必需，免费额度足够开发使用 |
| RAGFlow | 可选 | 自行部署 | 私有知识库功能，需单独部署 RAGFlow 服务 |

### 推荐的大模型服务

本项目使用 OpenAI 兼容接口，以下服务均可使用：

| 服务 | Base URL | 推荐模型 | 特点 |
|------|---------|---------|------|
| 硅基流动 | `https://api.siliconflow.cn/v1` | `Pro/zai-org/GLM-5.1` | 国内访问快，免费额度充足 |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-max` | 阿里云官方，稳定可靠 |
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` | 推理能力强，价格便宜 |

---

## 本地开发部署

### 1. 克隆项目

```bash
git clone <your-repo-url>
cd Deepsearch-Agents
```

### 2. 安装后端依赖

项目使用 `uv` 管理 Python 依赖。如果尚未安装 uv：

```bash
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

安装项目依赖：

```bash
# 在项目根目录执行
uv sync
```

`uv sync` 会自动：
- 读取 `pyproject.toml` 中的依赖声明
- 创建虚拟环境（`.venv` 目录）
- 安装所有依赖
- 使用 `.python-version` 文件中指定的 Python 版本（3.12）

> **注意**：如果系统中没有 Python 3.12，uv 会自动下载安装。如果下载速度慢，可以配置国内镜像源：
> ```bash
> # 配置 PyPI 镜像（清华源）
> $env:UV_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple"
> uv sync
> ```

### 3. 配置环境变量

复制环境变量模板：

```bash
# Windows (PowerShell)
copy .env.example .env

# macOS / Linux
cp .env.example .env
```

编辑 `.env` 文件，填入你的 API Key 和配置：

```bash
# ========== LLM 配置 ==========
# 使用硅基流动（推荐，国内访问快）
OPENAI_BASE_URL=https://api.siliconflow.cn/v1
OPENAI_API_KEY=你的硅基流动_API_KEY
LLM_QWEN_MAX=Pro/zai-org/GLM-5.1

# 或使用通义千问
# OPENAI_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
# OPENAI_API_KEY=你的通义千问_API_KEY
# LLM_QWEN_MAX=qwen-max

# 或使用 DeepSeek
# OPENAI_BASE_URL=https://api.deepseek.com/v1
# OPENAI_API_KEY=你的DeepSeek_API_KEY
# LLM_QWEN_MAX=deepseek-chat

# ========== Tavily 配置（网络搜索必需） ==========
TAVILY_API_KEY=你的_TAVILY_API_KEY

# ========== RAGFlow 配置（可选，私有知识库） ==========
RAGFLOW_API_URL=http://your-ragflow-host
RAGFLOW_API_KEY=ragflow-your-api-key

# ========== MySQL 配置 ==========
MYSQL_USER=root
MYSQL_PASSWORD=root
MYSQL_DATABASE=deepsearch_db
MYSQL_HOST=localhost
MYSQL_PORT=3307
MYSQL_CHARSET=utf8mb4
MYSQL_COLLATION=utf8mb4_unicode_ci
MYSQL_SQL_MODE=TRADITIONAL
```

> **重要**：`.env` 文件包含敏感信息，已被 `.gitignore` 排除，不会被提交到 Git 仓库。

### 4. 启动 MySQL 教学库

项目提供了 Docker Compose 配置，用于快速启动 MySQL 教学环境。

```bash
# 在项目根目录执行
docker compose -f docker/docker-compose.yaml up -d
```

这会启动一个 MySQL 8.4 容器，包含：
- 数据库：`deepsearch_db`
- 端口：`3307`（避免与本机 3306 冲突）
- 用户名：`root`
- 密码：`root`
- 初始化数据：药品、库存、销售记录三张表的模拟数据

验证 MySQL 是否启动成功：

```bash
# 查看容器状态
docker ps | grep deepsearch-mysql

# 连接数据库查看表
docker exec deepsearch-mysql mysql -uroot -proot -e "USE deepsearch_db; SHOW TABLES;"
```

预期输出：
```
+--------------------------+
| Tables_in_deepsearch_db |
+--------------------------+
| drugs                    |
| inventory                |
| sales_records            |
+--------------------------+
```

> **注意**：首次启动时，MySQL 会自动执行 `docker/mysql/mysql.sql` 初始化脚本。如果数据卷已存在，不会重复执行。如需重新初始化，删除数据卷后重启：
> ```bash
> docker compose -f docker/docker-compose.yaml down -v
> docker compose -f docker/docker-compose.yaml up -d
> ```

### 5. （可选）准备 RAGFlow 知识库

RAGFlow 是一个开源的 RAG（检索增强生成）引擎，用于私有知识库问答。

如果需要使用 RAGFlow 功能：

1. **部署 RAGFlow 服务**：参考 [RAGFlow 官方文档](https://ragflow.io/docs/dev/) 进行部署
2. **创建知识库**：上传文档（PDF/Word/Excel等）创建知识库
3. **创建聊天助手**：在 RAGFlow 中创建关联知识库的聊天助手
4. **获取 API Key**：在 RAGFlow 个人设置中获取 API Key
5. **配置 .env**：填入 `RAGFLOW_API_URL` 和 `RAGFLOW_API_KEY`

项目的 `docs/knowledge_base/` 目录提供了一些示例 PDF，可用于创建测试知识库。

> **如果暂时不使用 RAGFlow**：可以跳过此步骤。只有任务触发 RAGFlow 助手时才会依赖相关配置，其他功能（网络搜索、数据库查询、文件读取）不受影响。

### 6. 启动后端服务

```bash
# 在项目根目录执行
uv run uvicorn app.api.server:app --host 0.0.0.0 --port 8000 --reload
```

参数说明：
- `app.api.server:app`：FastAPI 应用入口
- `--host 0.0.0.0`：监听所有网络接口（允许局域网访问）
- `--port 8000`：后端端口
- `--reload`：开发模式，代码修改后自动重启

后端启动成功后，会看到类似输出：
```
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

验证后端是否正常：

```bash
# 访问 API 文档
curl http://localhost:8000/docs

# 或在浏览器中打开
# http://localhost:8000/docs
```

### 7. 启动前端服务

```bash
# 进入前端目录
cd frontend

# 安装依赖（首次执行）
pnpm install

# 启动开发服务器
pnpm dev
```

前端启动成功后，会看到类似输出：
```
  VITE v7.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

> **注意**：前端默认通过 Vite 代理将 `/api` 和 `/ws` 请求转发到 `http://localhost:8000`。如果后端端口不是 8000，需要修改 `frontend/vite.config.ts` 中的代理配置，或在 `frontend/.env.local` 中配置：
> ```bash
> VITE_API_BASE_URL=http://localhost:8000
> VITE_WS_BASE_URL=ws://localhost:8000
> ```

### 8. 验证部署

1. **打开前端页面**：在浏览器中访问 http://localhost:5173
2. **测试数据库查询**：输入"查询数据库中有哪些药品"，点击发送
3. **观察事件流**：页面应显示主智能体调用数据库查询助手、工具调用等事件
4. **查看结果**：任务完成后应显示药品列表

如果一切正常，恭喜！项目已成功部署。

---

## 常见问题排查

### 1. `uv sync` 失败或下载慢

**问题**：依赖下载超时或速度很慢。

**解决方案**：配置国内 PyPI 镜像源：
```bash
# Windows (PowerShell)
$env:UV_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple"
uv sync
```

### 2. Python 版本不兼容

**问题**：报错 `Python version 3.13 is not supported` 或类似。

**解决方案**：项目要求 Python `>=3.12,<3.13`。使用 uv 会自动管理 Python 版本：
```bash
# 确保 .python-version 文件存在且内容为 3.12
uv python install 3.12
uv sync
```

### 3. MySQL 容器启动失败

**问题**：端口被占用或容器启动失败。

**解决方案**：
- 检查 3307 端口是否被占用：`netstat -ano | findstr 3307`
- 如果被占用，修改 `docker/docker-compose.yaml` 中的端口映射
- 查看容器日志：`docker logs deepsearch-mysql`

### 4. 后端启动失败：模块找不到

**问题**：报错 `ModuleNotFoundError: No module named 'xxx'`。

**解决方案**：确保在项目根目录执行 `uv sync` 安装了所有依赖，然后使用 `uv run` 启动后端：
```bash
uv run uvicorn app.api.server:app --host 0.0.0.0 --port 8000
```

### 5. 大模型调用失败

**问题**：任务执行时报错或无响应，可能是 API Key 无效或网络问题。

**解决方案**：
- 检查 `.env` 中的 `OPENAI_API_KEY` 是否正确
- 检查 `OPENAI_BASE_URL` 是否与 API Key 对应
- 测试 API 是否可用：
  ```bash
  curl https://api.siliconflow.cn/v1/models -H "Authorization: Bearer 你的API_KEY"
  ```
- 检查模型名是否正确（硅基流动用 `Pro/zai-org/GLM-5.1`，通义千问用 `qwen-max`）

### 6. Tavily 搜索失败

**问题**：网络搜索助手报错或无结果。

**解决方案**：
- 检查 `.env` 中的 `TAVILY_API_KEY` 是否正确
- 在 https://app.tavily.com/ 确认 API Key 有效且有额度
- 测试 Tavily API：
  ```bash
  curl -X POST https://api.tavily.com/search \
    -H "Content-Type: application/json" \
    -d '{"api_key": "你的TAVILY_KEY", "query": "test"}'
  ```

### 7. 前端无法连接后端

**问题**：前端页面打开但任务无法执行，控制台报网络错误。

**解决方案**：
- 确认后端已启动：访问 http://localhost:8000/docs
- 检查 `frontend/vite.config.ts` 中的代理目标是否正确
- 检查浏览器控制台的具体错误信息

### 8. WebSocket 连接失败

**问题**：事件流不更新，控制台报 WebSocket 连接错误。

**解决方案**：
- 确认后端已启动且支持 WebSocket
- 检查前端 `VITE_WS_BASE_URL` 配置
- 检查是否有防火墙或代理阻止 WebSocket 连接

---

## 生产部署建议

本项目主要用于学习和演示，如需部署到生产环境，建议考虑以下改进：

### 1. 后端部署

- 使用 Gunicorn + Uvicorn Workers 替代单进程 Uvicorn
- 配置 Nginx 反向代理，处理静态文件和 HTTPS
- 使用 Systemd 或 Docker 管理进程，确保服务自动重启
- 配置日志轮转，避免日志文件过大

### 2. 数据库

- 使用云数据库（如阿里云 RDS、腾讯云 CDB）替代本地 Docker MySQL
- 配置数据库备份策略
- 使用连接池优化数据库连接

### 3. 大模型 API

- 使用稳定的企业级 API 服务
- 配置 API 调用限流和重试机制
- 考虑使用多个模型服务做负载均衡和故障转移

### 4. 安全

- 添加用户认证和授权机制
- 配置 CORS 白名单
- 对上传文件进行安全扫描
- 加密存储敏感配置

### 5. 可观测性

- 接入 APM 工具（如 Prometheus + Grafana）
- 配置结构化日志
- 添加健康检查接口
- 设置告警规则

### 6. 容器化部署

项目可以使用 Docker 容器化部署，建议：
- 为后端和前端分别编写 Dockerfile
- 使用 docker-compose 编排所有服务
- 使用 Kubernetes 进行大规模部署和管理

---

## 下一步

- 查看 [演示指南](demo.md) 了解如何演示项目功能
- 查看 [架构说明](architecture.md) 深入理解项目设计
- 查看 [配置说明](configuration.md) 了解所有可配置项
