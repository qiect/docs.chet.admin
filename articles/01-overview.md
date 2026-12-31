# Chet.Admin 来了！一套 .NET 10 + Vue3 的企业级权限系统 🚀

> 《Chet.Admin 全栈实战》系列第 1 篇

---

## 前言

搭建中后台系统，你是不是也遇到过这些痛点？

- ❌ 从零搭脚手架，权限、认证、审计全要自己写
- ❌ 找的开源项目要么太重，要么功能不全
- ❌ 前后端割裂，联调踩坑无数
- ❌ 文档跟不上代码，看懂了也跑不起来

**Chet.Admin** 就是为解决这些问题而来的。

---

## 这是什么

**Chet.Admin** 是一套采用前后端分离架构的企业级 RBAC（基于角色的访问控制）权限管理系统，开箱即用。

- **后端**：.NET 10 + Clean Architecture + DDD
- **前端**：Vue 3 + Vben Admin 5.7 + Ant Design Vue
- **数据库**：SQLite（开发期）/ MySQL / PostgreSQL（生产）

整套系统覆盖了 **13 个核心功能模块**，从认证登录到文件上传，从权限管理到在线用户追踪，全部内置实现。

---

## 技术栈一览

### 后端

| 技术 | 用途 |
| ---- | ---- |
| .NET 10 + C# 14 | 框架基础 |
| EF Core 10 | ORM（SQLite 开发 / PostgreSQL 生产可选） |
| JWT | 双令牌认证 |
| Serilog | 结构化日志 |
| FluentValidation | 参数校验 |
| Mapster | 对象映射（`IMapper` 封装） |
| Redis | 缓存（支持 NoOp 降级） |
| BCrypt | 密码哈希 |
| Swagger / OpenAPI | API 文档 |

### 前端

| 技术 | 用途 |
| ---- | ---- |
| Vue 3 + TypeScript | 框架 |
| Vite 7 | 构建工具 |
| Ant Design Vue 4 | UI 组件库 |
| Pinia | 状态管理 |
| Vue Router | 动态路由权限 |
| Tailwind CSS v4 | 原子化 CSS |
| VxeTable | 表格组件 |
| pnpm + Turbo | Monorepo |

---

## 功能预览

> 📌 以下为系统界面截图：

### 登录页

![登录页](/screenshots/login.png)

### 仪表盘

![仪表盘](/screenshots/dashboard.png)

### 用户管理

![用户管理](/screenshots/user.png)

### 角色管理

![角色管理](/screenshots/role.png)

### 菜单管理

![菜单管理](/screenshots/menu.png)

### 部门管理

![部门管理](/screenshots/department.png)

### 字典管理

![字典管理](/screenshots/dictionary.png)

### 操作日志

![操作日志](/screenshots/audit-log.png)

### 通知公告

![通知公告](/screenshots/notification.png)

---

## 架构设计

### 后端：Clean Architecture + DDD

后端采用 **Clean Architecture（整洁架构）** 设计，遵循 **DDD 领域驱动设计** 思想，位于 `apps/admin-api/`，解决方案 `Chet.Admin.slnx` 按五项目组织（Api / Application / Domain / Infrastructure / Worker），依赖方向只能向内，并由 `ArchitectureTests` 强制校验。

```mermaid
graph TB
    subgraph 表示层["表示层 Chet.Admin.Api"]
        direction TB
        CTRL["Modules/*/Controllers<br/>12 个控制器"]
        MW["Middleware<br/>审计 / 日志上下文 / 在线用户 / 强制改密 / 限流"]
        FILTER["Filters<br/>ApiExceptionFilter / ValidationFilter"]
        CONFIG["Configurations<br/>JWT / CORS / Swagger / API 版本 / FluentValidation / Serilog"]
        PROGRAM["Program.cs<br/>应用入口（组合根）"]
    end

    subgraph 应用层["应用层 Chet.Admin.Application"]
        direction TB
        MODULES["Modules/{Identity,Authorization,Organization,SystemSettings,Audit,Files}<br/>Contracts / Dtos / Validators / Services"]
        ABS["Abstractions<br/>IApplicationDbContext / IUnitOfWork / IMapper / ICacheService"]
        MAP["Mappings<br/>Mapster（IMapper 封装）"]
        CFG["Configuration<br/>AppSettings 强类型配置"]
    end

    subgraph 领域层["领域层 Chet.Admin.Domain（零依赖）"]
        DOMAIN["领域实体<br/>UserEntity / RoleEntity / MenuEntity / DepartmentEntity ..."]
    end

    subgraph 基础设施层["基础设施层 Chet.Admin.Infrastructure"]
        DATA["Persistence<br/>AppDbContext / EfCoreRepository / 模块仓储 / Migrations / 种子数据"]
        CACHE["Caching<br/>RedisCacheService + NoOpCacheService"]
        LOG["Logging<br/>LogContextHelper / SensitiveDataLogFilter"]
    end

    WORKER["Chet.Admin.Worker<br/>后台任务宿主（审计日志清理）"]

    表示层 --> 应用层
    表示层 --> 基础设施层
    应用层 --> 领域层
    基础设施层 --> 应用层
    基础设施层 --> 领域层
    WORKER --> 应用层
    WORKER --> 基础设施层
```

