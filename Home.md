# Monolith 博客系统文档

> 一套基于 Cloudflare 边缘网络构建的现代化无服务器博客系统，前后端完全解耦，支持多种数据库与对象存储后端，内置暗色/亮色双主题切换。

---

## 📚 文档目录

| 文档 | 描述 |
|------|------|
| [🏗️ 架构概览](Architecture) | 系统整体架构、技术栈与设计理念 |
| [🚀 快速开始](Quick-Start) | 本地开发环境搭建与运行 |
| [🎨 前端开发指南](Frontend-Guide) | React SPA 结构、路由、组件库、主题系统 |
| [⚙️ 后端开发指南](Backend-Guide) | Hono Workers API 设计与实现 |
| [🗄️ 存储适配器](Storage-Adapters) | 数据库与对象存储的切换与配置 |
| [🔐 安全设计](Security) | 认证机制、路由守卫与安全实践 |
| [📡 API 参考](API-Reference) | 所有 REST API 端点文档 |
| [☁️ 部署指南](Deployment) | Cloudflare Pages + Workers 部署流程 |
| [🔀 分支策略](Branch-Strategy) | Git 工作流与分支管理规范 |
| [🛠️ 功能特性](Features) | 系统全部功能一览（含 V1.3 更新） |

---

## 🌐 在线地址

- **生产环境**：[monolith-client.pages.dev](https://monolith-client.pages.dev)
- **GitHub 仓库**：[github.com/one-ea/Monolith](https://github.com/one-ea/Monolith)

---

## ⚡ 技术栈速览

```
前端：Vite 6 + React 19 + TypeScript + Wouter + Lucide Icons
后端：Hono 4 + Cloudflare Workers + TypeScript
数据库：Cloudflare D1 / Turso / PostgreSQL（适配器模式可切换）
存储：Cloudflare R2 / AWS S3 兼容（适配器模式可切换）
部署：Cloudflare Pages（前端）+ Cloudflare Workers（后端）
主题：CSS 变量驱动双主题（暗色 / 亮色 / 跟随系统）
```

---

## 📝 最新更新 (V1.3)

- 🌗 **双主题系统**：暗色 / 亮色 / 跟随系统，三态切换，代码高亮自适应
- 🧩 **自定义代码注入**：后台可注入广告、统计等第三方脚本
- 🔄 **Halo 博客迁移**：一键导入 + 外链图片自动本地化
- 🎨 导航栏布局优化，移动端搜索/主题切换图标
