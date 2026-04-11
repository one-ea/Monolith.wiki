# 🏗️ 架构概览

## 设计理念

Monolith 采用**前后端完全解耦**的架构，运行在 Cloudflare 全球边缘网络上，具备以下核心特性：

- **无服务器（Serverless）**：无需维护服务器，按需计算，冷启动极短
- **边缘计算（Edge Native）**：请求在离用户最近的节点处理，全球延迟 <50ms
- **存储提供商无关**：通过适配器模式，数据库和对象存储可自由切换
- **SPA + API 解耦**：前端静态托管，后端作为纯 REST API 独立部署

---

## 系统架构图

```
┌─────────────────────────────────────────────────────────┐
│                    用户浏览器                            │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS
        ┌──────────────┴──────────────┐
        │                             │
        ▼                             │
┌──────────────────┐                  │
│ Cloudflare Pages │                  │
│                  │                  │
│  Vite + React    │                  │
│  SPA 静态资源    │                  │
│                  │                  │
│  Pages Functions │                  │
│  /api/* ─────────│──────────────┐   │
│  /cdn/* ─────────│──────────┐   │   │
│  /rss.xml ───────│───────┐  │   │   │
└──────────────────┘       │  │   │   │
                           ▼  ▼   ▼   │
                  ┌─────────────────────┐
                  │ Cloudflare Workers  │
                  │                     │
                  │  Hono Framework     │
                  │  REST API 路由      │
                  │  JWT 认证中间件     │
                  └──────────┬──────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
       ┌──────────┐  ┌──────────┐   ┌─────────────┐
       │    D1    │  │  Turso   │   │ PostgreSQL  │
       │ (默认)   │  │ (LibSQL) │   │  (PG)       │
       └──────────┘  └──────────┘   └─────────────┘
              │
              ▼
       ┌──────────┐  ┌──────────────┐
       │    R2    │  │  S3 兼容     │
       │ 对象存储 │  │ (AWS/B2/OSS) │
       └──────────┘  └──────────────┘
```

### 请求流程

1. 用户访问 `monolith-client.pages.dev`
2. Pages 返回 SPA 静态资源（HTML/JS/CSS）
3. 前端 JS 发起 `/api/*` 请求
4. **Pages Functions** 拦截请求，反向代理到 Workers 后端
5. Workers 处理业务逻辑，读写数据库和存储
6. 响应原路返回给浏览器

> 💡 这种架构确保了前后端同域通信，避免了 CORS 跨域问题。

---

## 目录结构

