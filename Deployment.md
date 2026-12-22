# Monolith 部署指南

> 本文聚焦 **Cloudflare 双环境部署**。Turso / PostgreSQL / S3 / imgbed 切换见 [存储适配器](Storage-Adapters)。

## 发布线总览

| 方案 | 状态 | 说明 |
|------|------|------|
| **GitHub Actions `Cloudflare Deploy`（推荐）** | ✅ 生产验证 | `dev` 推送 → 隔离预览站（`monolith-server-dev` + `monolith-db-dev` + `monolith-assets-dev` → `dev.monolith-client.pages.dev`）；`main` 推送 → 生产站（`monolith-server` + `monolith-db` + `monolith-assets` → `monolith-client.pages.dev`）。全程**不覆盖业务 Secrets**，附严格发布后健康探测 |
| **本机 CLI `npm run deploy:cloudflare`** | ✅ 生产验证 | 首次初始化或本机应急发布；传 `--branch dev` 自动隔离到 `dev`，传 `--branch main --keep-secrets` 不覆盖生产 Secret |
| **手动分步 Wrangler 链路** | ✅ 生产验证 | 高级排错或单步重发 |

---

## 一、GitHub Actions 双环境自动发布

`.github/workflows/deploy-cloudflare.yml` 按目标分支自动映射资源并串联 `Resolve Release Line → Pre-deploy Gate → Deploy`：

1. **必备 Actions Secrets**（Settings → Secrets and variables → Actions）：
   - `CLOUDFLARE_API_TOKEN`（最小权限：Pages Edit、Workers Scripts Edit、D1 Edit、R2 Edit）
   - `CLOUDFLARE_ACCOUNT_ID`（32 位十六进制账户 ID，也可放 Repository Variables）
2. **安全边界**：`ADMIN_PASSWORD`、`JWT_SECRET`、`REACTION_SALT` 等业务 Secret **不在 workflow 中写入或覆盖**，仅通过 `wrangler secret put` 在 Cloudflare 侧维护。
3. **发布后自动探测**：连续探测 Workers `/api/health`、`/api/friends`、`/api/admin/analytics/ae`（期望 401）、5 次 `/api/posts`，以及 Pages 首页、`robots.txt`、`sitemap.xml`、`rss.xml` 并校验 `sitemap.xml` 不含 `workers.dev` 源站域名。
4. **手动触发**：Actions → `Cloudflare Deploy` → Run workflow，可按需选择 `target_env`（`auto` / `dev` / `production`）、`skip_migrate`、`skip_reconcile`、`skip_server`、`skip_client` 或覆盖 `api_base`。

---

## 二、首次初始化资源（Cloudflare Dashboard）

| 资源 | 生产名称 | `dev` 预览名称（可选） |
|------|---------|----------------------|
| **D1 数据库** | `monolith-db` | `monolith-db-dev` |
| **R2 存储桶** | `monolith-assets` | `monolith-assets-dev` |
| **Pages 项目** | `monolith-client`（`main`） | 同项目 `dev` 分支预览 |
| **Analytics Engine**（可选） | `monolith_analytics` | `monolith_analytics_dev`（按需） |

将创建的 D1 `database_id` 填入 `server/wrangler.toml` 对应顶层或 `[env.dev]` 区块；`CLOUDFLARE_ACCOUNT_ID` 无需硬编码在仓库中。

### 首次写入 Workers Secrets

```bash
# 生成随机值（切勿提交进仓库）
openssl rand -base64 24   # ADMIN_PASSWORD
openssl rand -base64 48   # JWT_SECRET
openssl rand -hex 16      # REACTION_SALT

# 写入生产 Worker
npx wrangler secret put ADMIN_PASSWORD --name monolith-server
npx wrangler secret put JWT_SECRET --name monolith-server
npx wrangler secret put REACTION_SALT --name monolith-server
```

可选 Secrets / Variables：

