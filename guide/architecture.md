# 系统架构

## 1. 整体架构

Chet.Admin 采用前后端分离架构，前后端通过 RESTful API 通信：

```mermaid
flowchart TB
    User["浏览器（用户）"]

    subgraph Frontend["前端 apps/admin-web（Vue 3 + Vben Admin 5.7 + Ant Design Vue）"]
        direction LR
        F1["路由权限 Router"]
        F2["状态管理 Pinia"]
        F3["API 请求 Axios"]
        F4["视图层 Views"]
    end

    subgraph Backend["后端 apps/admin-api（.NET 10 WebAPI + Clean Architecture）"]
        direction LR
        B1["中间件管道<br/>Middleware"]
        B2["控制器层<br/>Controller"]
        B3["应用服务<br/>Application Service"]
        B4["领域模型<br/>Domain"]
        B1 --> B2 --> B3 --> B4

        subgraph Infra["基础设施层（Infrastructure）"]
            direction LR
            I1["EF Core"]
            I2["Redis 缓存"]
            I3["Serilog 日志"]
            I4["JWT / Mapster"]
        end
        B3 -.-> Infra
    end

    subgraph Storage["数据存储"]
        direction LR
        S1["SQLite /<br/>PostgreSQL"]
        S2["Redis<br/>（可选）"]
        S3["文件系统<br/>uploads"]
    end

    User -->|HTTPS| Frontend
    Frontend -->|RESTful API JSON| Backend
    Backend --> Storage
```

## 2. 后端架构

后端位于 `apps/admin-api/`，解决方案 `Chet.Admin.slnx` 按 Clean Architecture 组织：

| 层 | 项目 | 职责 |
| ---- | ---- | ---- |
| 表示层 | `src/Chet.Admin.Api` | 控制器、中间件、过滤器、DI 注册、启动配置 |
| 应用层 | `src/Chet.Admin.Application` | 用例服务、契约、DTO、验证器、Mapster 映射、数据访问端口 |
| 领域层 | `src/Chet.Admin.Domain` | 领域实体（零外部依赖） |
| 基础设施层 | `src/Chet.Admin.Infrastructure` | EF Core、仓储、缓存、日志、种子数据 |
| 后台任务 | `src/Chet.Admin.Worker` | 定时任务宿主（审计日志清理） |
| 测试层 | `tests/` | 架构测试、单元测试、集成测试 |

依赖方向：**Api → Application / Infrastructure；Application → Domain；Infrastructure → Application / Domain；Domain 不依赖任何项目**。

```mermaid
flowchart LR
    Api["Chet.Admin.Api"] --> App["Chet.Admin.Application"]
    Api --> Infra["Chet.Admin.Infrastructure"]
    Infra --> App
    Infra --> Domain["Chet.Admin.Domain"]
    App --> Domain
```

> 后端分层详解、启动流程与模块组织请参考 [后端架构](/backend/01-architecture) 与 [后端开发指南](/guide/backend)。

## 3. 前端架构

前端位于 `apps/admin-web/`，是基于 [Vben Admin v5.7](https://vben.pro) 的 pnpm Monorepo，业务开发集中在主应用 `apps/web-antd`（Ant Design Vue 技术栈）：

```
apps/admin-web/
├── apps/
│   └── web-antd/            # ★ 主应用（Ant Design Vue）
├── internal/                # 内部工具包（tailwind/tsconfig/vite-config 等）
├── packages/                # 共享包（@core / effects / locales 等）
├── scripts/                 # 构建与命令行工具
└── package.json             # 根工作区配置
```

> 业务开发主要在 `apps/web-antd` 中进行。前端目录结构、API 请求层、页面开发规范、权限控制等，请参考 [前端开发指南](/guide/frontend)。

## 4. 请求流程

前端请求统一通过 `requestClient`（封装的 Axios 实例）处理：

```mermaid
flowchart TB
    A["组件调用 API"] --> B["请求拦截器<br/>注入 Bearer Token / Accept-Language"]
    B --> C["后端 API（/api/v1/**）"]
    C --> D["响应拦截器<br/>解析 { success, data, message, statusCode }"]
    D --> E{Token 过期?}
    E -->|401| F["自动刷新 RefreshToken 并重试"]
    F --> C
    E -->|否| G{状态码}
    G -->|401/403/404/500| H["统一错误提示"]
    G -->|2xx| I["返回 data 数据"]
```

后端请求处理链路：异常处理 → 日志上下文 → CORS → 限流 → Swagger → 认证/授权 → 审计日志 → 在线用户追踪 → 静态文件（`/uploads`）→ 控制器。

## 5. 部署架构

系统支持多种部署方式：

- **单体部署**：所有功能部署在单一应用中，适合中小规模
- **容器化部署**：Docker / Docker Compose 一键部署（API + 可选 Worker/Redis，推荐）
- **前后端独立部署**：前端静态资源 + 后端 API 服务，通过反向代理（Nginx）转发

> 部署详情请参考 [部署指南](/guide/deployment)。

## 6. 默认运行端口

| 服务 | 地址 | 说明 |
| ---- | ---- | ---- |
| 后端 API | http://localhost:5000 | Swagger UI：http://localhost:5000/swagger |
| 前端（开发） | http://localhost:5666 | Vite 开发服务器，自动代理 `/api` 与 `/uploads` 到后端 |
| Redis（可选） | localhost:6379 | 默认关闭，可按需启用 |

## 7. 相关文档

- [后端架构](/backend/01-architecture) — Clean Architecture 分层详解、启动流程
- [配置管理](/backend/02-configuration) — appsettings.json 配置项
- [数据库设计](/backend/03-database) — RBAC 模型与表结构
- [前端开发指南](/guide/frontend) — 前端目录与开发规范
- [快速开始](/guide/quick-start) — 本地启动前后端
- [微服务版本](/guide/microservices) — 独立仓库的微服务模板

## 8. 延伸阅读

- [后端分层架构](/articles/04-backend-architecture) — Clean Architecture 演进与依赖反转
- [安全基石 JWT 认证](/articles/05-jwt-auth) — 双令牌机制与刷新流程
- [权限模型 RBAC 三层防护](/articles/06-rbac) — 菜单 / 按钮 / 数据权限协作
