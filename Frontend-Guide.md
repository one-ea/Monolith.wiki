# 🎨 前端指南

Monolith 前端是基于 **React 19 + Vite 8 + TypeScript + Tailwind CSS 4 + Wouter** 的 SPA，搭配 **Cloudflare Pages Functions** 提供边缘代理、安全响应头与爬虫预渲染。

---

## 目录结构

```text
client/
├── public/                 # Celestial Editorial 三柱石碑 SVG/PNG 品牌资源、_headers、_routes.json、tracker.js
├── src/
│   ├── components/         # navbar、footer、search、comments、reading-controls、
│   │                       # cookie-consent、admin-gate、turnstile-widget、status-notice、ui/
│   ├── hooks/              # use-theme、use-animate 等
│   ├── lib/
│   │   ├── api.ts          # REST 客户端（JWT 存于 localStorage monolith_token）
│   │   ├── analytics.ts    # 第一方匿名统计（monolith_vid + sendBeacon）
│   │   ├── command-palette.ts # Ctrl+K / ⌘K 命令模式纯逻辑
│   │   ├── custom-injection.ts # 外部片段安全注入引擎
│   │   ├── importers/      # WordPress / Ghost / Hexo / Hugo / Jekyll / Halo
│   │   ├── markdown-math.ts # marked 18 + highlight.js + 懒加载 KaTeX
│   │   ├── reading-mode.ts # 石碑阅读模式参数规范化
│   │   ├── site-settings.tsx # 公开设置上下文与非可执行首屏缓存
│   │   ├── social-links.ts # 社交链接安全协议校验
│   │   └── theme/          # 双轴主题引擎（classic / apple / pixel × dark / light）
│   ├── pages/              # home、post、docs、archive、about、friends、guestbook、
│   │                       # privacy、dynamic-page、not-found、admin/*
│   ├── app.tsx             # 路由入口（含按需 lazy 加载）
│   └── globals.css         # Tailwind 4 + OKLCH 双轴主题令牌
├── functions/              # Cloudflare Pages Functions（独立 tsconfig）
│   ├── api/[[path]].ts     # /api/* 同源反向代理
│   ├── cdn/[[path]].ts     # /cdn/* 媒体代理
│   ├── _markdown.ts        # 无 DOM 安全 Markdown 净化渲染
│   ├── _prerender.ts       # 爬虫正文预渲染 HTML 构建
│   ├── _middleware.ts      # 爬虫识别、Vary: User-Agent、HSTS
│   ├── _site-theme.ts      # 首屏主题 Cookie 注入
│   └── {rss.xml,sitemap.xml,robots.txt,llms.txt,llms-full.txt,indexnow-key.txt}.ts
└── test/                   # 前端与 Functions Vitest 测试套件
```

---

## 双轴主题系统（V3 定稿）

| 轴 | HTML 属性 | 取值 | 控制方 |
|----|-----------|------|--------|
| **明暗模式** | `data-mode` | `dark` / `light`（配置支持 `system`） | 站点默认 + 读者本机 `localStorage`（`monolith_reader_theme`）覆盖 |
| **设计语言** | `data-theme` | `classic` / `apple` / `pixel` | 控制台统一设定（GitHub Primer / HIG Liquid Glass / Material 3） |

- **防首屏闪烁**：`index.html` 内联脚本在 React 挂载前读取 `monolith_site_theme` Cookie（`mode|design` 格式，兼容历史格式）与 `monolith_reader_theme`，立即写入 `data-mode` / `data-theme` / `theme-color`。
- **对比度与响应式**：亮/暗三预设均须满足 WCAG AA（正文 ≥ 4.5:1），覆盖 **`375px / 768px / 1440px`** 三档视口，无横向溢出，移动端触控目标 ≥ 44px，禁用全局 `zoom`。
- **图标收敛**：业务组件统一经 `client/src/components/ui/icon.tsx` 的 `<Icon name="..." />` 调用（由 `client/test/icon-registry.test.ts` 守卫）。
- **管理后台原语**：`client/src/pages/admin/*` 统一复用 `components/ui/` 原语（`Button` / `Input` / `Textarea` / `Card` / `Badge` / `SegmentedControl` / `Dialog`）与 `status-notice.tsx` 对比度安全提示。

---

## 交互亮点

- **石碑阅读模式（Stele Mode）**：文章页按 **`R`** 键进入沉浸阅读，`Esc` 或再次按 `R` 退出；支持白昼 / 羊皮纸 / 深渊 / 系统四种纸面、衬线/无衬线字体、字号/行距/栏宽调节，持久化于 `monolith_reading_preferences`。
- **全局搜索与命令面板**：按 **`Ctrl+K` / `⌘K`** 唤起搜索弹窗；输入 `/` 可切换命令模式（跳转路由、切换亮/暗、随机文章、标签过滤）。
- **零外链评论头像**：评论头像基于昵称首字在本地渲染渐变圆形徽标，不请求 DiceBear / Gravatar。
- **隐私偏好管理**：`/privacy` 页面实时展示授权状态，提供「重置 Cookie 偏好」按钮。

---

## 独立类型检查提醒

`client/functions/` 不包含在 `client/tsconfig.json` 的 `include` 中，修改边缘代理或爬虫预渲染后务必确认根 `npm run check`（已内置 `tsc -p functions/tsconfig.json --noEmit`）通过。
