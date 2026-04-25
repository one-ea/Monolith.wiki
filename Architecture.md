# 🏗️ 架构概览

## 设计理念

Monolith 采用**前后端完全解耦 + 双适配器**的架构，整套系统跑在 Cloudflare 全球边缘网络上。

- **零运维** — 没有传统服务器，按请求计费
- **边缘原生** — 离用户最近的 PoP 处理请求，全球 P50 < 50ms
- **存储无关** — 数据库与对象存储均通过适配器抽象，可整套迁移
- **SPA + REST 解耦** — 前端纯静态托管，后端纯 JSON API

---

## 系统拓扑

```
                    ┌────────────────────────────────────────────┐
                    │       Cloudflare Edge Network (200+ PoPs)  │
                    └────────────────────────────────────────────┘
                                          │
              ┌───────────────────────────┼───────────────────────────┐
              ▼                           ▼                           ▼
     ┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
     │  Pages (SPA)    │         │  Workers (API)  │         │   R2 Bucket     │
     │  Vite + React   │  /api/* │  Hono Router    │         │  uploads/*      │
     │  Wouter Routing │ ───────▶│  ├─ Public       │  ◀────▶│  backups/*      │
     │                 │  /cdn/* │  ├─ Admin (JWT)  │         │                 │
     │  Pages Functions│         │  ├─ Auth         │         └─────────────────┘
     │  反向代理        │  /rss   │  └─ Importers    │                  ▲
     └─────────────────┘         │                  │                  │
              │                  │  Storage Factory │  ────────────────┘
              │                  │  ├─ IDatabase    │
              │                  │  │   D1/Turso/PG │
              │                  │  └─ IObjStorage  │
              │                  │      R2/S3       │
              │                  └─────────────────┘
              │                           ▲
              │                           │ MCP Protocol
              │                  ┌─────────────────┐
              └──────────────────│   AI Helper     │
                                 │  (Cursor/Claude)│
                                 │   Monolith-MCP  │
                                 └─────────────────┘
```

Pages Functions 把 `/api/*` `/cdn/*` `/rss.xml` 反向代理到 Workers，前后端同源消除 CORS。

---

## 分层职责

