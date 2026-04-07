# 🗄️ 存储适配器

Monolith 的存储层通过**适配器模式**实现，所有路由代码只与抽象接口交互，底层实现可以通过环境变量无缝切换。

---

## 数据库适配器

### 切换方式

在环境变量中设置 `DB_PROVIDER`：

| 值 | 对应数据库 | 适用场景 |
|----|-----------|---------|
| `d1`（默认） | Cloudflare D1 | **推荐**，零配置，全球边缘 |
| `turso` | Turso (LibSQL) | 需要独立 SQLite 云数据库 |
| `postgres` | PostgreSQL | 传统关系型数据库场景 |

### Cloudflare D1（默认）

```toml
# server/wrangler.toml
[[d1_databases]]
binding = "DB"
database_name = "monolith-db"
database_id = "你的-database-id"
```

**创建 D1 数据库：**
```bash
npx wrangler d1 create monolith-db
# 将输出的 database_id 填入 wrangler.toml
```

**运行迁移：**
```bash
# 本地
npx wrangler d1 migrations apply monolith-db --local

# 生产
npx wrangler d1 migrations apply monolith-db --remote
```

---

### Turso (LibSQL)

```bash
# server/.dev.vars（本地开发）
DB_PROVIDER=turso
TURSO_DATABASE_URL=libsql://your-db.turso.io
TURSO_AUTH_TOKEN=your-turso-token
```

**生产环境通过 Wrangler Secrets 设置：**
```bash
cd server
npx wrangler secret put TURSO_DATABASE_URL
npx wrangler secret put TURSO_AUTH_TOKEN
```

---

### PostgreSQL

```bash
# server/.dev.vars（本地开发）
DB_PROVIDER=postgres
DATABASE_URL=postgresql://user:password@host:5432/dbname
```

**生产环境：**
```bash
cd server
npx wrangler secret put DATABASE_URL
```

> ⚠️ Cloudflare Workers 不支持原生 TCP 连接，PostgreSQL 需通过 Cloudflare Hyperdrive 代理或使用支持 WebSocket 的连接池（如 Neon、Supabase）。

---

## 对象存储适配器

### 切换方式

在环境变量中设置 `STORAGE_PROVIDER`：

| 值 | 对应存储 | 适用场景 |
|----|---------|---------|
| `r2`（默认） | Cloudflare R2 | **推荐**，无出流量费 |
| `s3` | S3 兼容存储 | AWS S3、Backblaze B2、阿里云 OSS 等 |

### Cloudflare R2（默认）

```toml
# server/wrangler.toml
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "monolith-assets"
```

**创建 R2 Bucket：**
```bash
npx wrangler r2 bucket create monolith-assets
```

---

### S3 兼容存储

```bash
# server/.dev.vars
STORAGE_PROVIDER=s3
S3_BUCKET=your-bucket-name
S3_REGION=us-east-1
S3_ACCESS_KEY_ID=your-access-key
S3_SECRET_ACCESS_KEY=your-secret-key
# 可选，自定义 endpoint（用于非 AWS S3）
S3_ENDPOINT=https://s3.us-west-001.backblazeb2.com
```

**支持的 S3 兼容服务：**
- AWS S3
- Backblaze B2
- 阿里云 OSS
- 腾讯云 COS
- MinIO（自建）

---

## 存储工厂实现

`server/src/storage/factory.ts` 根据环境变量自动选择实现：

```typescript
// 数据库工厂
export async function createDatabase(env): Promise<IDatabase> {
  const provider = env.DB_PROVIDER || 'd1';
  switch (provider) {
    case 'turso':   return new TursoDatabase(env);
    case 'postgres': return new PostgresDatabase(env);
    default:        return new D1Database(env.DB);
  }
}

// 对象存储工厂
export function createObjectStorage(env): IObjectStorage {
  const provider = env.STORAGE_PROVIDER || 'r2';
  switch (provider) {
    case 's3':  return new S3Storage(env);
    default:    return new R2Storage(env.BUCKET);
  }
}
```

---

## 自定义适配器

实现 `IDatabase` 接口即可接入任意数据库：

```typescript
import type { IDatabase } from './interfaces';

export class MyDatabase implements IDatabase {
  async getPublishedPosts() { /* 实现 */ }
  async getAllPosts() { /* 实现 */ }
  // ... 实现所有接口方法
}
```

然后在 `factory.ts` 中添加对应的 case 分支即可。
