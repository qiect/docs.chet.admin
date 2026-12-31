---
description: 准备好环境，启动前后端，联调登录——跟着这篇文档把 Chet.Admin 在本地跑起来。
---

# 快速开始

## 1. 环境要求

开发前请确保已安装以下环境：

| 环境 | 版本要求 | 说明 |
| ---- | ---- | ---- |
| .NET SDK | 10.0+ | 后端运行时 |
| Node.js | 22.18+ 或 24+ | 前端运行时 |
| pnpm | 11.0+ | 前端包管理器 |
| Git | 任意版本 | 版本控制 |
| IDE（可选） | VS 2022 / Rider / VS Code | 推荐 Rider 或 VS Code |

> 后端数据库默认使用 SQLite（自动创建，无需安装），Redis 为可选项（默认关闭）。

### 1.1 安装 pnpm

```bash
npm i -g corepack
corepack enable
```

## 2. 获取代码

```bash
git clone https://github.com/qiect/Chet.Admin.git Chet.Admin
cd Chet.Admin
```

项目根目录下包含两个子项目：

```
Chet.Admin/
├── apps/admin-api/    # 后端 .NET 10 解决方案（Clean Architecture）
└── apps/admin-web/    # 前端 Vben Admin 5.7 Monorepo
```

## 3. 启动后端

### 3.1 还原依赖

```bash
cd apps/admin-api
dotnet restore
```

### 3.2 启动服务

```bash
dotnet run --project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj
```

启动成功后：

- API 服务运行在 **http://localhost:5000**（HTTPS：https://localhost:5001）
- Swagger UI：访问 **http://localhost:5000/swagger**（根路径 `/` 会自动重定向到此）
- 首次启动会自动创建 SQLite 数据库 `data/Chet.Admin.db`（位于 API 项目运行目录）并写入种子数据
- `Development` / `Testing` 环境默认写入种子数据；`Production` 默认不写入，可显式设置 `Seed__Enabled=true`

> 后端代码内置 JWT 配置，开发环境无需额外配置即可运行。

### 3.3 数据库迁移（可选）

默认情况下数据库会在启动时自动创建。如需手动管理迁移：

```bash
# 在 apps/admin-api 目录下执行
# 生成新迁移
dotnet ef migrations add MigrationName \
  --project .\src\Chet.Admin.Infrastructure\Chet.Admin.Infrastructure.csproj \
  --startup-project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj

# 更新数据库
dotnet ef database update \
  --project .\src\Chet.Admin.Infrastructure\Chet.Admin.Infrastructure.csproj \
  --startup-project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj
```

## 4. 启动前端

### 4.1 安装依赖

```bash
cd apps/admin-web
pnpm install
```

### 4.2 启动开发服务器

```bash
# 启动主应用（Ant Design Vue）
pnpm dev:antd
```

启动成功后：

- 前端运行在 **http://localhost:5666**
- Vite 开发服务器会自动把 `/api` 与 `/uploads` 请求代理到后端 `http://localhost:5000`

### 4.3 构建生产包

```bash
# 构建主应用
pnpm build:antd

# 预览构建结果
pnpm preview
```

## 5. 访问系统

### 5.1 默认账号

浏览器打开 **http://localhost:5666**，使用默认账号登录：

| 项目 | 值 |
| ---- | ---- |
| 邮箱 | `admin@example.com` |
| 密码 | `Admin@123` |

> 登录需要图形验证码（`AppSettings:Captcha:Enabled=true` 时）。首次登录如遇异常，建议按 `Ctrl+Shift+Delete` 清除浏览器 localStorage 后重试。

### 5.2 访问 API 文档

直接访问后端 Swagger UI：**http://localhost:5000/swagger**

可在 Swagger 中直接调试所有 API 接口（需先调用 `/api/v1/auth/login` 获取 Token，再点击右上角 Authorize 填入）。

## 6. 前后端联调说明

### 6.1 代理配置

前端通过 Vite 代理转发 API 请求，配置位于 `apps/admin-web/apps/web-antd/vite.config.ts`：

```ts
server: {
  proxy: {
    '/api': {
      changeOrigin: true,
      target: 'http://localhost:5000',  // 后端地址
      ws: true,
    },
    '/uploads': {
      changeOrigin: true,
      target: 'http://localhost:5000',
    },
  },
},
```

如需修改后端端口，同步更新此处的 `target`。

### 6.2 API 基础路径

前端请求基础路径由 `.env.development` 中的 `VITE_GLOB_API_URL=/api/v1` 决定，所有业务接口都以 `/api/v1` 开头。

## 7. 常见问题

### Q: 后端启动报错 "无法连接数据库"？

A: 开发环境使用 SQLite，数据库文件默认位于 `apps/admin-api/src/Chet.Admin.Api/data/Chet.Admin.db`，会在首次启动自动创建。如遇异常，删除该文件及 `-shm`、`-wal` 后缀文件后重启。

### Q: 前端登录提示 401 或 "网络错误"？

A: 检查后端是否运行在 `http://localhost:5000`、`vite.config.ts` 的代理地址是否正确、浏览器是否清除了旧 localStorage（含旧 namespace / 旧 token）。

### Q: pnpm 安装依赖失败？

A: 确认 Node.js 为 22.18+ 或 24+、pnpm 为 11+，并检查仓库根目录 `.npmrc` 与镜像源配置。

### Q: 后端日志文件在哪里？

A: API 项目运行目录下的 `logs/log-YYYYMMDD.txt`（JSON 结构化日志，按天滚动，保留 7 天）。

更多细节与微服务版本介绍见 [微服务版本](/guide/microservices) 与 [部署指南](/guide/deployment)。
