# 🏗️ 架构概览

## 设计理念

Monolith 采用**前后端完全解耦**的架构，运行在 Cloudflare 全球边缘网络上：

- **无服务器**：无需维护服务器，按需计算
- **边缘计算**：请求在离用户最近的节点处理，全球延迟 <50ms
- **存储无关**：通过适配器模式，数据库和对象存储可自由切换
- **SPA + API 解耦**：前端静态托管，后端纯 REST API 独立部署

---

## 系统架构图

```
┌──────────────────┐         ┌─────────────────────┐
│ Cloudflare Pages │         │ Cloudflare Workers  │
│                  │         │                     │
│  Vite + React    │         │  Hono Framework     │
│  SPA 静态资源    │         │  JWT 认证中间件     │
│                  │         │                     │
│  Pages Functions │──API──▶ │  IDatabase          │
│  /api/*          │         │  ├── D1 (默认)      │
│  /cdn/*          │         │  ├── Turso          │
│  /rss.xml        │         │  └── PostgreSQL     │
└──────────────────┘         │                     │
                             │  IObjectStorage     │
                             │  ├── R2             │
                             │  └── S3 兼容        │
                             └─────────────────────┘
```

Pages Functions 将 `/api/*`、`/cdn/*`、`/rss.xml` 反向代理到 Workers 后端，实现同域调用零 CORS。

---

## 目录结构

```
Monolith/
├── client/                # 前端 Vite + React SPA
│   ├── src/
│   │   ├── components/    # 组件（导航 / 搜索 / 主题切换 / SEO ...）
│   │   ├── pages/         # 页面（首页 / 文章 / 归档 / admin/*）
│   │   ├── lib/api.ts     # API 客户端
│   │   └── globals.css    # 全局样式 + 双主题 CSS 变量
│   └── functions/         # Pages Functions（反向代理）
│
├── server/                # 后端 Hono Workers
│   └── src/
│       ├── index.ts       # API 路由总入口
│       └── storage/       # 存储适配器层
│           ├── interfaces.ts   # IDatabase / IObjectStorage 接口
│           ├── factory.ts      # 工厂（按环境变量选择实现）
│           ├── db/             # D1 / Turso / PostgreSQL
│           └── object/         # R2 / S3
│
└── mcp-server/            # 博客管理 MCP 服务器（30 个工具）
```

---

## 技术栈

| 层级 | 技术 |
|------|------|
| **前端** | Vite 6 · React 19 · TypeScript · Wouter · Lucide Icons |
| **后端** | Hono 4 · Cloudflare Workers · Drizzle ORM · JWT |
| **数据库** | D1 (默认) / Turso / PostgreSQL |
| **对象存储** | R2 (默认) / S3 兼容 (AWS/B2/OSS/COS) |
| **部署** | Cloudflare Pages + Workers |

---

## 关键设计决策

**Pages Functions 反向代理**：Vite proxy 仅开发模式生效，生产环境 Pages 与 Workers 是不同域名。Pages Functions 做同域代理彻底避免 CORS。

**适配器模式**：通过 `IDatabase` / `IObjectStorage` 接口抽象，支持 Cloudflare 全家桶（D1+R2）、混合搭配（Turso+S3）、自托管（PostgreSQL+MinIO）等多种部署方案。

**Wouter 替代 React Router**：仅 1.5KB，API 简洁，完全满足博客路由需求。
