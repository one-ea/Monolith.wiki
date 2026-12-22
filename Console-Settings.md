# 🎛️ 控制台配置总览

> Monolith 的行为配置全部存放在 D1 `settings` 键值表（自由 key-value，新增键无需迁移）。设置读取自带短缓存（15s）；公开 GET API 响应头为 `max-age=15, s-maxage=60, stale-while-revalidate=30`。

配置入口：`/admin` → **站点配置**（含 8 个配置面）以及独立的 **搜索优化**（`/admin/seo`）、**访客统计**（`/admin/analytics`）和 **访问控制**（`/admin/access`）。

| 配置面 | 能力 |
|--------|------|
| **站点身份** | 标题、描述、站点域名 Origin（sitemap/robots/RSS/邮件链接基准）、图标 URL、OG 图 URL、时区、日期精度 |
| **主题外观** | 默认明暗模式（暗色/亮色/跟随系统）× 设计语言预设（`classic` / `apple` / `pixel`），即时预览；读者可在前台独立切换本机明暗偏好 |
| **首页呈现** | Hero 眉标 / 副标题 / 说明、快捷入口按钮、主题线索 |
| **作者名片** | 头像、名称、头衔、简介 |
| **社交与订阅** | 社交链接列表（安全协议校验、启停与图标）、全文 RSS 开关、`llms.txt` / Markdown 输出开关 |
| **通知与集成** | Webhook 目标（多地址 + 一键测试，强制 HTTPS + SSRF 校验）、Resend 发件人与管理员邮箱 |
| **安全防护** | 登录页 Cloudflare Turnstile 人机验证（开关 + Site Key + 服务端密钥状态）、JWT 会话时长（控制台 1 / 7 / 30 天，服务端上限 90 天）、登录/友链/留言速率限制 |
| **发现与注入** | 片段化外部代码注入：位置 / 作用域 / 同意策略独立控制，含常用统计服务预设模板 |

---

## 配置与 Secret 的边界

| 类别 | 位置 | 示例 |
|------|------|------|
| **行为/文案/开关** | 控制台 → D1 `settings` | 主题、限速、白名单、Webhook URL、Turnstile 开关与 Site Key |
| **凭据（Secret）** | `wrangler secret put` | `ADMIN_PASSWORD`、`JWT_SECRET`、`REACTION_SALT`、`TURNSTILE_SECRET`、`RESEND_API_KEY`、`MCP_API_TOKEN`、`UNLOCK_SECRET`、`CLOUDFLARE_API_TOKEN` |
| **基础设施拓扑** | `server/wrangler.toml` | D1 / R2 / AE 绑定、`SITE_ORIGIN`、Cron 与 `[env.dev]` 预览隔离 |

`*-status` 探测端点均需管理员鉴权，仅返回布尔配置状态与非敏感生效标识，**绝不回显真实密钥值**。

---

## 注入片段安全边界

- 仅允许**带 `src` 的外部脚本**（透传 `async` / `defer` / `data-*` / `crossorigin`）及 `meta` / `link` 等标签；内联 `<script>`、`<style>`、`<iframe>`、`<form>` 均由 DOMPurify 过滤。
- `custom_header`、`custom_footer`、`custom_snippets` **严禁写入 `localStorage` 首屏启动缓存**（`monolith_public_settings_v1`），防止已删除脚本在请求失败时残留执行。
- 含外部资源且开启「需访客同意」的片段，在访客于底部同意横幅明确接受之前**不会加载**；访客可随时在 `/privacy` 点击「重置 Cookie 偏好」撤回。
- 每个片段的外部脚本在单次 SPA 会话中仅执行一次，切换路由不重复计数。

---

## 访问控制（`/admin/access`）

支持为 `post`（slug）、`tag`（名称）、`category`（名称）、`series`（slug）设置访问密码（服务端 PBKDF2 哈希存入 `content_locks`）。加密内容自动从公开列表、搜索、RSS、sitemap、`llms.txt`、`llms-full.txt` 与 `/posts/:slug.md` 中排除；读者解锁后获得域分离 HMAC `HttpOnly` Cookie（`monolith_unlock`，`Path=/api`，默认 12h，改密失效）。

---

## 常用设置键参考

| 键 | 默认 | 说明 |
|----|------|------|
| `site_theme_mode` / `site_theme_design` | `system` / `classic` | 站点默认主题（同步写入 `monolith_site_theme` Cookie 防首屏闪烁） |
| `turnstile_enabled` / `turnstile_sitekey` | `false` / 空 | 登录页 Turnstile（需配合 `TURNSTILE_SECRET`） |
| `jwt_session_days` | `7` | 控制台可选 `1 / 7 / 30` 天（服务端限幅 `1–90`） |
| `login_rate_limit` / `login_rate_window_minutes` | `5` / `15` | 登录失败限流（15s 缓存） |
| `friendlink_rate_limit` / `guestbook_rate_limit` | `3` / `5`（每小时） | 公开表单限流 |
| `webhook_urls` | 空 | 每行一个或逗号分隔（须为 HTTPS 公网地址） |
| `llms_enabled` / `rss_enabled` | `true` / `true` | 控制 `/llms*.txt` 与 `/rss.xml` 开关 |
| `analytics_whitelist` / `ae_track_enabled` | 空 / `true` | AE 采集白名单与开关（15s 缓存） |
| `custom_snippets` | 空 | 注入片段 JSON 数组（空时回退旧 `custom_header` / `custom_footer`） |
