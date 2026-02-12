# AIHH — 塔罗牌 AI 应用后端

## 项目概述

AIHH 是一款塔罗牌 AI 应用的后端系统，提供塔罗占卜、每日运势、星座运势/配对、魔镜 AI 对话、金句、反省占卜等功能。通过 OpenRouter 接入多个大语言模型（GPT-4o、Claude、Gemini 等），使用 LangChain Go 构建 AI 对话流水线。

---

## 目录结构

```
/Users/lcj/www/aihh/
├── leo/                  # Go 后端 API 服务（核心）
├── leo_wiki/             # API 接口文档（按版本组织：v0.1 / v0.2 / v0.3）
├── aihh_test_pages/      # 前端测试页面（纯 JS，覆盖所有 API 模块）
├── AGENT.md              # 本文件 — 项目全面概述
└── CLAUDE.md             # Claude 专用指引
```

每个子目录都有**独立的 git 仓库**，根目录 git 仅管理 AI 文档。

---

## 技术栈

| 层面 | 技术 |
|------|------|
| 语言 | Go 1.24 |
| Web 框架 | Gin |
| ORM | GORM |
| 数据库 | PostgreSQL 13 |
| 缓存 | Redis |
| 文档数据库 | MongoDB（已集成，尚未启用） |
| AI SDK | LangChain Go (`github.com/tmc/langchaingo`) |
| AI 网关 | OpenRouter (`https://openrouter.ai/api/v1`) |
| 依赖注入 | Google Wire |
| 配置管理 | Viper (YAML) |
| 日志 | Zap + Promtail → Loki |
| 认证 | JWT (golang-jwt/v5) |
| API 文档 | Swagger (swaggo/gin-swagger) |
| 定时任务 | gocron |
| 部署 | Docker Compose |

---

## 后端架构（leo/）

### 分层架构

```
HTTP Request
    ↓
Middleware（签名验证、JWT 认证）
    ↓
Handler（HTTP 层：参数解析、响应封装）
    ↓
Service（业务逻辑层：核心业务处理）
    ↓
Repository（数据访问层：GORM 数据库操作）
    ↓
PostgreSQL / Redis
```

### Wire 依赖注入

所有层通过 Wire 自动装配，配置在 `leo/cmd/server/wire/wire.go`，生成文件为 `wire_gen.go`。

注入集合：`repositorySet` → `serviceSet` → `handlerSet` → `serverSet` → `promptSet` → `astrologySet`

### 入口文件

- **主服务**: `leo/cmd/server/main.go` — HTTP 服务器 (`:8000`) + MCP 服务器 (`:3001/:3002`)
- **任务服务**: `leo/cmd/task/` — 异步任务处理
- **数据库迁移**: `leo/cmd/migration/` — 独立迁移工具
- **金句导入**: `leo/cmd/import_quotes/` — 数据导入工具

---

## 核心业务模块

### 塔罗占卜 (Tarot)
- **路由**: `/tarot/reading`, `/tarot/question_tip`, `/tarot/augury_list`, `/tarot/feedback`
- **Handler**: `internal/handler/tarot.go`
- **Service**: `internal/service/tarot.go`
- **Prompt**: `prompts/augur/` — 占卜师系统提示词、问题提示模板、解读模板

### 每日运势 (Daily)
- **路由**: `/daily/reading`, `/daily/query`, `/daily/feedback`
- **Handler**: `internal/handler/daily.go`
- **Service**: `internal/service/daily.go`
- **Prompt**: `prompts/daily/daily_reading_template.yml`

### 星座运势 (Horoscope)
- **路由**: `/horoscope/today`
- **Handler**: `internal/handler/horoscope.go`
- **Service**: `internal/service/horoscope.go`
- **Prompt**: `prompts/horoscope/horoscope_template.yml`
- **依赖**: 外部 Python 占星服务 (`astrology-service`，端口 8001)

### 星座配对 (Matching)
- **路由**: `/matching/`
- **Handler**: `internal/handler/matching.go`
- **Service**: `internal/service/matching.go`
- **Prompt**: `prompts/matching/matching_template.yml`

### 魔镜对话 (Mirror Chat)
- **路由**: `/mirror/chat` (SSE 流式), `/mirror/summary`, `/mirror/list`, `/mirror/save`, `/mirror/feedback`, `/mirror/models`
- **Handler**: `internal/handler/mirror_chat.go`
- **Service**: `internal/service/mirror_session.go`
- **Prompt**: `prompts/mirror/mirror_prompts.yml`
- **特点**: 支持流式输出 (Server-Sent Events)，独立模型配置 (`mirror_model`)

