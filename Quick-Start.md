# 🚀 快速开始

5 分钟在本地跑起 Monolith V3 开发环境。

---

## 环境要求

| 工具 | 版本 | 说明 |
|------|------|------|
| **Node.js** | **`>= 22.19.0`** | 以仓库 `.nvmrc` 为准，推荐使用 nvm / fnm |
| **npm** | `>= 10` | 根仓库使用 npm workspaces，以 `package-lock.json` 为唯一锁文件 |
| **Wrangler** | `4.x` | 随项目 `devDependencies` 安装，使用 `npx wrangler` 即可 |
| **Git** | `>= 2.x` | 版本控制 |

---

## 1. 克隆并安装依赖

```bash
git clone https://github.com/one-ea/Monolith.git
cd Monolith

# 切换 Node 22（如使用 nvm）
nvm install && nvm use

# 严格按锁文件安装依赖（请勿在根目录裸跑 npm install）
npm ci

# 环境自检（校验 Node >= 22.19.0 与 Wrangler 配置）
npm run doctor:local
```

> **Windows 提示**：建议提前执行 `git config --global core.autocrlf input`，并将仓库放在纯本地盘（避开 OneDrive 同步目录）。

---

## 2. 配置本地密钥（`server/.dev.vars`）

在 `server/` 目录下创建 `.dev.vars`（已被 `.gitignore` 忽略，**严禁提交**）：

```env
ADMIN_PASSWORD=replace_with_a_strong_password
JWT_SECRET=replace_with_at_least_32_random_chars
REACTION_SALT=replace_with_another_random_salt

# 可选：自定义内容访问锁签名密钥与 PBKDF2 迭代次数
# UNLOCK_SECRET=replace_with_dedicated_secret
# UNLOCK_PBKDF2_ITERATIONS=10000

# 可选：服务访问令牌（MCP / 自动化调用 /api/admin/*）
# MCP_API_TOKEN=replace_with_random_token

# 可选：切换数据库后端（默认 d1）
# DB_PROVIDER=turso
# TURSO_URL=libsql://your-db.turso.io
# TURSO_AUTH_TOKEN=...

# 可选：切换对象存储（默认 r2）
# STORAGE_PROVIDER=s3
# S3_ENDPOINT=https://s3.amazonaws.com
# S3_REGION=auto
# S3_BUCKET_NAME=monolith-uploads
# S3_ACCESS_KEY=...
# S3_SECRET_KEY=...
```

> 生成随机密钥：`openssl rand -base64 48`。

---

## 3. 初始化本地 D1 数据库

在仓库根目录执行：

```bash
# 应用 formal migrations (0001 ~ 0016) 并幂等对齐 Schema
npm run db:migrate:local
npm run db:reconcile:local

# （可选）灌入示例文章
npm run db:seed:test-posts:local
```

> 本地 D1 状态位于 `server/.wrangler/state/`，删除即重置。

---

## 4. 启动前后端开发服务

```bash
npm run dev
```

| 入口 | 说明 |
|------|------|
| `http://localhost:5173` | 博客前台（Vite 自动代理 `/api`、`/cdn`、`/rss.xml`、`/sitemap.xml`、`/robots.txt` 至 `:8787`） |
| `http://localhost:5173/admin/login` | 管理后台登录页 |
| `Ctrl+Shift+A` / 双击 Logo | 快捷唤起管理登录弹窗（`AdminGate`） |
| `http://localhost:8787/api/health` | Workers 后端健康检查 |

---

## 5. 常用验证与维护命令

```bash
npm run check:boundaries          # 推送目录白/黑名单与锁文件合规校验
npm run check                     # 全工作区 TypeScript 检查（含 client/functions 与 seo-core）
npm run lint                      # 全工作区 ESLint（--max-warnings 0）
npm test                          # Vitest 全量单测（43 个测试文件）
npm run build                     # 前端生产构建（含 PWA）
node scripts/check-brand-assets.mjs  # 品牌 SVG/PNG 尺寸与令牌校验
```

> 仓库已移除不存在的 `db:generate` 命令；正式 SQL 迁移统一在 `server/src/migrations/` 手工编写并审核。详见 [后端指南](Backend-Guide)。

---

## 故障排查

- **提示 Node 版本不符**：执行 `nvm use` 切换到 `>= 22.19.0`，再跑 `npm run doctor:local`。
- **`/api/*` 代理报错**：确认 `npm run dev` 中的 `server`（`:8787`）未因端口占用退出。
- **本地 D1 迁移报错**：`rm -rf server/.wrangler/state` 后重跑 `npm run db:migrate:local && npm run db:reconcile:local`。
- **本地验证 Pages Functions**：使用独立 `--persist-to` 绝对路径，避免与 `wrangler dev` 抢占 `.wrangler/state` 引发 `SQLITE_BUSY`。

---

## 下一步

- 部署到线上 → [部署指南](Deployment)
- 二次开发页面 → [前端指南](Frontend-Guide)
- 扩展后端接口 → [后端指南](Backend-Guide)