| 层级 | 模块 | 关键路径 |
|------|------|---------|
| **边缘网络** | Cloudflare Edge | 200+ PoP，缓存 `Cache-Control: public, s-maxage=60` |
| **前端** | Pages SPA + Functions | `client/src` · `client/functions/api/[[path]].ts` |
| **后端** | Hono Workers | `server/src/index.ts` · `server/src/storage/` |
| **持久层** | Drizzle ORM + 适配器 | `server/src/db/schema.ts` · `server/src/migrations/` |
| **智能层** | Monolith-MCP | [`one-ea/Monolith-MCP`](https://github.com/one-ea/Monolith-MCP) |

---

## 目录结构

```
Monolith/
├── client/                       # Vite + React SPA
│   ├── src/
│   │   ├── components/           # 导航 / 评论 / Reaction / TOC / 主题切换
│   │   ├── pages/                # 公开页 + admin/* 后台 9 个子页
│   │   ├── lib/
│   │   │   ├── api.ts            # REST 客户端
│   │   │   └── importers/        # WP/Ghost/Hexo/Hugo/Jekyll/Halo
│   │   └── globals.css           # OKLCH 双主题 CSS 变量
│   └── functions/
│       ├── api/[[path]].ts       # 反向代理到 Workers
│       ├── cdn/[[path]].ts       # R2 静态资源代理
│       ├── rss.xml.ts            # RSS 透传
│       └── _middleware.ts        # 安全头注入
│
├── server/                       # Hono Workers
│   └── src/
│       ├── index.ts              # 60+ 路由 + JWT 中间件 + 安全头
│       ├── db/
│       │   ├── schema.ts         # SQLite/D1/Turso schema
│       │   └── schema-pg.ts      # PostgreSQL schema
│       ├── migrations/           # 0001 ~ 0006 SQL 迁移
│       ├── seeds/                # 测试种子
│       └── storage/
│           ├── interfaces.ts     # IDatabase / IObjectStorage
│           ├── factory.ts        # 按 env 选实现
│           ├── db/{d1,turso,postgres}.ts
│           └── object/{r2,s3}.ts
│
├── scripts/
│   └── deploy-cloudflare.mjs     # 一键部署：迁移 → Workers → API_BASE → Pages
│
└── .github/workflows/            # GitHub Actions CI/CD
    ├── deploy-cloudflare.yml
    └── eslint.yml
```

---

## 技术栈

| 层级 | 选型 | 说明 |
|------|------|------|
| **前端** | Vite 6 · React 19 · TypeScript · Wouter · Lucide | Wouter 仅 1.5KB，路由够用 |
| **后端** | Hono 4 · Cloudflare Workers · Drizzle ORM · JWT | 边缘原生，无 Node 依赖 |
| **数据库** | D1 (默认) / Turso (LibSQL) / PostgreSQL | 三套 schema 同步 |
| **对象存储** | R2 (默认) / S3 兼容 (AWS/B2/OSS/COS/MinIO) | 出流量 0 元 (R2) |
| **构建/部署** | Wrangler 4.x · Cloudflare Pages + Workers · GitHub Actions | 一键脚本 + CI 双通道 |
| **AI 集成** | Monolith-MCP | 30+ 工具，自然语言驱动 |

---

## 关键设计决策

### 1. 适配器模式（Storage Factory）

通过 `IDatabase` / `IObjectStorage` 接口抽象，路由代码零侵入；新增实现只需在 `factory.ts` 增加一个 case 分支：

```typescript
// server/src/storage/factory.ts
export async function createDatabase(env): Promise<IDatabase> {
  switch (env.DB_PROVIDER || 'd1') {
    case 'turso':    return new TursoDatabase(env);
    case 'postgres': return new PostgresDatabase(env);
    default:         return new D1Database(env.DB);
  }
}
```

支持组合：Cloudflare 全家桶 (D1+R2)、混合 (Turso+S3)、自托管 (PostgreSQL+MinIO)。

### 2. Pages Functions 反向代理

Vite proxy 仅在开发模式生效，生产环境 Pages 与 Workers 是不同域名。Pages Functions 在前端域同源代理 `/api/*`、`/cdn/*`、`/rss.xml`，彻底绕开 CORS 并统一注入安全头。

### 3. Drizzle ORM 三端同步

每次 schema 变更必须同步到 `schema.ts` (D1/Turso) 与 `schema-pg.ts` (PostgreSQL)，并在三个适配器实现中补齐方法。详见 [drizzle-sync-check 守则](Backend-Guide#drizzle-orm-三端同步)。

### 4. Cron 触发器（每分钟）

`wrangler.toml` 配置 `crons = ["* * * * *"]`，用于：
- 检查计划发布文章 (`publishAt <= now`)
- 自动晋升草稿到已发布状态

### 5. 边缘缓存策略

公开 GET API 自动注入 `Cache-Control: public, max-age=15, s-maxage=60, stale-while-revalidate=30`，后台 `/api/admin/*` 跳过缓存，保证管理操作实时。

### 6. Webhook 通知

`WEBHOOK_URLS` 环境变量配置后，文章创建/更新/删除会异步触发 POST 通知，使用 `executionCtx.waitUntil` 不阻塞主响应。

### 7. Monorepo 单脚本部署

`npm run deploy:cloudflare` 串联：远程迁移 → Workers 部署 → 自动识别 workers.dev 域名 → 写入 Pages `API_BASE` → 构建并发布前端。详见 [部署指南](Deployment#推荐方式一键部署最省心)。

---

## 数据流示例

### 公开文章访问

```
浏览器 GET /posts/hello-world
  → Pages SPA 路由命中 PostPage
  → fetch('/api/posts/hello-world')
  → Pages Functions 转发到 Workers
  → Hono Router → IDatabase.getPostBySlug()
  → D1 查询 + waitUntil 异步递增 viewCount
  → JSON 返回（带 Cache-Control 边缘缓存）
```

### 后台保存文章

```
浏览器 PUT /api/admin/posts/hello-world (Bearer Token)
  → Pages Functions 转发
  → Workers JWT 中间件验证
  → IDatabase.updatePost() + 可选 createPostVersion()
  → triggerWebhook('post_updated', payload)  // 异步
  → 返回 200
```

---

## 延伸阅读

- [存储适配器](Storage-Adapters) — 三种数据库与两种对象存储切换详解
- [后端指南](Backend-Guide) — Hono 路由扩展模式
- [前端指南](Frontend-Guide) — SPA 结构与组件复用
- [安全设计](Security) — 14 项安全加固清单