### 反省占卜 (Reflect)
- **路由**: `/reflect/`
- **Handler**: `internal/handler/reflect.go`
- **Service**: `internal/service/reflect.go`
- **Prompt**: `prompts/reflect/` — 使用 Aria 占卜师角色，侧重自我觉察（Apple 审核友好）

### 金句 (Quote)
- **路由**: `/quote/`
- **Handler**: `internal/handler/quote.go`
- **Service**: `internal/service/quote.go`

### IAP 内购 (Purchase)
- **路由**: `/iap/`
- **Handler**: `internal/handler/purchase.go`
- **Service**: `internal/service/purchase.go`
- **功能**: Apple IAP 订阅验证

### 用户与设备
- **用户路由**: `/user/` — Apple 登录、匿名用户、JWT 认证
- **设备路由**: `/device/` — UUID 注册、推送 Token 管理
- **地理编码**: `/geocoding/` — 无需认证

### 管理后台
- **路由**: `/admin/`
- **Handler**: `internal/handler/admin.go`
- **认证**: Import Key

---

## API 设计

### 通用规范
- **风格**: RESTful JSON
- **基础路径**: `/api/v1/` 和 `/api/v2/`
- **认证**: JWT Bearer Token（部分接口可选认证或无需认证）

### 签名机制
- 所有请求需携带 SHA256 签名
- 参数: `app_key`, `timestamp`, `nonce`, `sign`
- 详见 `leo_wiki/v0.1/apis/signature.md`

### 公共请求参数
- `sys_ver` — 系统版本
- `app_ver` — 应用版本
- `device` — 设备标识
- `language` — 语言

### API 版本演进
- **v0.1**: 基础功能 — 用户、设备、塔罗、每日运势、魔镜、IAP
- **v0.2**: 审核版 — 反省占卜、金句、占卜 v2 升级
- **v0.3**: 扩展版 — 星座运势、星座配对

---

## AI 集成

### 架构
```
应用代码 → ChatService → LangChain Go → OpenRouter API → 大语言模型
```

### ChatService（核心 AI 服务）
- **文件**: `internal/service/chat_service.go`
- **方法**:
  - `ChatCompletion()` — 非流式对话
  - `ChatCompletionStream()` — 流式对话 (SSE)
  - `ResolveModel()` — 模型选择逻辑
  - `GetMirrorModel()` — 魔镜专用模型选择

### 支持的模型（通过 OpenRouter）
| ID | 模型 |
|----|------|
| 10 | openai/gpt-4o-mini |
| 11 | openai/gpt-4o |
| 20 | anthropic/claude-haiku-4.5 |
| 21 | anthropic/claude-sonnet-4.5 |
| 30 | google/gemini-2.5-flash |
| 50 | deepseek/deepseek-chat-v3-0324 |
| 60 | z-ai/glm-4.6 |

### Prompt 管理
- **管理器**: `pkg/prompt/` — 自研 Prompt 模板管理系统
- **模板目录**: `prompts/` — YAML 格式，按业务模块组织
  - `prompts/augur/` — 占卜师系统提示词 + 问题提示 + 解读模板
  - `prompts/daily/` — 每日运势模板
  - `prompts/horoscope/` — 星座运势模板
  - `prompts/matching/` — 星座匹配模板
  - `prompts/mirror/` — 魔镜对话提示词
  - `prompts/reflect/` — 反省占卜系统提示词 + 解读模板

---

## 关键目录和文件路径

### 代码入口
| 路径 | 说明 |
|------|------|
| `leo/cmd/server/main.go` | 主服务入口 |
| `leo/cmd/server/wire/wire.go` | Wire 依赖注入配置 |
| `leo/cmd/server/wire/wire_gen.go` | Wire 自动生成代码 |

### 业务代码
| 路径 | 说明 |
|------|------|
| `leo/internal/handler/` | HTTP 处理器（18 个文件） |
| `leo/internal/service/` | 业务逻辑（20 个文件） |
| `leo/internal/repository/` | 数据访问层（20 个文件） |
| `leo/internal/router/` | 路由定义（15 个文件） |
| `leo/internal/middleware/` | 中间件（签名、JWT） |
| `leo/internal/model/` | 数据模型（25 张表） |
| `leo/internal/job/` | 定时任务 |
| `leo/internal/task/` | 异步任务 |

### API 定义
| 路径 | 说明 |
|------|------|
| `leo/api/v1/` | v1 API 请求/响应结构体 |
| `leo/api/v2/` | v2 API 请求/响应结构体 |

