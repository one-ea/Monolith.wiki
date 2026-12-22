# 🛡️ 安全与隐私设计

> 与仓库根目录 [SECURITY.md](https://github.com/one-ea/Monolith/blob/main/SECURITY.md) 及 [PRIVACY.md](https://github.com/one-ea/Monolith/blob/main/PRIVACY.md) 保持 100% 同步。

---

## 1. 认证、会话与访问锁

- **恒时口令比较**：后台密码与 `MCP_API_TOKEN` 统一使用 `secretEquals`（SHA-256 + UTF-16 码元编码），防时序侧信道与未代理对碰撞。
- **管理员 JWT**：HS256 签名，前端存于 `localStorage` 的 `monolith_token`；控制台可选 `1 / 7 / 30` 天（服务端限幅 `1–90` 天，默认 7 天）。
- **登录防护**：`/api/auth/login`（含 `AdminGate`）支持 Cloudflare Turnstile 人机验证；边缘速率限制默认 5 次 / 15 分钟 / IP（控制台可调）。
- **内容访问锁**：文章 / 标签 / 分类 / 系列密码以 PBKDF2 存储于 `content_locks`，解锁凭证为独立域分离 HMAC `HttpOnly` Cookie（`monolith_unlock`，`Path=/api`，`SameSite=Lax`，默认 12h、`UNLOCK_TTL_HOURS` 可配 `1–168h`），改密即失效；公开列表 / 搜索 / RSS / sitemap / `llms*.txt` 自动排除锁定内容。
- **状态探测脱敏**：`*-status` 端点均需管理员鉴权，仅返回布尔配置状态与非敏感生效标识，绝不返回真实密钥。

---

## 2. 输入净化与出站 SSRF 防护

- **XSS 防护**：前台与评论正文经 DOMPurify 净化；Pages Functions 爬虫预渲染（`client/functions/_markdown.ts`）与 `@monolith/seo-core` 使用无 DOM 严格白名单，拦截 `javascript:` / `data:` 及控制字符绕过。
- **自定义代码注入**：`custom-injection.ts` 仅允许带 `src` 的外部脚本，过滤内联 `<script>` / `<style>` / `<iframe>` / `<form>`，且注入字段不入 `localStorage` 首屏缓存。
- **SQL 注入防护**：D1 / Turso / PostgreSQL 全量 Drizzle 参数化查询，禁止 `sql.raw()`。
- **统一出站 SSRF 守卫（`server/src/security/outbound-url.ts`）**：WebDAV 备份、外链图片转存、`triggerWebhook` 与 `/api/admin/test-webhook` 强制 `https:`、禁 URL 内嵌凭据、禁重定向、超时保护并拦截私网/loopback/link-local/元数据网段；正确解码 WHATWG `new URL()` 规范化后的 IPv4-mapped IPv6 十六进制双段形式（如 `[::ffff:7f00:1]`）。
- **公开表单防滥用**：评论 / 友链 / 留言具备 Honeypot（`_hp`）与可配速率限制（Turnstile 当前仅接入 `/api/auth/login`，公开表单暂未启用时间戳校验）。

---

## 3. 网络响应头与真实边界说明

- **Workers API**：下发 `Strict-Transport-Security`、`X-Content-Type-Options: nosniff`、`Referrer-Policy`、`Permissions-Policy`，`/api/*` 强制 `X-Frame-Options: DENY`（仅 `/cdn/*` 豁免以支持 PDF iframe 嵌入预览）。
- **Pages 侧**：`_middleware.ts` 补发 `HSTS`，`client/public/_headers` 为静态资源设置 `nosniff`；全站 `Content-Security-Policy` 响应头目前尚未启用（规划中）。
- **CORS 现状**：Workers 与 Pages Functions 双侧按请求动态反射 `Origin || "*"`（无固定 Origin 白名单；管理鉴权使用 Bearer Token 而非 Cookie，解锁 Cookie 仅限 `Path=/api` + `SameSite=Lax`）。
- **生产构建**：强制 `sourcemap: false`；`/api/health` 不暴露底层数据库或对象存储服务商。

---

## 4. 隐私与合规

- **评论隐私**：公开 API 剥离 `authorEmail`；头像在浏览器本地以昵称首字渲染，零第三方头像外链请求。
- **第一方统计 vs 第三方脚本同意**：内置第一方匿名统计（`localStorage` `monolith_vid` + `POST /api/track`，无原始 IP 与跨站 Cookie）默认运行且可在后台关闭；Cookie 同意横幅（`_gdpr_consent`）仅门控勾选需同意的外部第三方脚本，访客可随时在 `/privacy` 点击「重置 Cookie 偏好」撤回。

---

## 5. 自动化安全扫描与供应链

- **9 项分支必检**（`main` & `dev`）：`Push Boundaries`、`Gitleaks`、`Lint`、`Typecheck`、`Test`、`Build`、`ESLint 安全扫描`、`CodeQL (javascript-typescript)`、`CodeQL (actions)`。
- **Actions 供应链**：全部工作流 `uses:` 固定完整 commit SHA，设置 `persist-credentials: false`，仓库 `default_workflow_permissions` 收紧为 `read`。
- **Dependabot**：全部 4 组依赖更新面向 `dev` 分支，合入预览线验证后再晋升 `main`。

---

## 报告安全漏洞

请勿在公开 Issue / PR / Discussions 中披露漏洞细节，请通过 [GitHub Security Advisories](https://github.com/one-ea/Monolith/security/advisories/new) 私密上报。完整 SLA 与范围见 [SECURITY.md](https://github.com/one-ea/Monolith/blob/main/SECURITY.md)。
