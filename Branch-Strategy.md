# 🔀 分支策略

## 分支结构

```
master ──────────────────────────────→  【生产环境】monolith-client.pages.dev
  ↑ 合并（PR）
main ────────────────────────────────→  【预览线】main.monolith-client.pages.dev
  ↑ 合并（PR）
dev ─────────────────────────────────→  【开发预览】dev.monolith-client.pages.dev
  ↑ 日常开发 & 功能开发
```

---

## 日常开发流程

```bash
# 1. 确认在 dev 分支
git checkout dev

# 2. 开发、修改代码
# ...

# 3. 提交
git add .
git commit -m "feat: 新功能描述"

# 4. 推送到远程（git push.default=current，自动推到 origin/dev）
git push

# 5. 测试预览：https://dev.monolith-client.pages.dev

# 6. 测试通过后，在 GitHub 发起 PR：dev → master
# 合并后生产自动更新
```

---

## 分支保护规则

`master` 分支已开启以下保护：

| 规则 | 状态 |
|------|------|
| 禁止强制推送（`git push -f`） | ✅ 开启 |
| 禁止直接删除 master 分支 | ✅ 开启 |
| 修改须通过 PR 合并 | ✅ 开启 |
| 旧 Review 自动失效 | ✅ 开启 |

---

## Commit 规范

遵循 Conventional Commits 规范：

| 类型 | 说明 | 示例 |
|------|------|------|
| `feat` | 新功能 | `feat: add comment system` |
| `fix` | Bug 修复 | `fix: resolve auth redirect loop` |
| `fix(security)` | 安全修复 | `fix(security): add ProtectedRoute guard` |
| `refactor` | 重构 | `refactor: migrate to adapter pattern` |
| `chore` | 杂项维护 | `chore: update .gitignore` |
| `docs` | 文档 | `docs: add API reference` |
| `style` | 样式调整 | `style: improve navbar spacing` |
| `perf` | 性能优化 | `perf: lazy load admin pages` |

---

## 紧急修复流程（Hotfix）

```bash
# 从 master 创建 hotfix 分支
git checkout master
git pull
git checkout -b hotfix/fix-critical-bug

# 修复、提交
git commit -m "fix(security): 修复描述"

# 部署到生产修复
cd client && npm run build
npx wrangler pages deploy dist --project-name monolith-client --branch=master

# 然后合并回 dev（保持同步）
git checkout dev
git merge hotfix/fix-critical-bug
git push
```

---

## Git 配置

```bash
# push.default 已设置为 current，在任意分支 git push 只推当前分支
git config push.default current
```