### 基础设施
| 路径 | 说明 |
|------|------|
| `leo/pkg/prompt/` | Prompt 模板管理器 |
| `leo/pkg/jwt/` | JWT 认证工具 |
| `leo/pkg/astrology/` | 占星服务客户端 |
| `leo/pkg/config/` | 配置管理 |
| `leo/pkg/log/` | 日志工具 |
| `leo/pkg/sid/` | ID 生成器 |

### 配置和部署
| 路径 | 说明 |
|------|------|
| `leo/config/local.yml` | 本地开发配置 |
| `leo/config/docker.yml` | Docker 环境配置 |
| `leo/config/prod.yml` | 生产环境配置 |
| `leo/deploy/docker-compose/dev.yml` | Docker Compose 开发环境 |
| `leo/deploy/build/Dockerfile` | 多阶段构建 Dockerfile |
| `leo/Makefile` | 构建/部署命令集 |

### 文档和 Swagger
| 路径 | 说明 |
|------|------|
| `leo/docs/swagger.yaml` | Swagger API 文档 |
| `leo/docs/DATABASE_MIGRATION.md` | 数据库迁移文档 |

---

## 开发和部署

### 本地开发
```bash
cd leo
make start          # 本地启动（自动迁移 + 启动服务）
# 服务地址: http://localhost:8000
# Swagger: http://localhost:8000/swagger/index.html
```

### Docker 开发环境
```bash
cd leo
make dev-up         # 启动完整开发环境（PostgreSQL + Redis + 占星服务 + 应用）
make dev-logs       # 查看日志
make dev-down       # 停止环境
make dev-reset      # 重置环境（清除数据卷）
make dev-rebuild    # 重新构建镜像
```

### 生产部署
```bash
cd leo
make prod-up        # 启动生产环境
make prod-logs      # 查看日志
make prod-db-tunnel # SSH 隧道连接生产数据库 (localhost:5433)
```

### 常用命令
```bash
make init           # 安装工具（wire, mockgen, swag）
make deps           # 下载 Go 依赖
make swag           # 生成 Swagger 文档
make migrate        # 本地数据库迁移
make test           # 运行测试
make mock           # 生成 Mock
make build          # 构建二进制文件
make import-quotes  # 导入金句数据
```

### Docker 服务组成
| 服务 | 端口 | 说明 |
|------|------|------|
| db (PostgreSQL 13) | 9920 | 主数据库 |
| redis | 6350 | 缓存 |
| astrology-service | 8001 | Python 占星计算服务 |
| leo-app | 8000, 3001, 3002 | 主应用 (HTTP + MCP) |
| promtail | — | 日志采集 → Loki |

### 数据库
自动迁移 25 张表，使用 GORM `AutoMigrate`。核心表包括：
- `users`, `devices` — 用户和设备
- `tarot_readings`, `daily_readings`, `reflect_readings` — 占卜记录
- `horoscopes`, `matching_partners`, `matching_results` — 星座系统
- `mirror_sessions`, `mirror_messages` — 魔镜对话
- `quotes`, `quote_feedbacks`, `quote_progresses` — 金句系统
- `subscription_records` — IAP 订阅

---

## 测试页面（aihh_test_pages/）

纯前端项目（HTML + JavaScript，无构建工具），用于测试所有后端 API。

### 架构
```
HTML 测试页面 → Components (UI 组件) → Modules (API 调用) → common.js (签名/JWT/服务器切换)
```

### 测试页面清单
| 页面 | 测试模块 |
|------|---------|
| `device.html` | 设备注册和管理 |
| `user.html` | 用户登录和信息 |
| `iap.html` | IAP 内购 |
| `tarot.html` / `tarot-v2.html` | 塔罗占卜 |
| `mirror-chat.html` | 魔镜 AI 对话（SSE 流式） |
| `reflect.html` | 反省占卜 |
| `quote.html` | 金句 |
| `horoscope.html` | 星座运势 |
| `matching.html` | 星座配对 |

### 服务器切换
`common.js` 支持在本地 (`localhost:8000`)、测试服务器和生产服务器之间切换。

---

## API 接口文档（leo_wiki/）

按版本组织的 Markdown 文档，共约 45 个文件：

- **v0.1/**: 基础功能 — 用户、设备、塔罗、每日运势、魔镜、IAP、签名验证
- **v0.2/**: 审核版 — 反省占卜、金句、占卜 v2
- **v0.3/**: 扩展版 — 每日星座运势、星座配对

每个版本目录下有 `api.md` 作为索引文件。
