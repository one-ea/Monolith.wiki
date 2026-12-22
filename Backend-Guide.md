# ⚙️ 后端指南

Monolith 后端基于 **Hono 5 + Cloudflare Workers + Drizzle ORM**，零 Node 原生模块依赖。

---

## 目录结构

```text
server/src/
├── index.ts                  # 主入口、中间件、全部公开/管理 API 与 scheduled Cron
├── analytics/                # AE 采集/查询、insights 与 UA 解析
├── db/
│   ├── schema.ts             # SQLite / D1 / Turso Schema
│   └── schema-pg.ts          # PostgreSQL 镜像 Schema
├── migrations/               # 0001_init.sql ~ 0016_performance_indexes.sql（显式手工 SQL）
├── seeds/                    # 本地测试种子（seed_test_posts.sql）
├── security/
│   ├── admin-auth.ts         # Bearer 鉴权（MCP_API_TOKEN 恒时校验 / HS256 JWT）
│   ├── outbound-url.ts       # 统一 SSRF 守卫（WebDAV / 图片转存 / Webhook）
│   ├── password.ts           # PBKDF2 密码哈希与指纹
│   ├── secret-compare.ts     # secretEquals（SHA-256 + UTF-16 码元恒时比较）
│   └── unlock-token.ts       # 域分离 HMAC 访问锁凭证
├── comment-notifications.ts  # 评论回复邮件模板与通知判断
├── comment-reply-errors.ts   # 评论错误响应映射
├── public-comment-input.ts   # 公开评论参数校验
└── storage/
    ├── interfaces.ts         # IDatabase / IObjectStorage
    ├── factory.ts            # 按环境变量创建适配器（WeakSet 缓存已验证 D1）
    ├── db/{d1,turso,postgres}.ts
    └── object/{r2,s3,imgbed}.ts
```

---

## 开发红线（必须遵守）

### 1. Cloudflare Workers 跨请求隔离
- **严禁在模块级 `Map` / `WeakMap` 中缓存未完成的 `Promise` 跨请求复用**：Workers 运行时会抛出 `handle_cross_request_promise_resolution` 500 故障。
- 正确做法：仅缓存已完成的状态标记（如 `factory.ts` 中的 `WeakSet<D1Database>`）或已解析的值（如 `unlock-token.ts` 中的 `Map<string, CryptoKey>`）。

### 2. 三适配器同步与显式 SQL 迁移
- Cloudflare D1 是一等公民，但涉及 `server/src/db/schema.ts`、`IDatabase` 或 `IObjectStorage` 行为的改动，**必须同步** `schema-pg.ts` 及 D1 / Turso / PostgreSQL、R2 / S3 / imgbed 适配器。
- **仓库无 `db:generate` / `drizzle.config.ts`**：正式迁移在 `server/src/migrations/` 按编号手工编写并人工审核（新增列必须带 `DEFAULT` 值），同步更新 `scripts/reconcile-d1-schema.mjs` 的幂等补齐逻辑，并实测 `npm run db:migrate:local && npm run db:reconcile:local`。
- 全量使用 Drizzle 参数化 API，严禁 `sql.raw()` 或字符串拼接 SQL。

### 3. 统一出站 SSRF 防护（`outbound-url.ts`）
所有服务端出站 `fetch`（WebDAV 备份、外链图片转存、`triggerWebhook`、`/api/admin/test-webhook`）必须经 `server/src/security/outbound-url.ts` 校验：
- 仅允许 `https:` 协议、禁止 URL 内嵌 `username:password`
- 拒绝 `localhost`、`127/8`、RFC1918 私网、CGNAT `100.64/10`、`169.254/16` 元数据、`[::1]`、`fc/fd/fe80/ff` IPv6 私网
- 正确解码 WHATWG `new URL()` 规范化后的 **IPv4-mapped IPv6 十六进制双段形式**（如 `[::ffff:7f00:1]`）
- 强制 `redirect: "manual"`（拒绝重定向或逐跳重校验）并设置超时（`AbortController` 10s）

### 4. 恒时比较与零 Node 原生模块
- 管理员密码、访问锁与 `MCP_API_TOKEN` 统一使用 `secretEquals`（SHA-256 + UTF-16 码元编码），禁止裸 `===`。
- 禁止引入 `fs` / `path` / `node:crypto` 等 Node 原生模块，统一使用 Web Crypto 与 Web Fetch API。
- 独立 I/O 优先并发（`Promise.all`）；异步副作用走 `c.executionCtx.waitUntil(...)`。

---

## 定时任务与通知

- `server/wrangler.toml` 配置每分钟 Cron（`crons = ["* * * * *"]`），由 `scheduled` handler 自动发布到期的定时文章。
- `triggerWebhook` 与 Resend 邮件通知均为异步 `waitUntil` 发送，失败仅记录日志不阻塞主业务响应。
- 公开端点的速率限制规则（登录 5/15m、友链 3/1h、留言 5/1h、评论 3/5m）从 D1 `settings` 读取并做 15 秒短缓存。

---

## 测试约定

- 后端测试位于 `server/src/**/*.test.ts` 与 `server/test/**/*.test.ts`，通过根 `vitest.config.mts` 统一执行（`npm test`）。
- 临时 SQLite/libsql 目录清理统一复用 `server/test/test-utils.ts` 的 `removeTempDir`（兼容 Windows EBUSY 文件句柄释放延迟）。
- Bug 修复、安全修复与核心逻辑改动必须附带回归测试。

---

## 延伸阅读

- [API 参考](API-Reference) · [存储适配器](Storage-Adapters) · [安全设计](Security)
