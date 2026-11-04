# Monolith 部署指南

> 本文聚焦 Cloudflare 全栈部署。Turso / PostgreSQL 等替代后端见 [Wiki · 存储适配器](https://github.com/one-ea/Monolith/wiki/Storage-Adapters)。

## 5 分钟速通（已有 Cloudflare 账号 + Node ≥ 22）

```bash
git clone https://github.com/one-ea/Monolith.git && cd Monolith
npm install
npx wrangler login          # 浏览器 OAuth 一次
npm run deploy:cloudflare   # 一键全链路
```

执行成功后访问：
- 前端：https://&lt;your-pages-project&gt;.pages.dev
- 后端：https://monolith-server.&lt;subdomain&gt;.workers.dev/api/health → `{"status":"ok","timestamp":"..."}`

---

## 部署方案对比

| 方案 | 状态 | 优点 | 缺点 |
|------|------|------|------|
| **本机 CLI** `npm run deploy:cloudflare` | ✅ 生产验证 | 全平台支持，预检完善，可调试 | 需本机装 Node + wrangler |
| **GitHub Actions** `deploy-cloudflare.yml` | ⚠️ 待端到端验证 | 推到 main 自动触发，无需本机环境 | CI 端尚未跑通完整链路，验收前请慎用 |
| **手动 wrangler** 分步执行 | 🟡 可用兜底 | 极致掌控、便于排错 | 步骤多易遗漏 |

> **强烈推荐**：首次部署务必走 **本机 CLI**，验证 Cloudflare 资源齐全后再考虑接入 CI。

---

## 一、首次部署完整流程

### 步骤 1 · Cloudflare 侧资源准备

#### 1.1 注册账号 / 准备域名（可选）

无自有域名时，Pages 会自动分配 `*.pages.dev`，Workers 自动分配 `*.workers.dev`，足够生产使用。

#### 1.2 在 Dashboard 创建以下资源

| 资源 | 创建路径 | 默认名称（可改） |
|------|---------|----------------|
| **D1 数据库** | Workers & Pages → D1 → Create database | `monolith-db` |
| **R2 存储桶** | R2 → Create bucket | `monolith-assets` |
| **Pages 项目** | Workers & Pages → Create → Pages → Direct Upload | `monolith-client` |
| **Analytics Engine**（可选） | Workers & Pages → Analytics Engine → Create | `monolith_analytics` |

> Pages 项目首次创建可以选 **Direct Upload** 占位空项目，后续脚本会通过 wrangler 推送真实产物。

> **Analytics Engine 说明**：`server/wrangler.toml` 默认带有 `[[analytics_engine_datasets]]` 绑定（`binding = "AE"`、`dataset = "monolith_analytics"`）。首次 `wrangler deploy` 若报 `workers.api.error.no_access_to_analytics_engine [code: 10089]`，表示当前 Cloudflare 账户尚未启用 Analytics Engine；可在 Dashboard 启用/创建数据集后重试。不需要 AE 增强分析时，注释整段 `[[analytics_engine_datasets]]` 即可，`/api/track` 会静默返回 204，不影响正文、评论和其他统计。

#### 1.3 把 D1 ID 填回仓库

创建完 D1 后复制 `database_id`，写入 `server/wrangler.toml`：

```toml
[[d1_databases]]
binding = "DB"
database_name = "monolith-db"
database_id = "你刚才复制的-uuid"   # ← 替换这里
migrations_dir = "src/migrations"
```

### 步骤 2 · 本机环境准备

| 工具 | 最低版本 | 验证命令 |
|------|---------|---------|
| Node.js | ≥ 22 | `node -v` |
| npm | ≥ 10 | `npm -v` |
| Git | 任意 | `git --version` |

> Windows 用户建议用 [nvm-windows](https://github.com/coreybutler/nvm-windows) 安装 Node，避免直接安装包路径污染。

#### Windows 11 前置卫生（强烈建议，v2.3.1+）

部署脚本本身已处理 npm shim / spawnSync / 非 TTY 三大坑，但下面三条「环境卫生」类问题需用户自己防：

1. **关闭 git autocrlf**：clone 前先执行
   ```powershell
   git config --global core.autocrlf input
   ```
   否则 `wrangler.toml` / `*.mjs` 会被改成 CRLF，wrangler 解析 toml 偶发报怪错。脚本启动时会检测并 warn。
2. **避开 OneDrive / 网盘同步路径**：把仓库放在 `C:\dev\Monolith` 等纯本地目录，不要放 `C:\Users\<you>\OneDrive\` 下，否则 OneDrive 实时同步会与 Node `fs.watch` 抢锁，构建偶发卡死。脚本启动时会检测并 warn。
3. **Defender 排除（可选，加速构建）**：设置 → 病毒和威胁防护 → 排除项 → 添加仓库根目录的 `node_modules` `dist` `.wrangler`。

#### macOS 注意点

- **不要 `brew install wrangler`**：Apple Silicon 上 Homebrew 可能拿到 x86_64 binary 跑 Rosetta，偶发段错误。始终用项目本地的 `npx wrangler`（自动是 ARM64）。
- **首次 OAuth 触发 Gatekeeper**：macOS Sequoia 15+ 弹「无法验证开发者」对话框时，系统设置 → 隐私与安全性 → 允许通过即可。

### 步骤 3 · 生成必备密钥

Monolith 需要三个 secret，本机生成后由部署脚本写入 Workers：

```bash
# Linux / macOS
export ADMIN_PASSWORD="$(openssl rand -base64 24)"
export JWT_SECRET="$(openssl rand -base64 48)"
export REACTION_SALT="$(openssl rand -hex 16)"
echo "ADMIN_PASSWORD=$ADMIN_PASSWORD"   # 记下来，登录 /admin 用
```

```powershell
# Windows PowerShell
$env:ADMIN_PASSWORD = [Convert]::ToBase64String((1..18 | %{ Get-Random -Max 256 } | %{ [byte]$_ }))
$env:JWT_SECRET     = [Convert]::ToBase64String((1..36 | %{ Get-Random -Max 256 } | %{ [byte]$_ }))
$env:REACTION_SALT  = -join ((48..57)+(97..102) | Get-Random -Count 32 | %{ [char]$_ })
```

| Secret | 用途 | 长度建议 |
|--------|------|---------|
| `ADMIN_PASSWORD` | 后台 `/admin` 登录密码 | ≥ 24 字符 |
| `JWT_SECRET` | Session token 签名密钥 | ≥ 48 字符 |
| `REACTION_SALT` | 文末 Reaction 匿名 ID 加盐 | ≥ 32 字符 |

可选 secret（对应功能开启时才需要，配置方式见 [控制台配置](Console-Settings)）：

| Secret | 用途 |
|--------|------|
| `TURNSTILE_SECRET` | 登录页 Cloudflare Turnstile 人机验证（控制台"安全防护"开启时必需） |
| `RESEND_API_KEY` | 新评论 / 友链邮件通知（发件人、收件人在控制台"通知与集成"配置） |
| `CLOUDFLARE_API_TOKEN` | AE 增强分析 GraphQL 查询（需 Account Analytics:Read 权限） |
| `UNLOCK_SECRET` | 访问密码解锁 token 签名（可选；建议单独设置，未设置时从 `JWT_SECRET` 域分离派生） |

> 基础 secret 也可以在 Cloudflare Dashboard → 对应 Worker → Settings → Variables and Secrets 手动添加，只要在 deploy 脚本前完成即可。

> **访问密码**：首次部署会应用 `0015_access_locks.sql` 创建 `content_locks` / `unlock_attempts`。未设置 `UNLOCK_SECRET` 时会从 `JWT_SECRET` 域分离派生签名密钥；Free 计划建议同时设置 `UNLOCK_PBKDF2_ITERATIONS=10000`，Paid 计划可用默认 120000。

`CLOUDFLARE_ACCOUNT_ID` 不再写死在仓库里。脚本解析顺序：环境变量 → `npx wrangler whoami --json` 的单账户登录态 → 明确报错。OAuth 单账户用户无需配置；多账户或 API Token 模式下请显式设置 32 位十六进制账户 ID：

```bash
# macOS / Linux
export CLOUDFLARE_ACCOUNT_ID="<32 位十六进制账户 ID>"

# Windows PowerShell
$env:CLOUDFLARE_ACCOUNT_ID = "<32 位十六进制账户 ID>"

# Windows CMD
set "CLOUDFLARE_ACCOUNT_ID=<32 位十六进制账户 ID>"
```

### 步骤 4 · 一键部署

```bash
npx wrangler login            # 首次执行
npm run deploy:cloudflare
```

脚本会按顺序执行：

```
==> 补齐远程 D1 schema 兼容列      (reconcile，先补旧库缺列)
==> 检查并修复 D1 迁移记录          (预建库按结构补记，避免 duplicate column)
==> 应用远程数据库迁移              (wrangler d1 migrations apply --remote)
==> 复核远程 D1 schema 兼容列       (reconcile，幂等)
==> 写入 Backend 的 ADMIN_PASSWORD / JWT_SECRET   (如已 export)
==> 部署 Cloudflare Workers 后端  (自动从输出抓 workers.dev URL)
==> 写入 Cloudflare Pages 的 API_BASE
==> 构建前端                    (vite build + PWA generateSW)
==> 部署 Cloudflare Pages 前端  (wrangler pages deploy --branch main)
```

### 步骤 4b · 不覆盖生产 secret 的分步部署（已上线站点日常更新）

`deploy:cloudflare` 的 secret 步骤会用**当前 shell 的明文覆盖**远端值。已上线站点本地没有明文时，走分步链路，业务 secret 全程不被触碰：

```bash
cd server
node ../scripts/reconcile-d1-schema.mjs --remote
node ../scripts/repair-d1-migrations.mjs --remote
npx wrangler d1 migrations apply monolith-db --remote
node ../scripts/reconcile-d1-schema.mjs --remote
npx wrangler deploy
npx wrangler pages secret put API_BASE --project-name monolith-client --env production   # 交互输入你的 workers.dev URL
cd ..
npm run build
cd client && npx wrangler pages deploy dist --project-name monolith-client --branch main --commit-dirty=true
```

> 前端上传受 `client/public/.assetsignore` 约束：旧格式字体（`.ttf`/`.woff`）不上传，Pages 体积约 2.2MB / 97 个文件。

### 步骤 5 · 验证

```bash
# 后端健康检查
curl https://monolith-server.<your-subdomain>.workers.dev/api/health
# 应返回: {"ok":true,"db":"d1",...}

# 前端首页
curl -I https://<your-pages-project>.pages.dev
# 应返回 HTTP/2 200

# 管理员登录（可选 curl 验证，正式使用走浏览器 /admin 即可）
curl -X POST https://monolith-server.<your-subdomain>.workers.dev/api/auth/login \
  -H 'Content-Type: application/json' \
  -d "{\"password\":\"$ADMIN_PASSWORD\"}"
# 应返回 {"token":"<JWT>"}，后续 /api/admin/* 携带 Authorization: Bearer <token>
```

浏览器打开 `/admin`，用 `ADMIN_PASSWORD` 登录。看到「主页 / 文章 / 媒体 / 设置」面板即部署成功。

> 注意：登录端点是 `/api/auth/login`，不是 `/api/admin/login`。后者会返回 401 「未认证」。

---

## 二、部署脚本参数

`scripts/deploy-cloudflare.mjs` 支持以下参数：

| 参数 | 默认 | 说明 |
|------|------|------|
| `--pages-project <name>` | `monolith-client` | Pages 项目名 |
| `--branch <name>` | `main` | Pages 部署分支（main = production，其余 = preview） |
| `--api-base <url>` | 自动探测 | 手动指定 Workers URL（用于域名定制场景） |
| `--skip-migrate` | false | 只跳过远程数据库迁移；schema reconcile 仍执行 |
| `--skip-reconcile` | false | 跳过 D1 schema 兼容列补齐（仅高级排错使用） |
| `--skip-server` | false | 跳过 Workers 部署 |
| `--skip-client` | false | 跳过 Pages 前端部署 |

示例：

```bash
# 仅重新部署前端（后端无变更时加速；仍会执行 reconcile）
npm run deploy:cloudflare -- --skip-migrate --skip-server

# 完全跳过数据库操作（仅在你已手动完成迁移与 reconcile 时使用）
npm run deploy:cloudflare -- --skip-migrate --skip-reconcile --skip-server

# 部署到 preview 分支
npm run deploy:cloudflare -- --branch dev

# 自定义 Pages 项目名
npm run deploy:cloudflare -- --pages-project my-blog
```

---

## 三、GitHub Actions 在线部署（⚠️ 待端到端验证）

### 触发方式

`.github/workflows/deploy-cloudflare.yml` 支持两种触发：

1. **自动**：推送到 `main` 且变更命中 `client/**` `server/**` `scripts/**` 等
2. **手动**：Actions 页 → Cloudflare Deploy → Run workflow

### 必备 Repository Secrets

| Secret | 取得位置 |
|--------|---------|
| `CLOUDFLARE_API_TOKEN` | Dashboard → My Profile → API Tokens → Create Custom Token |
| `CLOUDFLARE_ACCOUNT_ID` | Dashboard → 任意 Worker / Pages 项目右侧栏 |
| `ADMIN_PASSWORD` | 同步本机生成的值 |
| `JWT_SECRET` | 同步本机生成的值 |

### Token 权限组合（最小化）

- `Account → Cloudflare Pages → Edit`
- `Account → Workers Scripts → Edit`
- `Account → D1 → Edit`
- `Account → Workers R2 Storage → Edit`
- `Zone → Workers Routes → Edit`（如使用自定义域名）

### 已知问题

- 截至 v2.3.0，CI 端尚未跑通完整链路。本机 CLI 修复 Windows 兼容性后，CI 路径需主人单独触发一次 workflow_dispatch 验收
- 在线部署稳定前，**严禁直接推 main 触发自动部署**，请先用本机 CLI 部署，再手动触发 CI 做对比验证

---

## 四、故障排查

### 4.1 脚本卡在「应用远程数据库迁移」（Windows）

**现象**：跑到第一步后无任何输出，进程长时间挂起。

**根因**：v2.3.0 之前的脚本未对 `spawnSync` 启用 `shell:true`，Windows 找不到 `npm.cmd` 时静默挂起。

**解决**：升级到 v2.3.0+，脚本已自动 `shell:true`，并在 ENOENT 时给出明确提示。

### 4.2 `wrangler whoami` 401 Unauthorized

```bash
npx wrangler logout
npx wrangler login
```

或换用 API Token 模式：

```bash
export CLOUDFLARE_API_TOKEN="..."
export CLOUDFLARE_ACCOUNT_ID="..."
npm run deploy:cloudflare
```

### 4.3 D1 迁移报 `database not found`

- 检查 `server/wrangler.toml` 的 `database_id` 是否填对
- 确认 wrangler 当前账户与 D1 所属账户一致：`npx wrangler whoami`

### 4.4 Pages 部署成功但 `/api/*` 404

- 检查 `Cloudflare Pages → Settings → Variables → Production` 是否有 `API_BASE`
- 值应为 Workers 完整 URL，如 `https://monolith-server.<sub>.workers.dev`
- 重新触发一次部署：`npm run deploy:cloudflare -- --skip-migrate --skip-server`（仅前端）

### 4.5 OAuth 部署 429 Too Many Requests

Wrangler OAuth 模式连续部署会触发限流。等待约 60 秒，或切换 API Token：

```bash
export CLOUDFLARE_API_TOKEN="<your-token>"
npm run deploy:cloudflare
```

### 4.6 健康检查 `/health` 返回 404

Worker 仅暴露 `/api/health`，根路径 `/health` 不存在。请用：

```bash
curl https://monolith-server.<sub>.workers.dev/api/health
```

### 4.7 PWA 旧版本不更新

Service Worker 缓存所致。强制刷新：

- Chrome / Edge: F12 → Application → Service Workers → Unregister，再 Ctrl+Shift+R
- 或在 `/admin → 设置 → 缓存` 里点击「清空 PWA 缓存」

### 4.8 部署报 code 10089（Analytics Engine 未启用）

**现象**：`wrangler deploy` 在 Workers 上传阶段失败：

```text
workers.api.error.no_access_to_analytics_engine [code: 10089]
```

**根因**：`server/wrangler.toml` 默认声明了 `[[analytics_engine_datasets]]` 绑定，但当前 Cloudflare 账户尚未启用 Analytics Engine（或 API Token 没有对应权限）。

**处理方式二选一**：

1. 在 Cloudflare Dashboard → Workers & Pages → Analytics Engine 启用/创建数据集 `monolith_analytics`，然后重试；
2. 不需要 AE 增强分析时，注释 `server/wrangler.toml` 中的整段 `[[analytics_engine_datasets]]`，再部署。`/api/track` 会静默返回 204，不影响其他功能。

GitHub Actions 部署同样需要先完成账户级启用；workflow 不会代为开通。

### 4.9 预建库迁移报 `duplicate column: view_count`

**现象**：D1 数据库已提前建好并手工执行过迁移 SQL，但 `d1_migrations` 没有记录；`wrangler d1 migrations apply` 从 0001 重放并在 `0003_add_view_count.sql` 报重复列。

**处理**：

```bash
cd server
node ../scripts/reconcile-d1-schema.mjs --remote
node ../scripts/repair-d1-migrations.mjs --remote --dry-run   # 先看会补记哪些文件
node ../scripts/repair-d1-migrations.mjs --remote
npx wrangler d1 migrations apply monolith-db --remote
node ../scripts/reconcile-d1-schema.mjs --remote
```

`repair-d1-migrations.mjs` 只对“目标列已存在但迁移未记录”的 `ADD COLUMN` 文件补记；`0002_seed.sql` 在 posts 已有数据时会跳过，避免把种子文章和硬编码 tag 关联写进现有库。

---

## 五、手动 wrangler 分步部署（兜底方案）

当一键脚本失败时，可逐步手动执行：

```bash
# 1. 远程数据库：先补列、补记迁移记录，再 apply，最后复核
cd server
node ../scripts/reconcile-d1-schema.mjs --remote
node ../scripts/repair-d1-migrations.mjs --remote
npm run db:migrate:remote
node ../scripts/reconcile-d1-schema.mjs --remote

# 2. 写入 secret
echo "$ADMIN_PASSWORD" | npx wrangler secret put ADMIN_PASSWORD --name monolith-server
echo "$JWT_SECRET"     | npx wrangler secret put JWT_SECRET     --name monolith-server
echo "$REACTION_SALT"  | npx wrangler secret put REACTION_SALT  --name monolith-server

# 3. 部署 Workers
npm run deploy
# 输出尾部记录 https://monolith-server.<sub>.workers.dev，记下来

# 4. 写入 Pages 的 API_BASE（Production 环境）
echo "https://monolith-server.<sub>.workers.dev" | \
  npx wrangler pages secret put API_BASE --project-name monolith-client --env production

# 5. 构建 + 发布前端
cd ..
npm run build
cd client && npx wrangler pages deploy dist \
  --project-name monolith-client --branch main --commit-dirty=true
```

---

## 六、回滚

### 6.1 Workers 回滚

Cloudflare Dashboard → Workers & Pages → monolith-server → Deployments → 选历史版本 → Rollback。

### 6.2 Pages 回滚

Dashboard → Pages → monolith-client → Deployments → 选历史 deployment → 「Rollback to this deployment」。

### 6.3 D1 回滚

D1 不支持原生回滚，但 Cloudflare 自动保留最近 30 天的 PITR 快照：

```bash
npx wrangler d1 time-travel restore monolith-db --bookmark <bookmark-id>
```

获取 bookmark：`npx wrangler d1 time-travel info monolith-db`。

---

## 七、参考链接

- [Cloudflare Workers 文档](https://developers.cloudflare.com/workers/)
- [Cloudflare D1 时光机](https://developers.cloudflare.com/d1/reference/time-travel/)
- [wrangler CLI 命令参考](https://developers.cloudflare.com/workers/wrangler/commands/)
- [Monolith Wiki · 架构概览](https://github.com/one-ea/Monolith/wiki/Architecture)
- [Monolith Wiki · 故障排查](https://github.com/one-ea/Monolith/wiki/Troubleshooting)

