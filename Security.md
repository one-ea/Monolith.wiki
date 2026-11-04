# 🛡️ 安全设计

Monolith 共部署 14 项主动安全加固，覆盖认证、输入、网络、存储、隐私五个层面。

> 与仓库根目录 [SECURITY.md](https://github.com/one-ea/Monolith/blob/main/SECURITY.md) 同步。

---

## 1. 认证与会话

### JWT 鉴权

- 所有 `/api/admin/*` 路由强制验证 Bearer Token
- HS256 算法，默认 8 小时过期
- `JWT_SECRET` 通过 `wrangler secret put` 注入（≥32 字节）
- 登出时 token 加入黑名单直到自然过期

### 登录限流

- `/api/auth/login` 限制 **5 次 / 15 分钟 / IP**
- 触发后返回 429，建议 fail2ban 配合阻断

### 单设备登录

新登录会撤销旧 token，防止 token 泄漏后被并行使用。

---

## 2. 输入与输出

### XSS 防护（双层）

- **前端**: 评论与文章渲染前用 DOMPurify 净化
- **后端**: Markdown 转 HTML 后再次 DOMPurify 服务器端净化
- 严格白名单标签 / 属性

### Markdown URI 过滤

阻止 `javascript:`, `data:`, `vbscript:` 等恶意协议链接。仅放行 `http(s)://`, `mailto:`, `tel:`, 站内相对路径。

### SQL 注入防护

- Drizzle ORM 全部参数化查询
- 禁止 `sql.raw()` 字符串拼接（ESLint 规则强制）
- 三套 schema 同步避免某后端漏改

### 评论邮箱隔离

- 用户填写的邮箱**只用于头像 Gravatar 哈希**
- 后台管理界面不展示原邮箱（防泄漏）
- 仅 OPENAPI 审计日志记录哈希值

---

## 3. 网络与边缘

### CORS 严格控制

```typescript
const allowedOrigins = env.CORS_ALLOWED_ORIGINS?.split(',') ?? [];
```

- 默认仅允许 Pages 自身域名
- 自定义域名需显式加入 `CORS_ALLOWED_ORIGINS`

### 安全响应头

`client/functions/_middleware.ts` 与 Workers 双层注入：

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Content-Security-Policy: default-src 'self'; ...
```

### SSRF 防护

导入器 fetch 前校验目标 IP：

- 拒绝 RFC1918 私网段 (10/8, 172.16/12, 192.168/16)
- 拒绝 127/8, 169.254/16 (link-local), 224/4 (multicast)
- 拒绝 localhost / 元数据服务地址

### 速率限制（公开写入）

- 评论：3 次 / 5 分钟 / IP
- Reaction：10 次 / 1 分钟 / IP+UA

---

## 4. 存储与密钥

### 密钥管理

| 名称 | 来源 | 用途 |
|------|------|------|
| `ADMIN_PASSWORD` | `wrangler secret put` | 唯一管理员密码 |
| `JWT_SECRET` | `wrangler secret put` (≥32B) | JWT 签名 |
| `REACTION_SALT` | `wrangler secret put` | 反应指纹哈希盐 |
| `UNLOCK_SECRET` | `wrangler secret put`（可选） | 访问密码解锁 token 的独立签名密钥；缺省时从 `JWT_SECRET` 域分离派生 |
| `UNLOCK_PBKDF2_ITERATIONS` | Worker Variables（可选） | PBKDF2 迭代次数；默认 120000，Free 计划建议 10000 |
| `UNLOCK_TTL_HOURS` | Worker Variables（可选） | 解锁凭证有效期，默认 12 小时，范围 1-168 |

> ⚠️ 禁止把 secret 写入 `.env` 提交。`.gitignore` 已屏蔽 `.dev.vars` / `.env*`。

### 反应指纹

```typescript
const fingerprint = sha256(`${ip}:${ua}:${REACTION_SALT}`);
```

- `REACTION_SALT` 缺失时拒绝接受反应（防匿名指纹推算）
- 32 字节随机盐，每个项目独立

### 访问密码

- 存储：`content_locks(kind, name, password_hash)`，`kind` 为 `post` / `tag` / `category` / `series`。
- 哈希：WebCrypto PBKDF2-HMAC-SHA256，随机盐 + 版本化格式 `pbkdf2-sha256$1$iterations$salt$hash`；验证按存储的迭代次数计算。
- 传输：`POST /api/posts/:slug/unlock` 与 `POST /api/series/:slug/unlock` 只接受 JSON body，密码不进入 query / URL / 日志。
- 凭证：独立的 HMAC token（`mu1.*`），通过 HttpOnly、Secure、SameSite=Lax、`Path=/api` cookie 下发；token 内含密码哈希指纹，改密后旧凭证立即失效。**不复用后台 JWT**，避免读者 token 获得 `/api/admin/*` 权限；admin JWT 同时校验 `sub` / `scope`。
- 缓存：401 与已解锁 200 都返回 `Cache-Control: private, no-store` 和 `Vary: Cookie, Authorization`；RSS / sitemap / llms / `.md` 永远匿名，不感知解锁 cookie。
- 限流：内存 burst + D1 `unlock_attempts` 跨 isolate 计数；IP + 目标 10 次 / 15 分钟，IP 全局 30 次 / 15 分钟，超限 429。
- 泄露面：公开列表、搜索、RSS、sitemap、`llms.txt`、`llms-full.txt`、`/posts/:slug.md`、系列列表、标签 / 分类计数、评论 / 表情接口默认排除锁定内容。
- 缓存：锁变更后若配置了 `CLOUDFLARE_ZONE_ID` 与 `CLOUDFLARE_API_TOKEN`，会 best-effort 执行一次 zone purge；未配置时依赖列表 / feed 自身的 TTL 收敛（列表 60s、RSS / sitemap 1h）。

### 备份保护

- `/cdn/:key` 只允许 `uploads/` 前缀；`backups/` 等内部对象不会被匿名读取
- 备份预览 / 恢复走 `/api/admin/backup/*`，强制 JWT 鉴权
- 备份文件自动 gzip 压缩

### 数据库防注入

- 全部使用 Drizzle ORM 参数化
- 三端 schema 同步（D1/Turso/PostgreSQL）
- 外键 ON DELETE/UPDATE 模式必须明确指定

---

## 5. 隐私合规

### Cookie 同意

- 首次访问展示 GDPR 风格同意横幅
- 拒绝则禁用所有非必要 cookie / localStorage
- 选择持久化于 `localStorage.cookie_consent`

### 隐私政策

- `/privacy` 路由提供静态隐私政策页
- 仓库内置 `PRIVACY.md`，Pages 与 GitHub 双渠道公示

### Sourcemap 关闭

生产构建禁用 sourcemap，避免源码暴露：

```ts
// vite.config.ts
build: { sourcemap: false }
```

### 浏览器指纹最小化

- 不部署 Google Analytics / 第三方 tracker
- 自研 Analytics 仅记录 path / referrer / UA family（不记录精确 UA）

---

## 自动化扫描

### CI 静态扫描

| 工具 | 范围 | 触发 |
|------|------|------|
| **CodeQL** | TS/JS 漏洞模式（**extended** 扩展查询集） | push + 每周 |
| **Gitleaks** | 全历史密钥扫描（CI 必需检查，`.gitleaks.toml` 含 AI 密钥等非提供商模式自定义规则） | push + PR |
| **Dependabot** | npm 依赖 CVE + 版本更新（minor/patch 自动合并，major 人工审） | 每日 |
| **ESLint** | 代码安全规则 (no-eval, no-script-url) | push + PR |
| **Secret scanning + Push protection** | GitHub 原生：推送时拦截密钥 | 实时 |

### 依赖审计

```bash
npm audit --production
npm outdated
```

CI 中失败会阻塞合并（`Lint` / `Typecheck` / `Build` / `Gitleaks` 均为 main 与 dev 分支的必需检查，且强制 review thread 全部 resolved）。

---

## 登录防护（控制台可调）

- **Cloudflare Turnstile** — 控制台"安全防护"开启后，登录前必须通过人机验证；服务端经 `siteverify` 校验（网络异常按失败处理，防绕过），未配置 `TURNSTILE_SECRET` 时返回明确的 503 修复指引
- **JWT 会话时长** — 1 / 7 / 30 天可选，重新登录后按新时长签发
- **速率限制** — 登录（默认 5 次 / 15 分钟）、友链申请（3 次 / 小时）、留言板（5 次 / 小时）全部控制台可调（服务端 clamp 白名单，15s 缓存）；限流为 isolate 级内存实现，属"尽力而为"，Turnstile 是登录的硬防线

## 凭据边界

真实密钥只通过 Workers secret / CI secret 注入，**永不**写入 D1 settings、仓库、文档或日志；控制台对凭据只做布尔状态检测（`/api/admin/*-status` 端点不返回任何值）。详见 [控制台配置 · 配置与 Secret 的边界](Console-Settings)。

---

## 报告漏洞

发现漏洞请按 [SECURITY.md](https://github.com/one-ea/Monolith/blob/main/SECURITY.md) 流程上报：

1. 不要公开 Issue
2. 通过 GitHub Security Advisories 或仓库联系方式发送
3. 48 小时内确认 / 7 天评估 / 14-30 天修复 / 30 天披露

---

## 延伸阅读

- [SECURITY.md](https://github.com/one-ea/Monolith/blob/main/SECURITY.md) — 仓库官方安全策略
- [PRIVACY.md](https://github.com/one-ea/Monolith/blob/main/PRIVACY.md) — 隐私政策原文
- [部署指南 - 密钥配置](Deployment#关键密钥生产) — 生产 secret 注入
- [后端指南 - 安全要点](Backend-Guide#安全要点) — 代码层落地