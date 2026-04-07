# ⚙️ 后端开发指南

## Hono 框架基础

Monolith 后端使用 [Hono](https://hono.dev/)，一个专为边缘计算优化的轻量 Web 框架。所有路由定义在 `server/src/index.ts`。

---

## 路由结构

```typescript
const app = new Hono<{ Bindings: Bindings; Variables: Variables }>();

// 全局中间件
app.use("*", cors(...));
app.use("*", injectStorage);

// 公开路由
app.get("/api/posts", handler);

// JWT 认证中间件（保护所有 admin 路由）
app.use("/api/admin/*", jwtMiddleware);

// 管理路由
app.get("/api/admin/posts", handler);
```

---

## 新增 API 端点

### 公开端点

```typescript
// 在 index.ts 中添加
app.get("/api/my-endpoint", async (c) => {
  const db = c.get("db");           // 获取数据库实例
  const data = await db.someMethod();
  return c.json(data);
});
```

### 管理端点（需认证）

```typescript
// 路径以 /api/admin/ 开头，自动受 JWT 中间件保护
app.post("/api/admin/my-endpoint", async (c) => {
  const db = c.get("db");
  const body = await c.req.json<{ field: string }>();
  await db.doSomething(body.field);
  return c.json({ success: true });
});
```

---

## 扩展数据库接口

### 1. 在 `interfaces.ts` 添加方法签名

```typescript
export interface IDatabase {
  // 添加新方法
  myNewMethod(param: string): Promise<SomeType>;
}
```

### 2. 在所有适配器中实现

```typescript
// storage/db/d1.ts
async myNewMethod(param: string): Promise<SomeType> {
  const result = await this.db.prepare(
    "SELECT * FROM table WHERE field = ?"
  ).bind(param).first();
  return result as SomeType;
}
```

需要在 `d1.ts`、`turso.ts`、`postgres.ts` 三个文件中同时实现。

---

## 数据库 Schema

### D1 / Turso Schema（`server/src/db/schema.ts`）

使用 Drizzle ORM 定义：

```typescript
export const posts = sqliteTable("posts", {
  id: integer("id").primaryKey({ autoIncrement: true }),
  slug: text("slug").notNull().unique(),
  title: text("title").notNull(),
  content: text("content").notNull(),
  published: integer("published", { mode: "boolean" }).default(false),
  viewCount: integer("view_count").default(0),
  createdAt: text("created_at").default(sql`CURRENT_TIMESTAMP`),
  // ...
});
```

### 添加迁移

```bash
# 1. 修改 schema.ts
# 2. 生成迁移文件
cd server
npx drizzle-kit generate

# 3. 应用到本地数据库
npx wrangler d1 migrations apply monolith-db --local

# 4. 应用到生产数据库
npx wrangler d1 migrations apply monolith-db --remote
```

---

## 环境变量访问

```typescript
// 通过 Hono Context 访问 Cloudflare Bindings
app.get("/api/example", async (c) => {
  const adminPassword = c.env.ADMIN_PASSWORD;  // Secret
  const blogName = c.env.BLOG_NAME;            // Var
  const d1Database = c.env.DB;                 // D1 binding
  const r2Bucket = c.env.BUCKET;              // R2 binding
});
```

---

## 错误处理规范

```typescript
// 统一错误响应格式
return c.json({ error: "错误描述" }, 状态码);

// 常用状态码
// 400 - 请求参数错误
// 401 - 未认证
// 404 - 资源未找到
// 500 - 服务器内部错误
```

---

## 本地测试

```bash
cd server
npm run dev
# Workers 运行在 http://localhost:8787

# 测试健康检查
curl http://localhost:8787/api/health

# 测试登录
curl -X POST http://localhost:8787/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"password":"your_password"}'
```
