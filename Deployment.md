# 🚢 部署指南

Monolith 提供两种部署方式：

| 方式 | 适合场景 | 推荐度 |
|------|---------|--------|
| **一键脚本** (`npm run deploy:cloudflare`) | 本地开发者首次部署 | ⭐⭐⭐⭐⭐ |
| **GitHub Actions** | 团队协作 / 持续部署 | ⭐⭐⭐⭐ |

---

## 部署前准备

### 1. Cloudflare 资源

在 Cloudflare Dashboard 准备：

```bash
# D1 数据库
npx wrangler d1 create monolith-db
# 记录 database_id，写入 server/wrangler.toml

# R2 桶
npx wrangler r2 bucket create monolith-uploads

# Pages 项目（首次部署自动创建）
# 项目名建议：monolith-client
```

### 2. 关键密钥（生产）

| Secret | 来源 | 必须 |
|--------|------|------|
| `ADMIN_PASSWORD` | 自定义强密码 | ✅ |
| `JWT_SECRET` | `openssl rand -base64 48` | ✅ |
| `REACTION_SALT` | `openssl rand -base64 32` | ✅ |
| `WEBHOOK_URLS` | 通知接收端，逗号分隔 | 可选 |
| `CORS_ALLOWED_ORIGINS` | 限定 CORS 域名 | 可选 |

注入方式：

```bash
cd server
npx wrangler secret put ADMIN_PASSWORD
npx wrangler secret put JWT_SECRET
npx wrangler secret put REACTION_SALT
```

---

## 推荐方式：一键部署

```bash
# 在仓库根目录
npm run deploy:cloudflare -- \
  --pages-project monolith-client \
  --branch main
```

脚本依次执行：

1. ✅ **远程迁移** — `wrangler d1 migrations apply monolith-db --remote`
2. ✅ **Workers 部署** — `wrangler deploy`，自动识别 workers.dev 域名
3. ✅ **写入 API_BASE** — `wrangler pages secret put MONOLITH_API_BASE` 同步到 Pages
4. ✅ **构建前端** — `cd client && npm run build`
5. ✅ **发布 Pages** — `wrangler pages deploy client/dist --branch main`

### 常用参数

```bash
--skip-migrate     # 跳过数据库迁移（schema 没变时）
--skip-server      # 只发布前端
--skip-client      # 只发布后端
--api-base URL     # 手动指定 Workers URL（自定义域名场景）
--branch preview   # 部署到预览环境
```

> **铁律**: Pages 必须从 `client/` 目录部署 `dist/`，禁止从仓库根部署。

---

## GitHub Actions 持续部署

### 1. 配置 Repository Secrets

在 `Settings → Secrets and variables → Actions` 添加：

- `CLOUDFLARE_API_TOKEN` — Dashboard → My Profile → API Tokens 创建
  - 权限：Account / D1:Edit, Workers Scripts:Edit, Pages:Edit
- `CLOUDFLARE_ACCOUNT_ID` — Dashboard 右侧栏复制
- `ADMIN_PASSWORD`, `JWT_SECRET`, `REACTION_SALT` — 同上

### 2. 启用 workflow

`.github/workflows/deploy-cloudflare.yml` 已配置：

- **手动触发**: Actions → Deploy → Run workflow（可选 branch / skip 选项）
- **自动触发**: push 到 `main` 且修改了 `client/` `server/` `scripts/`

### 3. 首次运行

```bash
# 仓库页面 → Actions → Deploy to Cloudflare → Run workflow
# 或本地用 gh CLI:
gh workflow run deploy-cloudflare.yml
```

---

## 自定义域名

### Workers 后端

```bash
# server/wrangler.toml
[[routes]]
pattern = "api.example.com/*"
zone_name = "example.com"
```

```bash
npx wrangler deploy
```

### Pages 前端

Dashboard → Pages → monolith-client → Custom domains → 添加 `blog.example.com`，自动签发 SSL。

绑定后，前端 Pages Functions 会自动反向代理到 Workers 域，无需改代码。

---

## 切换数据库后端

### 切到 Turso

```bash
cd server
npx wrangler secret put DB_PROVIDER
# 输入: turso
npx wrangler secret put TURSO_DATABASE_URL
npx wrangler secret put TURSO_AUTH_TOKEN

npm run db:push:turso        # 同步 schema
npx wrangler deploy
```

### 切到 PostgreSQL

```bash
npx wrangler secret put DB_PROVIDER  # postgres
npx wrangler secret put POSTGRES_URL # postgres://...

npm run db:push:pg
npx wrangler deploy
```

详细对比见 [存储适配器](Storage-Adapters)。

---

## 部署校验清单

- [ ] `https://your-worker.workers.dev/api/health` 返回 `{"status":"ok"}`
- [ ] 前端首页加载，文章列表正常
- [ ] 后台登录页能进入并成功登录
- [ ] 上传一张图，访问 `/cdn/uploads/<filename>` 能看到
- [ ] 浏览器 DevTools → Network 检查 Cache-Control 头
- [ ] 安全头：`Strict-Transport-Security`, `X-Content-Type-Options`, `Content-Security-Policy`

---

## 常见问题

### Q: Wrangler OAuth 部署 429

Wrangler 短时间内多次部署触发限流，等约 60 秒，或改用 `CLOUDFLARE_API_TOKEN`：

```bash
export CLOUDFLARE_API_TOKEN=...
npx wrangler deploy
```

### Q: Pages Functions 不工作

确认 `client/functions/_routes.json` 存在且未被 build 流程覆盖，包含正确的 `include`/`exclude`。

### Q: 数据库迁移生产失败

```bash
# 单独执行
cd server
npx wrangler d1 migrations apply monolith-db --remote
```

如果报 `Schema mismatch`，说明本地与远程迁移版本不一致，需手动核对 `server/migrations/` 与 D1 内置迁移表 `d1_migrations`。

### Q: 想回滚

```bash
# Workers 回滚
npx wrangler rollback

# Pages 回滚
# Dashboard → Pages → Deployments → Rollback to this deployment
```

---

## 延伸阅读

- [架构概览](Architecture#关键设计决策) — 部署链路设计原理
- [安全设计](Security) — 生产环境强制安全头
- [分支策略](Branch-Strategy) — Git 工作流与版本号管理