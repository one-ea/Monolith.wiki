# 🔐 安全设计

## 认证架构

Monolith 采用 **JWT（JSON Web Token）+ 单一管理员密码** 的认证模式。

```
用户输入密码
    │
    ▼
POST /api/auth/login
    │
    ├── 密码正确 → 生成 JWT（有效期 7 天）→ 存入 localStorage
    │
    └── 密码错误 → 401 Unauthorized
    
后续请求：Authorization: Bearer <token>
    │
    ▼
Workers JWT 中间件 verify()
    │
    ├── Token 有效 → 继续处理
    └── Token 无效/过期 → 401
```

---

## 双层防护机制

### 第一层：后端 API 守卫

`server/src/index.ts` 中的 JWT 中间件保护所有 `/api/admin/*` 路由：

```typescript
app.use("/api/admin/*", async (c, next) => {
  const authHeader = c.req.header("Authorization");
  if (!authHeader?.startsWith("Bearer ")) {
    return c.json({ error: "未认证" }, 401);
  }
  try {
    const payload = await verify(authHeader.slice(7), c.env.JWT_SECRET, "HS256");
    c.set("jwtPayload", payload);
    await next();
  } catch {
    return c.json({ error: "认证无效或已过期" }, 401);
  }
});
```

即使前端被绕过，未携带有效 Token 的 API 请求也会直接被后端拒绝。

---

### 第二层：前端路由守卫（ProtectedRoute）

`client/src/components/protected-route.tsx` 在路由层拦截未认证访问：

```typescript
export function ProtectedRoute({ children }) {
  const [status, setStatus] = useState("checking");
  
  useEffect(() => {
    checkAuth().then((ok) => {
      setStatus(ok ? "ok" : "denied");
      if (!ok) setLocation("/admin/login");
    });
  }, []);

  if (status === "checking") return <LoadingSpinner />;  // 不渲染任何后台内容
  if (status === "denied") return null;                  // 已重定向，阻止渲染
  return <>{children}</>;                                // 认证通过
}
```

**关键设计**：在认证结果返回之前，页面只显示加载动画，**不渲染任何后台 UI**，防止内容闪烁泄露。

---

## 管理入口（隐藏设计）

后台入口刻意隐藏，不在页面上显示明显链接：

- **触发方式 1**：双击网站 Logo
- **触发方式 2**：按键 `Ctrl + Shift + A`
- 已登录时直接跳转后台，未登录时弹出密码输入框

```typescript
// components/admin-gate.tsx
// 双击 Logo 触发，Ctrl+Shift+A 触发
```

---

## 密钥管理规范

| 密钥 | 本地开发 | 生产环境 |
|------|---------|---------|
| `ADMIN_PASSWORD` | `server/.dev.vars` | `wrangler secret put` |
| `JWT_SECRET` | `server/.dev.vars` | `wrangler secret put` |
| `TURSO_AUTH_TOKEN` | `server/.dev.vars` | `wrangler secret put` |
| `S3_SECRET_ACCESS_KEY` | `server/.dev.vars` | `wrangler secret put` |

**设置生产密钥：**
```bash
cd server
npx wrangler secret put ADMIN_PASSWORD
npx wrangler secret put JWT_SECRET
```

---

## 反垃圾评论（Honeypot）

提交评论的接口使用 Honeypot 技术过滤机器人：

```typescript
// 如果隐藏的 _hp 字段被填写（正常用户不会看到它）
if (body._hp) return c.json({ success: true }); // 静默丢弃，不报错
```

---

## Git 安全实践

- `.agents/`（AI 助手记忆库，含本地配置）已加入 `.gitignore`
- `.dev.vars`（本地密钥）已加入 `.gitignore`
- `.env`、`.env.local` 已加入 `.gitignore`
- 生产密钥**仅**通过 `wrangler secret` 管理，不存在于代码库

---

## 已知安全事件记录

### 2026-04-07：路由守卫漏洞修复

**问题描述**：未登录用户直接访问 `/admin` 路径时，由于路由级别缺少守卫，在 `checkAuth()` 异步等待期间，后台 UI 内容短暂可见。

**影响**：前台页面可见，但所有数据操作（增删改）仍受后端 JWT 保护，数据安全未受影响。

**修复方案**：新增 `ProtectedRoute` 组件，在路由层完全阻断渲染，直到认证状态确认。

**修复版本**：`dev` 分支 commit `0300a78`，已部署至生产环境。
