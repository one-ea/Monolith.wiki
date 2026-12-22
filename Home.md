# Monolith Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/one-ea/Monolith/main/client/public/monolith-logo.svg" width="80" alt="Monolith logo" />
</p>

> 运行在 Cloudflare 边缘网络的全栈博客系统 — React 19 · Hono 5 · D1 / R2 · Stone Stele Reading Mode

[![Pages](https://img.shields.io/badge/Cloudflare-Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://monolith-client.pages.dev)
[![Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-0969da?style=flat-square)](https://github.com/one-ea/Monolith/blob/main/LICENSE)

**在线演示**：[monolith-client.pages.dev](https://monolith-client.pages.dev) · **源码仓库**：[one-ea/Monolith](https://github.com/one-ea/Monolith) · **社区讨论**：[Discussions](https://github.com/one-ea/Monolith/discussions)

---

## 我是新人，从哪里开始？

| 你的目标 | 推荐阅读路径 |
|---------|-------------|
| **本地 5 分钟跑起来** | [快速开始](Quick-Start) → [部署指南](Deployment) |
| **理解系统架构与选型** | [架构概览](Architecture) → [存储适配器](Storage-Adapters) |
| **二开页面、接口或核心库** | [前端指南](Frontend-Guide) · [后端指南](Backend-Guide) → [API 参考](API-Reference) |
| **配置主题、安全与 SEO** | [控制台配置](Console-Settings) — 主题、Turnstile、访问锁、注入、SEO 全在后台 |
| **了解安全边界与参与协作** | [安全设计](Security) → [分支策略](Branch-Strategy) → [CONTRIBUTING.md](https://github.com/one-ea/Monolith/blob/main/CONTRIBUTING.md) |

---

## 文档目录

### 入门
- [快速开始](Quick-Start) — Node 22、`npm ci`、`.dev.vars` 与本地 D1 初始化
- [部署指南](Deployment) — GitHub Actions 双环境自动发布 + 本机 CLI 部署 + 回滚与排错

### 架构
- [架构概览](Architecture) — 边缘拓扑、5 个顶层目录与核心工程决策
- [存储适配器](Storage-Adapters) — D1 / Turso / PostgreSQL · R2 / S3 / imgbed 切换指南

### 开发
- [前端指南](Frontend-Guide) — React 19 + Vite 8 + 双轴主题系统 + Pages Functions 预渲染
- [后端指南](Backend-Guide) — Hono 5 Workers、显式 SQL 迁移、SSRF 守卫与跨请求隔离红线
- [API 参考](API-Reference) — 公开、解锁、评论、管理端、AI（`llms.txt`）与媒体端点总览

### 运维与协作
- [控制台配置](Console-Settings) — 全部行为配置面、设置键与 Secret 边界
- [安全设计](Security) — 认证、访问锁、SSRF、隐私边界与 9 项自动化必检
- [分支策略](Branch-Strategy) — `feat/* → dev → main` 双环境工作流、`release-please` 与 GPL-3.0 贡献协议

---

## V3 核心速览

- **边缘原生**：Cloudflare Workers + Pages（300+ PoPs），零冷启动、同源 `/api/*` `/cdn/*` 代理
- **存储可替换**：**Cloudflare D1** 为一等公民（新功能主路径）；Turso / PostgreSQL 保持接口与 Schema 维护同步；对象存储支持 R2 / S3 兼容 / imgbed
- **沉浸阅读**：`data-mode`（亮/暗，读者可独立切换）× `data-theme`（`classic` / `apple` / `pixel`），按 **`R`** 进入石碑模式，按 **`Ctrl+K` / `⌘K`** 唤起全局检索与命令面板
- **SEO / GEO**：爬虫正文预渲染（`Vary: User-Agent`）、全文 RSS、`sitemap.xml`、`robots.txt`、`llms.txt`、`@monolith/seo-core`（独立内部版本 `2.7.0`）
- **开源协议**：自 **`v3.0.0`** 起采用 **GNU GPL-3.0（`GPL-3.0-only`）**；`v2.13.0` 及之前版本沿用原始 MIT 协议

> **单一事实来源**：Wiki 内容同步自 V3 代码基线；若与代码存在细微差异，请始终以仓库 [`main` 分支](https://github.com/one-ea/Monolith/tree/main) 源码为准。
