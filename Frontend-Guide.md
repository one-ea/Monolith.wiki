# 🎨 前端开发指南

## 技术概览

前端基于 **Vite + React + TypeScript** 构建，使用 **Wouter** 替代 React Router（更轻量），样式采用纯 CSS 变量 + 暗黑模式。

---

## 路由结构

所有路由在 `client/src/app.tsx` 中定义：

```tsx
// 公开路由
/              → HomePage       (首页)
/posts/:slug   → PostPage       (文章详情)
/archive       → ArchivePage    (归档)
/about         → AboutPage      (关于)
/page/:slug    → DynamicPage    (独立页)

// 认证路由（需登录）
/admin/login   → AdminLogin     (登录页，无守卫)
/admin         → AdminDashboard (仪表盘，受 ProtectedRoute 保护)
/admin/editor/:slug? → AdminEditor
/admin/settings      → AdminSettings
/admin/backup        → AdminBackup
/admin/pages         → AdminPages
/admin/comments      → AdminComments
/admin/media         → AdminMedia
```

---

## API 客户端

所有与后端的通信都通过 `client/src/lib/api.ts` 封装：

```typescript
// 获取文章列表
const posts = await fetchPosts();

// 获取单篇文章
const post = await fetchPost("my-slug");

// 登录
await login("password");

// 检查认证状态
const isAuthed = await checkAuth(); // 返回 boolean

// 退出
clearToken();
```

### Token 管理
- Token 存储在 `localStorage`，key 为 `monolith_token`
- 所有需要认证的请求自动附加 `Authorization: Bearer <token>` 头
- Token 过期（7天）后，`checkAuth()` 返回 `false`，自动重定向登录页

---

## 设计系统

### 颜色体系（Slate & Cyan）

CSS 变量定义在 `client/src/globals.css`：

```css
:root {
  --background: ...;
  --foreground: ...;
  --card: ...;
  --border: ...;
  --muted-foreground: ...;
  /* 强调色 */
  --primary: cyan-500;
}
```

### 文章封面色（coverColor）

文章封面色使用 Tailwind 渐变类名字符串，存储在数据库中：

```
from-cyan-500/30 to-blue-600/30      # 青蓝渐变
from-violet-500/30 to-purple-600/30  # 紫色渐变
from-emerald-500/30 to-teal-600/30   # 翠绿渐变
from-rose-500/30 to-pink-600/30      # 玫瑰渐变
from-amber-500/30 to-orange-600/30   # 琥珀渐变
```

---

## 管理员入口触发方式

`AdminGate` 组件监听以下事件触发登录弹窗：

```typescript
// 在 Navbar 组件中绑定
onDoubleClick={openAdminGate}    // 双击 Logo

// 全局键盘监听
Ctrl + Shift + A → 触发登录弹窗
```

---

## 新增页面步骤

1. 在 `client/src/pages/` 创建新文件（如 `my-page.tsx`）
2. 在 `client/src/app.tsx` 中添加路由：
   ```tsx
   <Route path="/my-path" component={MyPage} />
   ```
3. 如果是后台页面，用 `ProtectedRoute` 包裹：
   ```tsx
   <Route path="/admin/my-page">
     <ProtectedRoute><MyAdminPage /></ProtectedRoute>
   </Route>
   ```

---

## 新增 API 调用步骤

1. 在 `client/src/lib/api.ts` 中添加函数：
   ```typescript
   export async function fetchSomething(): Promise<Something[]> {
     const res = await fetch(`${API_BASE}/api/something`, {
       headers: authHeaders(), // 需要认证的接口加这个
     });
     if (!res.ok) throw new Error("获取失败");
     return res.json();
   }
   ```

2. 在组件中调用：
   ```typescript
   const [data, setData] = useState([]);
   useEffect(() => {
     fetchSomething().then(setData);
   }, []);
   ```