| 名称 | 类型 | 用途 |
|------|------|------|
| `TURNSTILE_SECRET` | Secret | 登录页 Turnstile 人机验证服务端校验 |
| `RESEND_API_KEY` | Secret | 新评论 / 友链审核邮件通知 |
| `MCP_API_TOKEN` | Secret | 服务间访问 `/api/admin/*` 与 `/api/auth/me`（恒时比较） |
| `UNLOCK_SECRET` | Secret | 访问锁 token 独立签名密钥（未设时从 `JWT_SECRET` 域分离派生） |
| `CLOUDFLARE_API_TOKEN` | Secret | AE 增强分析 GraphQL 查询 / 可选区域缓存清理 |
| `UNLOCK_PBKDF2_ITERATIONS` | Var | 默认 `120000`；Free 计划建议设为 `10000` |
| `UNLOCK_TTL_HOURS` | Var | 解锁 Cookie 有效期，默认 `12`（范围 `1–168`） |

---

## 三、本机 CLI 部署

```bash
npx wrangler login

# 部署生产站（不覆盖远端业务 Secret）
npm run deploy:cloudflare -- --branch main --keep-secrets

# 部署隔离预览站（自动使用 [env.dev] 与 monolith-db-dev）
npm run deploy:cloudflare -- --branch dev --keep-secrets
```

常用参数：

| 参数 | 默认 | 说明 |
|------|------|------|
| `--branch <main\|dev>` | `main` | 决定部署目标环境与 Pages 分支 |
| `--env <name>` | 按 branch 推断 | 显式指定 Wrangler 环境（生产传 `--env=`） |
| `--keep-secrets` | `false` | 跳过覆盖远端业务 Secrets |
| `--skip-migrate` | `false` | 跳过 D1 migrations（reconcile 仍执行） |
| `--skip-reconcile` | `false` | 跳过 D1 schema reconcile（仅排错用） |
| `--skip-server` / `--skip-client` | `false` | 跳过后端或前端部署 |
| `--api-base <url>` | 自动探测 | 手动指定 Pages 代理的 Workers URL |

> **重要**：`wrangler.toml` 包含 `[env.dev]`，手动执行生产 `wrangler deploy` 时必须显式传 `--env=""`（bash）或 `--env=`（Node spawn），避免多环境歧义警告。

---

## 四、手动分步部署（不覆盖 Secret）

```bash
cd server
node ../scripts/reconcile-d1-schema.mjs --remote --database monolith-db
node ../scripts/repair-d1-migrations.mjs --remote --database monolith-db
npx wrangler d1 migrations apply monolith-db --remote
node ../scripts/reconcile-d1-schema.mjs --remote --database monolith-db
npx wrangler deploy --env=""
printf '%s' "https://monolith-server.<subdomain>.workers.dev" | \
  npx wrangler pages secret put API_BASE --project-name monolith-client --env production
cd .. && npm run build
cd client && npx wrangler pages deploy dist --project-name monolith-client --branch main --commit-dirty=true
```

---

## 五、回滚与常见排错

- **Workers 回滚**：Dashboard → Workers & Pages → `monolith-server` → Deployments → Rollback。
- **Pages 回滚**：Dashboard → Pages → `monolith-client` → Deployments → Rollback。
- **D1 Time Travel 回滚**：`npx wrangler d1 time-travel info monolith-db` 查看书签后执行 `npx wrangler d1 time-travel restore monolith-db --bookmark <id>`（保留 30 天）。
- **错误码 `10089`（无 Analytics Engine 权限）**：在 Dashboard 开通 AE 数据集，或注释 `wrangler.toml` 中 `[[analytics_engine_datasets]]`（`/api/track` 会静默返回 204）。
- **预建库 `duplicate column`**：先依次执行 `reconcile-d1-schema.mjs --remote`、`repair-d1-migrations.mjs --remote --dry-run` 核对后补记，再 apply migrations。
- **PWA 未更新**：DevTools → Application → Service Workers → Unregister 并硬刷新，或在后台清理缓存。
- **健康检查路径**：仅暴露 `/api/health`（根路径 `/health` 不存在）。

---

## 参考链接

- [Cloudflare Workers 文档](https://developers.cloudflare.com/workers/)
- [Cloudflare D1 Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/)
- [存储适配器](Storage-Adapters) · [控制台配置](Console-Settings) · [分支策略](Branch-Strategy)
