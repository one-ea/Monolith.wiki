# 🚀 快速开始

## 环境要求

| 工具 | 最低版本 | 说明 |
|------|---------|------|
| Node.js | 18+ | 推荐通过 nvm 管理 |
| npm | 8+ | 包管理器 |
| Wrangler CLI | 4.x | Cloudflare 命令行工具 |
| Git | 2.x | 版本控制 |

---

## 1. 克隆项目

```bash
git clone https://github.com/one-ea/Monolith.git
cd Monolith
```

---

## 2. 安装依赖

```bash
# 安装根工作区依赖
npm install

# 安装前端依赖
cd client && npm install && cd ..

# 安装后端依赖
cd server && npm install && cd ..
```

---

## 3. 配置环境变量

### 后端环境变量（`.dev.vars`）

在 `server/` 目录下创建 `.dev.vars` 文件：

```bash
# server/.dev.vars
ADMIN_PASSWORD=your_secure_password_here
JWT_SECRET=your_random_jwt_secret_here

# 数据库选择（可选，默认为 d1）
DB_PROVIDER=d1

# 对象存储选择（可选，默认为 r2）
STORAGE_PROVIDER=r2
```

> ⚠️ **安全注意**：`.dev.vars` 已被 `.gitignore` 忽略，请勿提交到 Git。

### 前端环境变量（可选）

在 `client/` 目录下创建 `.env.local` 文件（本地开发时不需要，因为 Vite 代理已配置）：

```bash
# 仅生产构建时需要，指向 Workers 的部署 URL
VITE_API_URL=https://your-worker.your-domain.workers.dev
```

---

## 4. 初始化本地数据库（D1）

```bash
cd server

# 创建本地 D1 数据库
npx wrangler d1 create monolith-db --local

# 运行数据库迁移
npx wrangler d1 migrations apply monolith-db --local
```

---

## 5. 启动开发服务器

需要同时启动前端和后端两个服务：

### 后端（Workers Dev Server）
```bash
cd server
npm run dev
# 运行在 http://localhost:8787
```

### 前端（Vite Dev Server）
```bash
# 新开一个终端
cd client
npm run dev
# 运行在 http://localhost:5173
```

> 💡 Vite 已配置代理，所有 `/api/*` 请求会自动转发到 `localhost:8787`，无需手动配置跨域。

---

## 6. 访问项目

| 地址 | 说明 |
|------|------|
| `http://localhost:5173` | 博客前台 |
| `http://localhost:5173/admin` | 管理后台（双击 Logo 或按 Ctrl+Shift+A 触发登录） |
| `http://localhost:8787/api/health` | 后端健康检查 |

---

## 常见问题

### Q: 后端提示 "ADMIN_PASSWORD not set"
请检查 `server/.dev.vars` 文件是否存在且格式正确。

### Q: 前端 API 请求 404
请确认后端开发服务器已在 `localhost:8787` 运行。

### Q: 数据库迁移失败
先删除 `server/.wrangler/` 目录中的本地数据库文件，再重新执行迁移。

```bash
rm -rf server/.wrangler/state
cd server && npx wrangler d1 migrations apply monolith-db --local
```
