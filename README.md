# Insurance-Agent

这是我跟随课程学习保险商城与智能客服开发时整理的练习项目。主要练习如何将商品查询、意图识别、条款检索和多轮对话串联起来。仅用于学习，不提供实际投保建议。

## 请求流程

```mermaid
flowchart LR
  UI[React 商城] --> API[FastAPI]
  API --> DB[(PostgreSQL)]
  API --> Router[意图路由]
  Router --> Chat[闲聊]
  Router --> Advisor[保险顾问]
  Advisor --> RAG[条款检索]
  RAG --> Milvus[(Milvus)]
```

## 本地运行

准备 Docker Compose、Python 3.14、uv、Node.js 和 npm。以下 PowerShell 命令均从仓库根目录开始。仅在本地开发环境运行。

1. 启动基础服务。先复制配置，再填写 deploy/.env 中的两个独立强密码和 user.yaml 中的 DashScope 密钥。

```powershell
cd deploy
Copy-Item .env.example .env
Copy-Item milvus/user.example.yaml milvus/user.yaml
# 填写配置后执行
docker compose up -d
docker compose ps
```

2. 新开终端启动后端。数据库密码须与上一步一致。填写自己的 DeepSeek、DashScope、MinerU 凭据，核对模型名称与服务地址。调用外部服务可能产生费用。

```powershell
cd agent-service
Copy-Item .env.example .env
# 填写配置后执行
uv sync --frozen
uv run python -m app.main
```

3. 新开终端启动前端。

```powershell
cd frontend
npm ci
npm run dev
```

访问 http://localhost:5173 ，后端接口文档位于 http://127.0.0.1:8001/docs 。

## 知识库与实验

原始保险条款、课程附件和文档解析结果未随仓库发布。自行准备有权使用的文件，按产品记录对应的文件名放入 agent-service/data/raw/kb/ 。确认产品数据已初始化，并确认文件可交给第三方解析服务后，在 agent-service 下执行以下命令。

```powershell
uv run python -m scripts.ingest_rag
```

agent-service/notebooks 存放分阶段学习实验，已清除运行输出。部分实验依赖课程数据或本地服务，无法直接复现。请勿提交个人密钥、真实保单或客户信息。
