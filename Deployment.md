# ☁️ 部署指南

## 架构概览

```
GitHub 仓库
    │ git push
    ▼
本地构建 + wrangler deploy
    │
    ├── 后端 → Cloudflare Workers（monolith-server）
    │         · D1 数据库
    │         · R2 对象存储
    │
    └── 前端 → Cloudflare Pages（monolith-client）
              · 静态资源 (dist/)
              · Pages Functions (反向代理)
```

---

## 前置准备

1. **Cloudflare 账号**，并已安装 Wrangler CLI：
   ```bash
   npm install -g wrangler
   wrangler login
   ```

2. **创建 D1 数据库**：
   ```bash
   npx wrangler d1 create monolith-db
   # 记录输出的 database_id，填入 server/wrangler.toml
   ```

3. **创建 R2 Bucket**：
   ```bash
   npx wrangler r2 bucket create monolith-assets
   ```

4. **配置生产密钥**：
   ```bash
   cd server
   npx wrangler secret put ADMIN_PASSWORD    # 管理员登录密码
   npx wrangler secret put JWT_SECRET        # JWT 签名密钥（随机长字符串）
   ```

---

## 第一步：部署后端（Workers）

```bash
cd server

# 运行远程数据库迁移
npx wrangler d1 migrations apply monolith-db --remote

# 部署 Workers
npx wrangler deploy
```

部署完成后记录 Workers URL，格式如：`https://monolith-server.your-account.workers.dev`

---

## 第二步：部署前端（Pages）

### 构建并部署

```bash
cd client

# 构建
npm run build

# 部署到生产
npx wrangler pages deploy dist --project-name monolith-client --branch=master
```

> ⚠️ **必须指定 `--branch=master`**，否则 Cloudflare 可能将部署视为预览环境而非生产环境。

### 配置 API 代理地址

前端内置了 **Pages Functions** 反向代理，自动将 `/api/*`、`/cdn/*`、`/rss.xml` 请求转发到 Workers 后端。

默认后端地址已硬编码在 `client/functions/api/[[path]].ts` 中。如果你的 Workers URL 与默认不同，有两种方式配置：

**方式 A：Pages 环境变量（推荐）**

在 Cloudflare Dashboard → Pages → monolith-client → Settings → Environment Variables 中添加：

| 变量名 | 值 |
|--------|---|
| `API_BASE` | `https://your-worker.your-account.workers.dev` |

**方式 B：修改源码**

直接修改 `client/functions/api/[[path]].ts` 中的默认 URL。

---

## 环境变量一览

### Cloudflare Workers（后端）

| 变量名 | 类型 | 说明 |
|--------|------|------|
| `ADMIN_PASSWORD` | Secret | 管理员登录密码 |
| `JWT_SECRET` | Secret | JWT 签名密钥（至少 32 字符的随机字符串） |
| `DB_PROVIDER` | Var（可选） | 数据库类型：`d1`（默认）/ `turso` / `postgres` |
| `STORAGE_PROVIDER` | Var（可选） | 存储类型：`r2`（默认）/ `s3` |
| `BLOG_NAME` | Var | 博客名称（在 `wrangler.toml` 中配置） |

<details>
<summary>使用 Turso 时的额外变量</summary>

| 变量名 | 说明 |
|--------|------|
| `TURSO_DATABASE_URL` | Turso 数据库 URL |
| `TURSO_AUTH_TOKEN` | Turso 认证 Token |
</details>

<details>
<summary>使用 PostgreSQL 时的额外变量</summary>

| 变量名 | 说明 |
|--------|------|
| `DATABASE_URL` | PostgreSQL 连接字符串 |
</details>

<details>
<summary>使用 S3 兼容存储时的额外变量</summary>

| 变量名 | 说明 |
|--------|------|
| `S3_ENDPOINT` | S3 端点 URL |
| `S3_REGION` | 区域 |
| `S3_ACCESS_KEY_ID` | Access Key |
| `S3_SECRET_ACCESS_KEY` | Secret Key |
| `S3_BUCKET` | Bucket 名称 |
</details>

### Cloudflare Pages（前端）

| 变量名 | 说明 |
|--------|------|
| `API_BASE` | Workers 后端地址（Pages Functions 代理使用） |

---

## 分支与环境对应关系

| Cloudflare Pages 分支 | 访问地址 | 说明 |
|----------------------|---------|------|
| `master` | `monolith-client.pages.dev`（生产域名） | **生产环境** |
| `dev` | `dev.monolith-client.pages.dev` | 开发预览线 |

---

## 自定义域名

在 Cloudflare Pages 控制台 → 你的项目 → **自定义域** 中添加域名，并在 DNS 设置中添加 CNAME 记录。

---

## 回滚操作

在 Cloudflare Pages/Workers 控制台的部署列表中，找到之前的稳定版本，点击 **Rollback to this deployment** 即可一键回滚。

---

## 常见问题

### Q: 备份和下载功能为什么失败？

A: 前端通过 Pages Functions 反向代理调用后端 API。如果 `API_BASE` 环境变量未配置，或者 Pages Functions 未部署成功，API 请求会 404。检查部署日志中是否出现 `✨ Uploading Functions bundle`。

### Q: 部署后首页文章列表为空？

A: 确认 `wrangler.toml` 中的 D1 `database_id` 与你实际使用的数据库一致。迁移也需要在远程数据库上执行过。

### Q: 如何切换存储后端？

A: 在 `wrangler.toml` 的 `[vars]` 中设置 `DB_PROVIDER` 和 `STORAGE_PROVIDER`，然后重新部署 Worker。详见 [存储适配器](Storage-Adapters)。
