# 🏗️ 架构概览

Monolith 采用 **边缘原生 + 前后端解耦 + 统一存储适配器** 架构，完整运行在 Cloudflare 全球边缘网络之上。

- **零运维** — 无传统常驻服务器，按需弹性扩缩
- **边缘原生** — Cloudflare 300+ PoPs 全球 Anycast 就近响应
- **存储可迁移** — `IDatabase` / `IObjectStorage` 统一契约（D1 为一等公民）
- **同源反向代理** — Pages Functions 将 `/api/*` 与 `/cdn/*` 代理至 Workers，避免跨域 Cookie 限制

---

## 系统拓扑

```text
          ┌────────────────────────────────────────────┐
          │    Cloudflare Edge Network (300+ PoPs)     │
          └──────────────────────┬─────────────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        ▼                        ▼                        ▼
┌──────────────────┐  /api/*  ┌──────────────────┐  ┌──────────────────┐
│  Pages (SPA)     │ ───────▶ │  Workers (API)   │  │  Object Storage  │
│  React 19+Vite 8 │  /cdn/*  │  Hono 5 Router   │  │  R2 / S3 /       │
│  Wouter + PWA    │          │  ├─ Public       │  │  imgbed          │
│  Pages Functions │  /llms   │  ├─ Admin (JWT / │  │  uploads/*       │
│  爬虫预渲染/安全头│  /rss    │  │  MCP Token)    │  │  backups/*       │
└──────────────────┘          │  ├─ Auth / Lock  │  └──────────────────┘
                              │  ├─ Cron 发布     │           ▲
                              │  └─ StorageFactory│ ─────────┘
                              │     D1/Turso/PG  │
                              └──────────────────┘
```

---

## 仓库目录结构（5 个顶层目录）

```text
Monolith/
├── client/                       # React 19 + Vite 8 前端与 Pages Functions
│   ├── public/                   # Celestial Editorial 三柱石碑 SVG/PNG 图标、_headers、_routes.json、tracker.js
│   ├── src/
│   │   ├── components/           # 导航、评论、搜索、石碑控制、Cookie 同意、ui/ 原语
│   │   ├── hooks/                # 主题、动画等 React Hooks
│   │   ├── lib/                  # API 客户端、主题引擎、注入引擎、导入器、统计
│   │   ├── pages/                # 公开页 + admin/* 控制台页面
│   │   └── globals.css           # Tailwind 4 + OKLCH 双轴主题令牌
│   ├── functions/                # Pages Functions（同源反代、爬虫正文预渲染、RSS/sitemap/llms）
│   └── test/                     # 前端与 Pages Functions Vitest 用例
│
├── server/                       # Hono 5 Workers 后端
│   ├── src/
│   │   ├── index.ts              # 路由总入口、鉴权、限流、Webhook、备份、媒体、定时发布
│   │   ├── analytics/            # Analytics Engine 采集/查询与 UA 解析
│   │   ├── db/
│   │   │   ├── schema.ts         # SQLite / D1 / Turso Schema
│   │   │   └── schema-pg.ts      # PostgreSQL 镜像 Schema
│   │   ├── migrations/           # 0001_init.sql ~ 0016_performance_indexes.sql
│   │   ├── seeds/                # 测试种子 SQL
│   │   ├── security/             # secretEquals、PBKDF2、解锁凭证、admin-auth、outbound-url
│   │   └── storage/
│   │       ├── interfaces.ts     # IDatabase / IObjectStorage 接口契约
│   │       ├── factory.ts        # 按 DB_PROVIDER / STORAGE_PROVIDER 构造适配器
│   │       ├── db/{d1,turso,postgres}.ts
│   │       └── object/{r2,s3,imgbed}.ts
│   ├── test/                     # 后端集成与回归测试
│   └── wrangler.toml             # 顶层生产配置 + [env.dev] 隔离预览配置
│
├── packages/
│   └── seo-core/                 # 零 DOM/Node 共享核心包（SEO/GEO、净化、RSS、修订 Diff；2.7.0）
│
├── scripts/                      # 部署、D1 对齐/修复、推送边界与品牌资源校验脚本
└── .github/                      # 6 个 SHA-pin 工作流、YAML Issue 表单与 PR 模板
```

---

## 技术栈（V3）

| 层级 | 选型 | 说明 |
|------|------|------|
| **前端** | React 19 · Vite 8 · TypeScript · Tailwind CSS 4 · Wouter · Base UI | PWA 离线可用，KaTeX / 后台按需懒加载 |
| **Markdown** | marked 18 · highlight.js · KaTeX · DOMPurify | 业务与爬虫预渲染双路径净化 |
| **后端** | Hono 5 · Cloudflare Workers · Drizzle ORM | 零 Node 原生模块，全量参数化 SQL |
| **数据库** | Cloudflare D1（一等公民）/ Turso / PostgreSQL | Schema 同步维护 |
| **对象存储** | R2（默认）/ S3 兼容 / imgbed 图床 | R2 出流量免费，imgbed 仅承载 `uploads/` |
| **共享核心** | `@monolith/seo-core` | 浏览器与 Workers 通用纯函数库 |
| **测试/质量** | Vitest · ESLint 10 (`eslint-plugin-security`) · CodeQL · Gitleaks | 双分支 9 项必检 |

---

## 核心工程决策

### 1. 存储适配器与 D1 一等公民策略
路由层仅依赖 `IDatabase` 与 `IObjectStorage`。2026-12 起确立 **Cloudflare D1 为唯一一等公民**（新功能主路径开发与验证）；Turso 与 PostgreSQL 保持维护态（Schema 与接口同步义务不变）。

### 2. Workers 跨请求隔离红线
`server/src/storage/factory.ts` 仅使用 `WeakSet<D1Database>` 记录已完成基线校验的 D1 binding，`unlock-token.ts` 仅缓存已解析 `CryptoKey`——**严禁在模块级缓存未决 `Promise` 跨请求复用**，以规避 Cloudflare Workers `handle_cross_request_promise_resolution` 500 故障。

### 3. Pages Functions 同源代理与爬虫预渲染
生产环境支持 Service Binding（`env.API`）与 `API_BASE` 回退两种同源代理方式，既让 `HttpOnly` 解锁 Cookie（`Path=/api`）无缝工作，也为搜索引擎/AI 爬虫返回净化后的正文 HTML（带 `Vary: User-Agent`）。

### 4. 配置分层
所有行为配置（主题、限速、Turnstile 开关、Webhook URL、SEO、注入片段）进 D1 `settings` 键值表（设置读取短缓存 15s；公开 GET API `max-age=15, s-maxage=60, stale-while-revalidate=30`）；Workers Secrets 仅存凭据与基础设施绑定。

### 5. 双环境自动化发布
- `dev` 分支推送 → 自动部署隔离预览站 `monolith-server-dev` / `monolith-db-dev` / `dev.monolith-client.pages.dev`
- `main` 分支推送 → 自动部署生产站（全程不覆盖已配置业务 Secrets），并由 `release-please` 管理语义化版本与 Release。

---

## 延伸阅读

- [存储适配器](Storage-Adapters) — 数据库与对象存储切换明细
- [后端指南](Backend-Guide) — Hono 5、迁移与 SSRF 防护
- [前端指南](Frontend-Guide) — 双轴主题与组件架构
- [安全设计](Security) — 完整安全与隐私边界
