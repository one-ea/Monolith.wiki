# 🌿 分支策略与发版流程

Monolith 采用 **`feat/* → PR → dev (自动预览) → PR → main (自动生产 + release-please)`** 双环境工作流，全仓仅允许 **Squash Merge**。

---

## 分支模型

```text
feat/* / fix/* / chore/*
        │
        ▼ PR (squash merge · 9 项必检)
       dev  ─────────▶ 自动部署隔离预览站 (dev.monolith-client.pages.dev)
        │
        ▼ PR (squash merge · 9 项必检)
      main  ─────────▶ 自动部署生产站 (monolith-client.pages.dev) + release-please
```

| 分支 | 用途 | 保护策略 |
|------|------|---------|
| **`main`** | 生产分支，唯一正式发版源 | 禁止直推、禁止强推/删除、**9 项必检**、`required_linear_history: true`、`required_conversation_resolution: true` |
| **`dev`** | 集成分支，自动部署隔离预览站 | 禁止强推/删除、**9 项必检**、`required_linear_history: false`（支持版本对齐 merge）、`required_conversation_resolution: true` |
| **`feat/*`、`fix/*`、`chore/*`** | 日常开发与修复分支 | 默认提 PR 至 `dev`，合并后自动删除远端分支 |

> Dependabot 全部 4 组依赖更新 PR 同样默认面向 **`dev`** 分支，经预览线验证后再晋升 `main`。

---

## 9 项自动化必检（`main` & `dev`）

- `Push Boundaries`（推送白/黑名单与锁文件合规）
- `Gitleaks`（全历史密钥与连接串扫描）
- `Lint`（全工作区 ESLint `--max-warnings 0`）
- `Typecheck`（`client` / `client/functions` / `server` / `packages/seo-core`）
- `Test`（Vitest 全量单测）
- `Build`（前端生产构建）
- `ESLint 安全扫描`（`eslint-plugin-security` + SARIF）
- `CodeQL (javascript-typescript)`（`security-and-quality`）
- `CodeQL (actions)`（`security-extended`）

---

## Conventional Commits 与自动化发版

提交与 PR 标题须遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)，由 **`release-please`**（`.github/workflows/release-please.yml`）接管版本号、`CHANGELOG.md`、Git Tag 与 GitHub Release（**禁止手动 `npm version` / `git tag` / `gh release create`**）：

| Type | 用途 | 版本影响 |
|------|------|---------|
| `feat` | 新功能（带 `!` 或 `BREAKING CHANGE:` 为破坏性变更） | Minor（或 Major） |
| `fix` | Bug 修复 / 安全修复 | Patch |
| `perf` | 性能优化 | Patch |
| `refactor` / `docs` / `style` / `test` / `deps` / `build` / `ci` / `chore` | 重构、文档、样式、测试、依赖与维护 | 按配置生成日志 |

> **注意**：`@monolith/seo-core` 当前保持内部独立版本（`2.7.0`），避免发版时因只改包版本而破坏 `npm ci` 锁文件一致性；`monolith`、`monolith-client`、`monolith-server` 随主线统一发版。自 **`v3.0.0`** 起项目采用 `GPL-3.0-only` 协议。

---

## 远端文件准入双条件

任何拟推送至远端的文件必须**同时满足**：
1. **可以开源**：不含任何凭据、个人隐私、私人笔记或未授权专有内容，且与 `GPL-3.0-only` 兼容。
2. **对自编译、构建、测试、安装或使用有用**：拒绝个人 AI 技能锁文件（`skills-lock.json`）、历史过程快照、非必需第三方机器人配置等。

仓库仅保留 5 个顶层目录（`.github/`、`client/`、`packages/`、`scripts/`、`server/`），合并前务必运行 `npm run check:boundaries`。

---

## 延伸阅读

- [部署指南](Deployment) — 双环境 `Cloudflare Deploy` 与本机应急命令
- [安全设计](Security) — 认证、SSRF、隐私与扫描防线
- [CONTRIBUTING.md](https://github.com/one-ea/Monolith/blob/main/CONTRIBUTING.md) — 完整贡献与自查清单