> **核心原则**：Api 是唯一组合根；Application 只依赖 Domain（不引用 Infrastructure、Api 或 ASP.NET Core）；Domain 零外部依赖；Infrastructure 实现 Application 的端口接口。

```
apps/admin-api/
├── Chet.Admin.slnx                 # 后端唯一解决方案
├── src/
│   ├── Chet.Admin.Api/             # 表示层：Modules/*/Controllers、Middleware、Filters、Configurations
│   ├── Chet.Admin.Application/     # 应用层：Abstractions、Common、Configuration、Mappings、Modules/*
│   ├── Chet.Admin.Domain/          # 领域层：{Identity,Organization,SystemSettings,Audit,Files}
│   ├── Chet.Admin.Infrastructure/  # 基础设施层：Persistence、Caching、Logging
│   └── Chet.Admin.Worker/          # 后台任务宿主
├── tests/
│   ├── Chet.Admin.ArchitectureTests/
│   ├── Chet.Admin.UnitTests/
│   └── Chet.Admin.IntegrationTests/
├── Dockerfile
└── docker-compose.yml
```

**DI 约定**：API/Application/Infrastructure 分别暴露 `AddApplication()` / `AddInfrastructure(...)` 与 `Configure*` 扩展方法；业务服务与仓储为 Scoped，`OnlineUserService`、`CaptchaService`、`IMapper`、`AppSettings` 为 Singleton。

### 前端：Vben Admin Monorepo

前端位于 `apps/admin-web/`，基于 [Vben Admin v5.7](https://vben.pro) 框架，采用 **pnpm Monorepo** 架构，主应用为 `apps/web-antd`（Ant Design Vue），通过 `VITE_GLOB_API_URL=/api/v1` 与后端通信。

<!-- 前端 Monorepo 结构图 -->
![前端 Monorepo 结构](/screenshots/frontend-architecture.svg)

### 中间件管道

后端通过中间件管道处理请求，顺序精心设计：

```csharp
app.ConfigureExceptionHandling();          // 异常处理
app.UseLogContext();                        // 日志上下文
app.UseCors("DefaultPolicy");              // 跨域
app.UseRateLimiting();                      // 限流
app.ConfigureSwaggerUI();                   // Swagger
app.ConfigureAuthMiddleware(appSettings);   // JWT 认证（含 TokenVersion / 强制改密标记）
app.UseMiddleware<AuditLogMiddleware>();     // 操作审计
app.UseMiddleware<OnlineUserTrackingMiddleware>(); // 在线用户追踪
app.UseStaticFiles(...);                    // 静态文件（uploads）
app.MapControllers();                       // 路由映射
```

---

## 安全特性

安全是权限系统的生命线，Chet.Admin 内置了完整的安全机制：

- ✅ **JWT 双令牌**（Access Token + Refresh Token）
- ✅ **Token Rotation** 每次刷新更换 Refresh Token，防重放
- ✅ **BCrypt 密码哈希** 不可逆加密
- ✅ **登录锁定** 失败 5 次锁定 15 分钟
- ✅ **密码过期策略** 90 天强制修改
- ✅ **限流防护** 防暴力破解（可配置 IP / 接口维度）
- ✅ **操作审计日志** 中间件自动记录所有写操作
- ✅ **在线用户追踪** + 强制下线
- ✅ **验证码** 登录验证码保护

---

## 快速启动

几条命令就能跑起来：

```bash
# 后端（http://localhost:5000）
cd apps/admin-api
dotnet run --project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj

# 前端（http://localhost:5666）
cd apps/admin-web
pnpm install
pnpm dev:antd
```

打开 http://localhost:5666，用默认账号 `admin@example.com / Admin@123` 登录即可。

> 完整启动教程见下一篇 👀

---

## 开源地址

- **GitHub**：https://github.com/qiect/Chet.Admin
- **Gitee**：https://gitee.com/qiect/Chet.Admin

觉得有帮助的话，**点个 Star ⭐** 支持一下吧！你的 Star 是我持续更新的动力～

---

## 系列预告

本系列共 **20 篇**，会逐一拆解每个模块的设计与实现：

| 篇目 | 主题 |
| ---- | ---- |
| 01 | 开篇总览（本篇） |
| 02 | 快速上手 |
| 03 | 项目结构 |
| 04 | 后端分层架构 |
| 05 | JWT 认证与安全 |
| 06 | RBAC 权限模型 |
| 07-17 | 13 个功能模块逐一详解 |
| 18 | 时间时区统一方案 |
| 19 | 项目重命名指南 |
| 20 | 部署上线 |

**下篇预告**：「Chet.Admin 5 分钟启动！前后端联调保姆教程 ⚡」

---

## 互动

你目前在用什么权限系统？自研还是开源？评论区聊聊～

---

> 🔗 GitHub：https://github.com/qiect/Chet.Admin
> 🔗 Gitee：https://gitee.com/qiect/Chet.Admin
> ⭐ 觉得不错的话，点个 Star 支持一下吧！

`#ChetAdmin` `#全栈开发` `#.NET10` `#Vue3` `#开源项目` `#RBAC`
