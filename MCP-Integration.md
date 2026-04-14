# 🤖 MCP 智能体集成

Monolith 博客系统附带配套的自动化管理工具集：**[Monolith-MCP](https://github.com/one-ea/Monolith-MCP)**。

基于 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 规范，Monolith-MCP 允许您在支持 MCP 的主流 AI 平台和代码编辑器中（如 Cursor, Windsurf, Claude Desktop, Antigravity）通过自然语言来管理或配置博客系统。

---

## ⚡ 核心能力

您可以要求 AI 助手为您完成以下任务：
- **文章写作与管理**：自动根据 Markdown 大纲撰写文章推送到后台、撤回文章、删除旧草稿、生成 SEO 友好的摘要。
- **配置打理**：无需登录后台即可随心切换博客名称和描述，甚至通过对话将 Google Analytics 的追踪脚本顺畅地注入到 `<head>` 中。
- **媒体托管**：将本地的精美图片喂给 AI 助手，它会自动切片上传至兼容 S3/R2 的后端。
- **灾备恢复**：可指示 AI 一键拉群全库 JSON 备份至云端对象存储，甚至直接从云端快照恢复全站。

## 📦 接入指南

本工具集已从主仓库解耦，可快速拉取并在您的工作区中使用：

**1. 编辑您所在编辑器/桌面的 MCP 配置文件：**

```json
{
  "mcpServers": {
    "monolith": {
      "command": "npx",
      "args": ["-y", "monolith-mcp"],
      "env": {
        "MONOLITH_API_URL": "https://your-blog-domain.workers.dev",
        "MONOLITH_PASSWORD": "your_admin_password_here"
      }
    }
  }
}
```

**2. 必填环境变量说明**

* `MONOLITH_API_URL`: 您的 Monolith API 根地址 (Worker/Pages 路由路径)，不带尾部斜杠。
* `MONOLITH_PASSWORD`: 系统后台的高权限管理密码。

> **⚠️ 提示：** 密码等效于最高管理员控制权，当您配置至远程或共享容器中时，请注意采用加密或者安全的环境变量机制进行保管。

---

## 🛠️ 工具全景概览

Monolith MCP 为您的 AI 管家装备了多达 30 种底层指令：

### 📝 稿件与内容 (Posts & Pages)
- `list_posts` / `get_post`：列举大纲与获取全文
- `create_post` / `update_post` / `delete_post` / `batch_posts`：完整的 CRUD
- `list_post_versions`：调取稿件历史变更
- `search_posts`：执行系统原生检索
- `list_pages` / `get_page` / `upsert_page` / `delete_page`：多页面体系管理

### 🧩 媒体库 (Media)
- `list_media` / `upload_media` / `delete_media`：处理配图、壁纸对象

### 📊 运营与统计 (Analytics)
- `get_dashboard_stats` / `get_analytics` / `get_traffic`：提取访问报表与受众分析

### 💬 互动管理 (Comments)
- `list_comments` / `approve_comment` / `delete_comment`：审核或清理访客留言

### ⚙️ 后台干预 (Settings & System)
- `get_settings` / `update_settings`：全系配置项管理

### 🏷️ 知识归类 (Taxonomy)
- `list_tags` / `list_categories` / `get_series`：一览文章聚合脉络

### 💾 快照与云备份 (Database back-up)
- `export_backup` / `backup_to_r2` / `list_r2_backups` / `restore_backup`：灾难级管理命令（在执行恢复时会自动弹窗风险提示）。

有了这些，您的 Monolith 不再仅仅是一个静态站点后台，而是一个能与智能体实时耳语的边缘自动化矩阵。
