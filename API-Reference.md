# 📡 API 参考

Monolith 后端为 Hono 5 构建的 REST + JSON API，全部接口挂载在 Workers 上，生产环境由 Pages Functions 同源反代 `/api/*` 与 `/cdn/*`。

---

## 通用约定

- **管理鉴权**：请求头携带 `Authorization: Bearer <token>`（支持 `POST /api/auth/login` 签发的 HS256 JWT，或服务端配置的 `MCP_API_TOKEN` 恒时校验）。
- **JWT 有效期**：控制台可选 `1 / 7 / 30` 天（默认 `7` 天，服务端限幅 `1–90` 天）。
- **默认边缘缓存**：公开 `GET /api/*`（未单独设置 `Cache-Control` 时）返回 `Cache-Control: public, max-age=15, s-maxage=60, stale-while-revalidate=30`；`/api/admin/*` 与 `/api/auth/*` 跳过缓存。
- **内容类型**：JSON 请求/响应使用 `application/json`；文件上传使用 `multipart/form-data`。

---

## 健康检查与边缘信息

| 方法 | 路径 | 鉴权 | 说明 |
|------|------|------|------|
| `GET` | `/api/health` | 公开 | 返回 `{ status: "ok", timestamp }`（不暴露数据库或存储服务商） |
| `GET` | `/api/edge` | 公开 | 返回边缘节点 `colo` 信息（不触发数据库初始化） |

---

## 认证 (`/api/auth/*`)

| 方法 | 路径 | 鉴权 | 说明 |
|------|------|------|------|
| `POST` | `/api/auth/login` | 公开（限流） | body: `{ password, turnstile_token? }` → `{ token }`；默认 5 次 / 15 分钟 / IP，启用 Turnstile 后未传或校验失败返回 `400 turnstile_required` / `403 turnstile_invalid` / `503 turnstile_secret_missing` |
| `GET` | `/api/auth/me` | Bearer | 返回 `{ authenticated: true, user: "admin" }` 或 `{ authenticated: false }` |

---

