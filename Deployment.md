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

## 推荐方式：一键部署（最省心）

如果你不想手动来回切 Dashboard、填 `API_BASE`、再重发前端，直接使用仓库内置脚本：

```bash
npm install
npm run deploy:cloudflare
```

脚本会自动完成：

1. 远程执行 D1 全量迁移
2. 部署 Workers 后端
3. 自动识别新的 `workers.dev` 地址
4. 将该地址写入 Cloudflare Pages 项目的 `API_BASE`
5. 构建并部署前端到 Cloudflare Pages

### 常用参数

```bash
# 指定 Pages 项目名与生产分支
npm run deploy:cloudflare -- --pages-project monolith-client --branch main

# 自动识别失败时手动指定后端地址
npm run deploy:cloudflare -- --api-base https://your-worker.your-account.workers.dev

# 仅重发前端，不重复跑迁移/后端部署
npm run deploy:cloudflare -- --skip-migrate --skip-server --api-base https://your-worker.your-account.workers.dev
```

> 这个脚本专门用于解决最常见的部署事故：Pages Functions 还在指向旧后端或默认后端，导致“发文章保存失败 / 无法创建页面 / 媒体上传失败”。

---

## 手动部署（适合需要逐步确认时）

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

## 第二步：配置 Pages 的 API_BASE（关键步骤）

前端并不是直接把请求写死到浏览器里，而是通过 **Cloudflare Pages Functions** 代理 `/api/*`、`/cdn/*`、`/rss.xml` 到 Workers 后端。

因此，**部署完后端后，必须把 Pages 项目的 `API_BASE` 设置成你的 Workers 地址**，否则后台新建页面、保存文章、上传媒体都可能失败。

在 Cloudflare Dashboard → Pages → `monolith-client` → Settings → Environment Variables / Secrets 中添加：

| 变量名 | 值 |
|--------|---|
| `API_BASE` | `https://your-worker.your-account.workers.dev` |

也可以用命令行设置：

```bash
printf '%s' 'https://your-worker.your-account.workers.dev' | npx wrangler pages secret put API_BASE --project-name monolith-client
```

> 修改 `API_BASE` 后，**必须重新部署前端**，否则当前生产分支上的 Functions 仍可能使用旧值。

## 第三步：部署前端（Pages）

### 构建并部署

```bash
cd client

# 构建
npm run build

# 部署到生产
npx wrangler pages deploy dist --project-name monolith-client --branch=main --commit-dirty=true
```

> ⚠️ **必须指定 `--branch=main`**，否则 Cloudflare 可能把部署视为预览环境，而不是生产环境。

### 关于 API 代理地址

前端内置了 **Pages Functions** 反向代理，自动将 `/api/*`、`/cdn/*`、`/rss.xml` 请求转发到 Workers 后端；这些代理现在只认 `API_BASE`，不再建议依赖源码里的默认后端兜底。

也就是说：

- 正确做法：设置 `API_BASE`，然后重新部署前端
- 不推荐做法：去改 `client/functions/*` 里的默认后端地址

如果你之前发现“重部署后端后还是跳去默认后端，只能手改前端源码才行”，根因通常就是：

1. `API_BASE` 没有配置成功，或者配在了错误环境
2. 改完 `API_BASE` 后没有重新部署当前 Pages 分支
3. Pages Functions 仍在跑上一版部署的配置

这不是必须改源码，而是部署链路里少了一步“把新的 Workers 地址写入 Pages，并重新部署前端”。

### 旧文档兼容说明

历史版本文档里曾提到可改源码中的默认 URL，这只能作为应急手段；当前推荐始终使用 `API_BASE`。

---

## 第四步：验证部署是否真的成功

请按下面顺序检查，不要只看首页能打开：

### 1. 检查后端健康状态

访问：

```text
https://你的前端域名/api/health
```

如果这里不通，后台的新建页面、发文章、上传图片都会失败。

### 2. 登录后台进行真实写操作

至少做 3 个动作：

1. 新建测试文章并保存
2. 新建测试页面并保存
3. 上传一张测试图片

只要这三步里有任何一步失败，优先检查：

- `API_BASE` 是否指向新部署的 Workers 地址
- Pages 是否重新部署到了目标分支
- 部署日志里是否出现 `Uploading Functions bundle`
- D1 迁移是否已经跑完

### 3. 如果改完环境变量后仍旧异常

这时很可能是旧部署仍在服务，或者 CDN 有短暂缓存。建议：

1. 重新执行一次前端部署
2. 使用最新部署生成的唯一 URL 验证
3. 再回到正式域名确认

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
| `API_BASE` | Workers 后端地址（Pages Functions 代理使用，必配） |

---

## 分支与环境对应关系

| Cloudflare Pages 分支 | 访问地址 | 说明 |
|----------------------|---------|------|
| `main` | `monolith-client.pages.dev`（生产域名） | **生产环境** |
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

A: 前端通过 Pages Functions 反向代理调用后端 API。如果 `API_BASE` 未配置、配置后没重新部署前端、或者 Functions bundle 没有成功上传，写操作都会失败。检查部署日志中是否出现 `✨ Uploading Functions bundle`，并确认 `/api/health` 可访问。

### Q: 为什么首页能开，但创建页面和发文章保存失败？

A: 这是最典型的“静态页面正常，但 API 代理没接通”的症状。首页资源来自 Pages 静态文件，即使后端没接好也能打开；但后台保存文章、新建页面、上传媒体都依赖 `/api/*`，因此会立即失败。优先检查 `API_BASE`、Pages Functions 是否生效，以及 D1 迁移是否完成。

### Q: 我改了 API_BASE，为什么还是请求到默认后端？

A: 通常不是代码必须手改，而是 **改完 `API_BASE` 后没有重新部署当前分支**，导致线上仍在跑旧版 Functions。重新部署前端即可；若仍异常，再用最新部署唯一 URL 验证，排除 CDN 短缓存影响。

### Q: 部署后首页文章列表为空？

A: 确认 `wrangler.toml` 中的 D1 `database_id` 与你实际使用的数据库一致。迁移也需要在远程数据库上执行过。

### Q: 如何切换存储后端？

A: 在 `wrangler.toml` 的 `[vars]` 中设置 `DB_PROVIDER` 和 `STORAGE_PROVIDER`，然后重新部署 Worker。详见 [存储适配器](Storage-Adapters)。
