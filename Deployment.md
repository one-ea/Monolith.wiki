# ☁️ 部署指南

## 架构概览

```
GitHub dev 分支
    │ 开发完成
    ▼
本地构建 + wrangler deploy
    │
    ├── 前端 → Cloudflare Pages（monolith-client）
    └── 后端 → Cloudflare Workers（monolith-server）
```

---

## 前置准备

1. **Cloudflare 账号**，并已安装 Wrangler CLI：
   ```bash
   npm install -g wrangler
   wrangler login
   ```

2. **已创建 D1 数据库**（参见[快速开始](Quick-Start)）

3. **已创建 R2 Bucket**：
   ```bash
   npx wrangler r2 bucket create monolith-assets
   ```

4. **已配置生产密钥**：
   ```bash
   cd server
   npx wrangler secret put ADMIN_PASSWORD
   npx wrangler secret put JWT_SECRET
   ```

---

## 后端部署（Workers）

```bash
cd server

# 运行远程数据库迁移
npx wrangler d1 migrations apply monolith-db --remote

# 部署 Workers
npx wrangler deploy
```

部署完成后记录 Workers URL（格式：`https://monolith-server.your-account.workers.dev`）

---

## 前端部署（Pages）

### 配置 API 地址

将 Workers URL 写入前端环境变量：

```bash
# client/.env.production（或直接在 Cloudflare Pages 控制台设置）
VITE_API_URL=https://monolith-server.your-account.workers.dev
```

### 构建并部署

```bash
cd client

# 构建
npm run build

# 部署到生产（生产分支为 master）
npx wrangler pages deploy dist --project-name monolith-client --branch=master

# 部署到预览（dev 环境）
npx wrangler pages deploy dist --project-name monolith-client --branch=dev
```

---

## 分支与环境对应关系

| Cloudflare Pages 分支 | 访问地址 | 说明 |
|----------------------|---------|------|
| `master` | `monolith-client.pages.dev`（生产域名） | **生产环境** |
| `main` | `main.monolith-client.pages.dev` | 预览线 |
| `dev` | `dev.monolith-client.pages.dev` | 开发预览线 |

> ⚠️ **重要**：生产线对应的是 `master` 分支，部署时务必指定 `--branch=master`。

---

## 自定义域名

在 Cloudflare Pages 控制台 → 你的项目 → **自定义域** 中添加域名，并在 DNS 设置中添加 CNAME 记录。

---

## 环境变量一览

### Cloudflare Workers（通过 wrangler.toml + secrets）

| 变量名 | 类型 | 说明 |
|--------|------|------|
| `ADMIN_PASSWORD` | Secret | 管理员登录密码 |
| `JWT_SECRET` | Secret | JWT 签名密钥（随机长字符串） |
| `DB_PROVIDER` | Var（可选） | 数据库类型，默认 `d1` |
| `STORAGE_PROVIDER` | Var（可选） | 存储类型，默认 `r2` |
| `BLOG_NAME` | Var | 博客名称（`wrangler.toml` 中配置） |

### Cloudflare Pages（前端构建变量）

| 变量名 | 说明 |
|--------|------|
| `VITE_API_URL` | 后端 Workers URL（生产构建时必须） |

---

## 回滚操作

在 Cloudflare Pages/Workers 控制台的部署列表中，找到之前的稳定版本，点击 **Rollback to this deployment** 即可一键回滚。