```
Monolith/
├── client/                    # 前端 React SPA
│   ├── src/
│   │   ├── app.tsx            # 路由配置（含 ProtectedRoute 守卫）
│   │   ├── main.tsx           # 应用入口
│   │   ├── globals.css        # 全局样式 / CSS 变量
│   │   ├── components/        # 可复用组件
│   │   │   ├── admin-gate.tsx     # 管理员入口暗门
│   │   │   ├── protected-route.tsx # 路由认证守卫
│   │   │   ├── navbar.tsx         # 顶部导航栏
│   │   │   ├── footer.tsx         # 页脚
│   │   │   ├── hero.tsx           # 首页 Hero 横幅
│   │   │   ├── search.tsx         # 全站搜索弹窗（⌘K）
│   │   │   ├── article-card.tsx   # 文章卡片
│   │   │   ├── seo-head.tsx       # SEO 元信息
│   │   │   └── ui/                # 基础 UI 组件库
│   │   ├── pages/             # 页面组件
│   │   │   ├── home.tsx           # 首页（含 SparkLine 折线图）
│   │   │   ├── post.tsx           # 文章详情页（TOC / 进度条 / 评论）
│   │   │   ├── archive.tsx        # 归档页
│   │   │   ├── dynamic-page.tsx   # 独立页（动态）
│   │   │   └── admin/             # 管理后台页面
│   │   │       ├── login.tsx      # 登录页
│   │   │       ├── dashboard.tsx  # 仪表盘
│   │   │       ├── editor.tsx     # 文章编辑器
│   │   │       ├── settings.tsx   # 站点设置
│   │   │       ├── backup.tsx     # 备份管理
│   │   │       ├── pages.tsx      # 独立页管理
│   │   │       ├── comments.tsx   # 评论管理
│   │   │       └── media.tsx      # 媒体库
│   │   ├── hooks/             # 自定义 React Hooks
│   │   │   └── use-animate.tsx    # 滚动动画 Hook
│   │   └── lib/
│   │       └── api.ts         # API 客户端（所有后端请求）
│   │
│   ├── functions/             # Cloudflare Pages Functions（反向代理）
│   │   ├── api/[[path]].ts    # 代理 /api/* → Workers
│   │   ├── cdn/[[path]].ts    # 代理 /cdn/* → Workers
│   │   ├── rss.xml.ts         # 代理 /rss.xml → Workers
│   │   └── tsconfig.json      # Functions 独立 TS 配置
│   │
│   ├── vite.config.ts
│   └── package.json
│
├── server/                    # 后端 Hono Workers
│   ├── src/
│   │   ├── index.ts           # 主路由文件（所有 API 定义）
│   │   ├── migrations/        # 数据库迁移文件
│   │   │   ├── 0001_init.sql
│   │   │   ├── 0002_seed.sql
│   │   │   ├── 0003_add_view_count.sql
│   │   │   ├── 0004_add_pinned_publish_at.sql
│   │   │   └── 0005_daily_views.sql
│   │   ├── storage/
│   │   │   ├── interfaces.ts  # IDatabase / IObjectStorage 抽象接口
│   │   │   ├── factory.ts     # 存储实例工厂（根据环境变量选择实现）
│   │   │   ├── db/
│   │   │   │   ├── d1.ts      # Cloudflare D1 适配器
│   │   │   │   ├── turso.ts   # Turso (LibSQL) 适配器
│   │   │   │   └── postgres.ts # PostgreSQL 适配器
│   │   │   └── object/
│   │   │       ├── r2.ts      # Cloudflare R2 适配器
│   │   │       └── s3.ts      # S3 兼容适配器
│   │   └── db/
│   │       ├── schema.ts      # D1/Turso 数据库 Schema（Drizzle ORM）
│   │       └── schema-pg.ts   # PostgreSQL Schema
│   │
│   └── wrangler.toml          # Cloudflare Workers 配置
│
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
├── .gitignore
├── README.md
└── package.json               # 工作区根配置
```

---

## 技术栈详情

### 前端
| 技术 | 版本 | 用途 |
|------|------|------|
| Vite | 6.x | 构建工具 |
| React | 19.x | UI 框架 |
| TypeScript | 5.x | 类型安全 |
| Wouter | 3.x | 轻量路由（替代 React Router） |
| Tailwind CSS | 4.x | 实用类样式框架 |
| Lucide React | 最新 | 图标库 |
| @cloudflare/workers-types | 最新 | Pages Functions 类型定义 |

### 后端
| 技术 | 版本 | 用途 |
|------|------|------|
| Hono | 4.x | Web 框架（专为边缘计算优化） |
| Cloudflare Workers | — | 运行时环境 |
| Drizzle ORM | 最新 | 数据库 ORM |
| hono/jwt | 内置 | JWT 认证 |
| marked | 最新 | Markdown 转 HTML（RSS 用） |

### 基础设施
| 服务 | 用途 |
|------|------|
| Cloudflare Pages | 前端静态资源托管 + Pages Functions 反向代理 |
| Cloudflare Workers | 后端 API 边缘运行 |
| Cloudflare D1 | 边缘 SQLite 数据库（默认） |
| Cloudflare R2 | 对象存储（图片/备份） |

---

## 关键设计决策

### 为什么用 Pages Functions 做反向代理？

Vite 的 `proxy` 配置仅在开发模式生效。生产环境中 Pages 和 Workers 是不同域名，直接调用会遇到 CORS 问题。通过 Pages Functions 做同域代理，彻底避免了跨域问题，也让部署配置更简洁。

### 为什么用适配器模式？

博客系统的存储需求不复杂，但部署环境差异极大。通过 `IDatabase` 和 `IObjectStorage` 接口抽象，用户可以：
- **Cloudflare 全家桶**：D1 + R2（零成本，默认）
- **混合搭配**：Turso + S3（跨云部署）
- **自托管**：PostgreSQL + MinIO（完全自控）

### 为什么选 Wouter 而非 React Router？

Wouter 仅 1.5KB，API 简洁，完全满足博客的路由需求。React Router 对于纯 SPA 博客来说过于重量级。
