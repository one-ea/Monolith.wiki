# 💾 存储适配器

Monolith 通过 `IDatabase` 与 `IObjectStorage` 双适配器抽象，让业务路由层与底层存储解耦。

> **2026-12 定位决议**：**Cloudflare D1** 为唯一一等公民（新功能开发与生产验证主路径）；**Turso** 与 **PostgreSQL** 进入维护态（Schema 与接口同步义务不变）。

---

## 数据库适配器对比

| 维度 | D1（一等公民 / 默认） | Turso (LibSQL) | PostgreSQL |
|------|----------------------|----------------|------------|
| **环境变量** | `DB_PROVIDER=d1`（默认）+ `env.DB` | `DB_PROVIDER=turso` + `TURSO_URL` + `TURSO_AUTH_TOKEN` | `DB_PROVIDER=postgres` + `DATABASE_URL` |
| **驱动** | `drizzle-orm/d1` | `@libsql/client` | `postgres` (v4) |
| **Schema** | `server/src/db/schema.ts` | `server/src/db/schema.ts` | `server/src/db/schema-pg.ts` |
| **适用场景** | Cloudflare 原生零运维 | 多区域边缘库 | 已有自托管 PG / Hyperdrive |

> Turso 与 PostgreSQL 在 `server/src/storage/factory.ts` 中通过动态 `import()` 加载，避免在默认 D1 模式下引入不兼容依赖。

---

## 对象存储适配器对比

| 维度 | R2（默认） | S3 兼容 | imgbed 图床 |
|------|-----------|---------|------------|
| **环境变量** | `STORAGE_PROVIDER=r2` + `env.BUCKET` | `STORAGE_PROVIDER=s3` | `STORAGE_PROVIDER=imgbed` |
| **适用服务** | Cloudflare R2 | AWS S3 / B2 / OSS / COS / MinIO | CloudFlare-ImgBed / Lsky Pro / SM.MS / Chevereto |
| **支持 `uploads/`** | ✅ | ✅ | ✅ |
| **支持 `backups/`** | ✅ | ✅ | ❌（备份仅支持 R2 / S3） |
| **提供 `/cdn/:key`** | ✅ | ✅ | ❌（直出图床外链） |

### S3 兼容环境变量（以 `factory.ts` 源码为准）

```env
STORAGE_PROVIDER=s3
S3_ENDPOINT=https://s3.amazonaws.com
S3_REGION=auto
S3_BUCKET_NAME=monolith-uploads
S3_ACCESS_KEY=...
S3_SECRET_KEY=...
S3_PUBLIC_URL=https://cdn.example.com   # 可选自定义公开域
```

### imgbed 图床边界提醒

切换到 `STORAGE_PROVIDER=imgbed` 前，须先在管理后台「媒体资产」完成存量与外链转存；由于 imgbed 不提供 `/cdn/:key` 读路径，未转存的旧 `/cdn/uploads/…` 引用将返回 404。支持独立配置 `IMGBED_PUBLIC_ORIGIN`（仅限 `https://`，本地回环可用 `http`）。

---

## 推荐组合

- **D1 + R2** ⭐（首选，零冷启动、R2 出流量免费、完整支持备份与预览）
- **D1 + S3 / imgbed**（已有外部对象存储或图床）
- **Turso / PostgreSQL + S3**（非 Cloudflare 数据层维护路径）

---

## 显式迁移与三端同步工作流

1. 修改 `server/src/db/schema.ts`，并镜像同步 `server/src/db/schema-pg.ts`。
2. 在 `server/src/migrations/` **手工新增编号 SQL 迁移**（仓库无 `db:generate` / `drizzle.config.ts`；新增列须带 `DEFAULT` 值）。
3. 同步更新 `scripts/reconcile-d1-schema.mjs` 的幂等兼容定义。
4. 同步三个数据库适配器实现：`d1.ts`、`turso.ts`、`postgres.ts`（以及涉及对象存储时的 `r2.ts`、`s3.ts`、`imgbed.ts`）。
5. 本地执行 `npm run db:migrate:local && npm run db:reconcile:local` 并运行 `npm test` 验证。

---

## 访问控制表（`0015_access_locks.sql`）

访问密码集中存放在两张独立表中，避免修改 `posts` 主表结构：
- `content_locks(kind, name, password_hash, created_at, updated_at)`
- `unlock_attempts(key, window_start, count, updated_at)`

D1 由正式迁移与 `reconcile-d1-schema.mjs` 幂等创建；Turso / PostgreSQL 在 `ensureCoreTables()` 内 `CREATE TABLE IF NOT EXISTS`。

---

## 延伸阅读

- [架构概览](Architecture) · [后端指南](Backend-Guide) · [部署指南](Deployment)
