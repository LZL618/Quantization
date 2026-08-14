# Quantization / QuantPilot

## 项目介绍

QuantPilot 是面向个股诊断、技术分析、基本面分析、选股与回测场景的 AI 量化投研工作台。平台将自然语言任务理解、真实市场数据获取、研究看板生成、自动验证与结果溯源连接成完整交付链路。

系统由 Next.js 平台、Python / FastAPI 市场数据服务、PostgreSQL / TimescaleDB 事实库、Redis 缓存与可选 ClickHouse 分析旁路组成。Agent 在执行前生成结构化 Run Plan 并预取数据；标准场景使用确定性模板生成看板，定制需求才调用模型做局部修改；构建、HTTP、数据绑定、金融图表、视觉质量和产物契约检查通过后才提交结果。

市场数据层统一封装行情、K 线、财务、公告、指标和回测能力，并采用“本地事实库优先、缓存复用、外部 Provider 补齐”的读取策略。平台同时提供权限、配额、任务恢复、评测与运行观测能力。

本项目仅用于研究与工程演示，不构成投资建议或收益承诺。仓库不包含 API 密钥、用户数据、行情数据库、生成工作区或本地依赖。

## 部署

### 1. 环境要求

- Node.js 20+（推荐当前 LTS）
- Python 3.11+
- Docker Desktop / Docker Compose
- `uv` Python 包管理器

### 2. 安装与配置

```bash
git clone https://github.com/Lzl618/Quantization.git
cd Quantization
npm ci
cp .env.example .env
cp .env.example .env.local
```

在 `.env.local` 中填写 `DEEPSEEK_API_KEY`，并为认证、管理员、市场数据和加密字段生成独立随机值。真实密钥不得提交到 Git。

### 3. 启动基础设施

```bash
npm run db:up
npm run db:init
```

如需 Loki、Grafana 与 Alloy：

```bash
npm run obs:up
```

### 4. 启动开发环境

```bash
npm run dev
```

默认访问 `http://127.0.0.1:3000`。也可以分别启动：

```bash
npm run dev:market
npm run dev:web
```

### 5. 构建与生产启动

```bash
npm run prisma:deploy
npm run build
npm run start
```

发布前建议执行：

```bash
npm run type-check
npm test
npm run release:check
```

