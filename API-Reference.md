# 📡 API 参考

所有 API 运行在 Cloudflare Workers 上，基础 URL 为 Workers 部署地址。

---

## 公开 API（无需认证）

### 文章

#### `GET /api/posts`
获取所有已发布文章列表（仅返回摘要信息）。

**响应示例：**
```json
[
  {
    "id": 1,
    "slug": "hello-world",
    "title": "Hello World",
    "excerpt": "我的第一篇文章",
    "coverColor": "from-cyan-500/30 to-blue-600/30",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "tags": ["技术", "生活"],
    "pinned": false,
    "publishAt": null
  }
]
```

---

#### `GET /api/posts/:slug`
获取单篇文章完整内容（同时异步递增浏览量）。

**路径参数：**
- `slug` - 文章 URL 标识符

**响应示例：**
```json
{
  "id": 1,
  "slug": "hello-world",
  "title": "Hello World",
  "content": "# 正文内容\n...",
  "excerpt": "我的第一篇文章",
  "coverColor": "from-cyan-500/30 to-blue-600/30",
  "published": true,
  "listed": true,
  "createdAt": "2024-01-01T00:00:00.000Z",
  "updatedAt": "2024-01-01T00:00:00.000Z",
  "viewCount": 42,
  "pinned": false,
  "publishAt": null,
  "tags": ["技术"]
}
```

**错误响应：**
```json
// 404
{ "error": "文章未找到" }
```

---

#### `GET /api/search?q=关键词&limit=20`
全文搜索文章。

**查询参数：**
- `q` - 搜索关键词（必填）
- `limit` - 最大返回数量（默认 20，最大 50）

---

#### `GET /api/tags`
获取所有标签列表。

**响应示例：**
```json
[
  { "id": 1, "name": "技术" },
  { "id": 2, "name": "生活" }
]
```

---

#### `GET /api/posts/:slug/comments`
获取指定文章的已审核评论。

---

#### `POST /api/posts/:slug/comments`
提交新评论（需人工审核后才显示）。

**请求体：**
```json
{
  "authorName": "读者昵称",
  "authorEmail": "reader@example.com",
  "content": "评论内容（最多 2000 字）",
  "_hp": ""
}
```

> 💡 `_hp` 是 Honeypot 反垃圾字段，正常用户应留空，机器人填写后请求会被静默丢弃。

---

#### `GET /api/settings/public`
获取站点公开配置（不含密码等敏感信息）。

**响应示例：**
```json
{
  "site_title": "Monolith",
  "site_description": "A Premium Blog",
  "footer_text": "© 2024",
  "github_url": "https://github.com/example",
  "twitter_url": "",
  "email": "",
  "rss_enabled": "true"
}
```

---

#### `GET /api/pages`
获取已发布的独立页列表（用于导航）。

#### `GET /api/pages/:slug`
获取单个已发布独立页内容。

---

#### `GET /api/stats/traffic`
获取站点流量概览（公开接口，无需认证，供首页侧边栏展示）。

**响应示例：**
```json
{
  "totalViews": 1234,
  "chart": [
    { "date": "2026-03-28", "count": 45 },
    { "date": "2026-03-29", "count": 62 },
    ...
  ]
}
```

> `chart` 返回最近 14 天的每日访问量数据，用于前端 SparkLine 折线图渲染。

---

#### `GET /rss.xml`
RSS 2.0 订阅源（最新 20 篇文章）。

#### `GET /sitemap.xml`
动态站点地图。

#### `GET /robots.txt`
爬虫规则。


---

## 认证 API

### `POST /api/auth/login`
管理员登录，返回 JWT Token。

**请求体：**
```json
{ "password": "your_admin_password" }
```

**成功响应：**
```json
{ "token": "eyJhbGciOiJIUzI1NiJ9..." }
```

**失败响应（401）：**
```json
{ "error": "密码错误" }
```

> Token 有效期为 **7 天**，需存储在 `localStorage` 中（key: `monolith_token`）。

---

### `GET /api/auth/me`
验证当前 Token 是否有效。

**请求头：**
```
Authorization: Bearer <token>
```

**响应：**
```json
// 有效
{ "authenticated": true, "user": "admin" }

// 无效或过期
{ "authenticated": false }
```

---

## 管理 API（需要认证）

所有 `/api/admin/*` 路径均需在请求头中携带有效 JWT Token：

```
Authorization: Bearer <token>
```

未携带或 Token 无效时返回：
```json
// 401
{ "error": "未认证" }
// 或
{ "error": "认证无效或已过期" }
```

---

### 文章管理

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/admin/posts` | 获取所有文章（含草稿） |
| `POST` | `/api/admin/posts` | 创建新文章 |
| `PUT` | `/api/admin/posts/:slug` | 更新文章 |
| `DELETE` | `/api/admin/posts/:slug` | 删除文章 |

#### 创建/更新文章请求体

```json
{
  "slug": "my-post",
  "title": "文章标题",
  "content": "# Markdown 内容",
  "excerpt": "摘要（可选）",
  "coverColor": "from-cyan-500/30 to-blue-600/30",
  "published": true,
  "listed": true,
  "tags": ["标签1", "标签2"],
  "pinned": false,
  "publishAt": null
}
```

---

### 评论管理

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/admin/comments` | 获取所有评论（含待审核） |
| `POST` | `/api/admin/comments/:id/approve` | 审核通过评论 |
| `DELETE` | `/api/admin/comments/:id` | 删除评论 |

---

### 媒体管理

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/admin/upload` | 上传图片（multipart/form-data） |
| `GET` | `/api/admin/media` | 列出所有上传文件 |
| `DELETE` | `/api/admin/media/:key` | 删除指定文件 |
| `GET` | `/cdn/:key` | 通过 Worker 代理访问文件 |

---

### 站点设置

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/admin/settings` | 获取全部设置 |
| `PUT` | `/api/admin/settings` | 更新设置 |

---

### 数据备份

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/admin/backup/export` | 导出 JSON 备份 |
| `POST` | `/api/admin/backup/r2` | 备份到 R2/S3 存储 |
| `GET` | `/api/admin/backup/r2-list` | 列出备份历史 |
| `POST` | `/api/admin/backup/r2-preview` | 预览备份内容摘要 |
| `POST` | `/api/admin/backup/r2-delete` | 删除备份文件 |
| `POST` | `/api/admin/backup/restore` | 从 JSON 恢复数据 |
| `POST` | `/api/admin/backup/webdav` | 备份到 WebDAV |

---

### 统计数据

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/admin/stats` | 获取阅读统计（总浏览量 + Top 10 文章） |

---

### 独立页管理

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/admin/pages` | 获取所有独立页（含未发布） |
| `GET` | `/api/admin/pages/:slug` | 获取单个独立页 |
| `POST` | `/api/admin/pages` | 创建或更新独立页 |
| `POST` | `/api/admin/pages/delete` | 删除独立页 |

---

### 健康检查

```
GET /api/health
```

**响应：**
```json
{ "status": "ok", "timestamp": "2024-01-01T00:00:00.000Z" }
```