## 公开内容与互动

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/posts` | 公开文章列表（分页、分类、标签、系列过滤；自动排除锁定内容） |
| `GET` | `/api/posts/:slug` | 文章详情；锁定且未解锁时返回 `401 post_locked`（`private, no-store`）；爬虫或带 `X-Monolith-Prerender: 1` 头不计浏览量 |
| `POST` | `/api/posts/:slug/unlock` | 校验文章/标签/分类/系列锁密码（仅接受 JSON body），成功下发域分离 HMAC `HttpOnly` Cookie（`monolith_unlock`，`Path=/api`，`SameSite=Lax`，默认 12h） |
| `GET` | `/api/posts/:slug/revisions` | 公开修订历史列表（不含旧正文，最多 50 版，隐藏草稿与锁定文章） |
| `GET` | `/api/posts/:slug/revisions/:id` | 公开修订段落级 Diff |
| `GET` / `POST` | `/api/posts/:slug/reactions` | 获取 / 切换轻互动表情（`like` / `heart` / `celebrate` / `think`；`REACTION_SALT` 加盐哈希去重） |
| `GET` / `POST` | `/api/posts/:slug/comments` | 获取已审核评论（剥离 `authorEmail`）/ 提交评论（访客进入待审核；管理员带有效 Bearer 直发；含 `_hp` 蜜罐与限流） |
| `GET` | `/api/search?q=...&limit=10` | 全文与标签搜索（匹配标题/摘要/正文/分类/标签，带高亮 `snippet`） |
| `GET` | `/api/categories` · `/api/tags` · `/api/series` | 公开分类、标签、专栏系列列表 |
| `GET` / `POST` | `/api/series/:slug` · `/api/series/:slug/unlock` | 系列详情与解锁 |
| `GET` | `/api/pages` · `/api/pages/:slug` | 独立页面导航列表与详情 |
| `GET` / `POST` | `/api/friends` | 公开友链列表与申请（默认 3 次 / 小时 / IP） |
| `GET` / `POST` | `/api/guestbook` | 公开留言列表（剥离邮箱）与提交（默认 5 次 / 小时 / IP + `_hp` 蜜罐） |
| `GET` | `/api/settings/public` | 公开站点设置（白名单归一化，绝不返回凭据） |
| `POST` | `/api/track` | 内置第一方匿名统计上报（AE 不可用时静默返回 `204`） |

---

## SEO / Feed / AI 接口

由 Pages Functions 同源代理，保留公开 Pages origin（不泄漏 `workers.dev`）：

| 路径 | 说明 |
|------|------|
| `/sitemap.xml` | 站点地图（排除草稿与锁定内容） |
| `/robots.txt` | 爬虫协议（支持控制台白名单追加规则） |
| `/rss.xml` | 全文 RSS 2.0（带 `<content:encoded>`，自动排除锁定文章） |
| `/llms.txt` · `/llms-full.txt` | AI / Agent 友好站点索引与全文（受 `llms_enabled` 开关控制） |
| `/posts/:slug.md` | 文章纯 Markdown 输出（排除草稿与锁定内容） |
| `/indexnow-key.txt` | IndexNow 域名验证密钥端点 |

---

## 管理后台 (`/api/admin/*`)

全部端点强制经过 `authenticateAdminBearer` 中间件（`JWT_SECRET` HS256 或 `MCP_API_TOKEN` 恒时校验）：

| 分组 | 关键路由 |
|------|---------|
| **文章与批量** | `GET/POST /api/admin/posts`、`GET/PUT/DELETE /api/admin/posts/:slug`、恢复、历史版本、批量发布/取消/置顶/删除、6 平台导入 `POST /api/admin/import` |
| **外链图片转存** | `POST /api/admin/posts/:slug/localize-images`、`POST /api/admin/localize-all-images`（走 `outbound-url.ts` HTTPS-only + SSRF 拦截） |
| **分类 / 标签 / 系列 / 页面** | `/api/admin/categories`、`/api/admin/tags`、`/api/admin/series`、`/api/admin/pages` CRUD |
| **互动审核** | `/api/admin/comments`（审核通过/回复/删除）、`/api/admin/friends`、`/api/admin/guestbook` |
| **访问控制锁** | `GET/PUT /api/admin/locks`（`kind`: `post` / `tag` / `category` / `series`，密码 PBKDF2 存储） |
| **媒体资产** | `GET /api/admin/media`、`POST /api/admin/media/upload`、`DELETE /api/admin/media/:key`（仅允许 `uploads/`） |
| **备份与恢复** | `/api/admin/backup/*`（JSON / R2-S3 / WebDAV；WebDAV 强制 `outbound-url.ts` 校验） |
| **分析与状态探测** | `/api/admin/analytics/*`、`/api/admin/ae-status`、`/api/admin/integration-status`（仅返回布尔状态与非敏感生效标识） |
| **站点设置与测试** | `GET/PUT /api/admin/settings`（全量合并语义）、`POST /api/admin/test-webhook`（HTTPS-only + SSRF 守卫 + 禁止重定向） |

---

## 静态媒体 (`/cdn/*`)

- `GET /cdn/uploads/:filename` — 对象存储代理（仅允许 `uploads/` 前缀；`X-Frame-Options` 豁免以支持文章内 PDF iframe 预览）。
- `backups/` 等内部对象拒绝匿名 `/cdn/*` 读取。

---

## 常见状态码

`400` 参数无效/缺少 Turnstile · `401` 未认证/内容已锁定 · `403` 禁止/人机校验失败 · `404` 不存在 · `409` slug 冲突 · `413` 文件超限 · `429` 触发速率限制 · `500` 服务异常 · `503` 认证/Turnstile Secret 未配置。
