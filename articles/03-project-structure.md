# Chet.Admin 项目结构全解析：前后端目录一图看懂 🗂️

> 《Chet.Admin 全栈实战》系列第 3 篇

---

## 前言

拿到一个项目，第一件事往往不是看代码，而是先搞清楚：**哪个目录是后端？哪个目录是前端？业务代码写在哪？配置在哪里？**

这篇文章带你把 Chet.Admin 的目录结构彻底理清：

- 根目录下 `apps/admin-api` 与 `apps/admin-web` 分别是什么？
- 后端 Clean Architecture 五个项目各自负责什么？
- 前端 Vben Admin Monorepo 中 `apps/`、`packages/`、`internal/` 都是啥？
- 新增模块时文件应该放在哪里？

---

## 一、整体目录结构

Chet.Admin 是**前后端分离**的项目，根目录下两个独立工程，外加文档、工具与部署说明：

```
Chet.Admin/
├── apps/
│   ├── admin-api/       # 🟢 后端工程（.NET 10 解决方案）
│   └── admin-web/       # 🔵 前端工程（Vue 3 + Vben Admin 5.7 Monorepo）
├── docs/                # 📚 项目文档与系列文章
├── tools/               # 🛠 重命名工具、布局脚本、联调冒烟脚本
├── deploy/              # 🚀 部署边界说明
├── .github/             # 🔁 CI 流水线
└── README.md
```

**前后端完全独立**：

- 可以用不同 IDE 打开（Rider/VS 打开后端，VS Code 打开前端）
- 可以独立构建、独立部署
- 通过 HTTP JSON API 通信（统一 `/api/v1` 前缀与 `ApiResponse` 响应）

---

## 二、后端目录结构（`apps/admin-api`）

### 整体概览

后端采用 **Clean Architecture + DDD** 设计，解决方案 `Chet.Admin.slnx` 划分为五个项目 + 三个测试项目：

```
apps/admin-api/
├── src/
│   ├── Chet.Admin.Api/              # 1️⃣ 表示层（Web API，组合根）
│   ├── Chet.Admin.Application/      # 2️⃣ 应用层（用例、DTO、验证器、端口、映射）
│   ├── Chet.Admin.Domain/           # 3️⃣ 领域层（实体，零外部依赖）
│   ├── Chet.Admin.Infrastructure/   # 4️⃣ 基础设施层（EF Core、缓存、日志、种子）
│   └── Chet.Admin.Worker/           # 5️⃣ 后台任务宿主（定时审计清理）
├── tests/
│   ├── Chet.Admin.ArchitectureTests/
│   ├── Chet.Admin.UnitTests/
│   └── Chet.Admin.IntegrationTests/
├── Chet.Admin.slnx                  # 解决方案文件
├── Directory.Build.props            # 公共编译属性（警告即错误等）
├── Directory.Packages.props         # 中央包版本管理
├── global.json                      # SDK 版本锁定
├── Dockerfile
└── docker-compose.yml
```

> 💡 用 Visual Studio / Rider 打开 `apps/admin-api/Chet.Admin.slnx` 即可加载整个解决方案。

### 分层依赖方向

```mermaid
flowchart TB
    API["Chet.Admin.Api<br/>表示层（组合根）"]
    App["Chet.Admin.Application<br/>应用层（用例 + 端口）"]
    Domain["Chet.Admin.Domain<br/>领域层（实体，零依赖）"]
    Infra["Chet.Admin.Infrastructure<br/>基础设施层（实现端口）"]
    Worker["Chet.Admin.Worker<br/>后台任务"]

    API -->|引用| App
    API -->|引用| Infra
    Infra -->|实现端口| App
    Infra -->|引用| Domain
    App -->|引用| Domain
    Worker -->|引用| App
    Worker -->|引用| Infra
```

**核心原则**：依赖方向向内；`Domain` 零依赖，`Application` 不引用 `Infrastructure`、`Api` 或 ASP.NET Core，`Api` 是唯一组合根。这些约束由 `Chet.Admin.ArchitectureTests` 校验。

---

### 1️⃣ 表示层：Chet.Admin.Api

```
Chet.Admin.Api/
├── Modules/                       # 按业务模块组织的控制器
│   ├── Identity/Controllers/      # AuthController / UsersController / OnlineUsersController
│   ├── Authorization/Controllers/ # RolesController / MenusController
│   ├── Organization/Controllers/  # DepartmentsController
│   ├── SystemSettings/Controllers/# DictionariesController / DashboardController / NotificationsController
│   ├── Audit/Controllers/         # AuditLogsController
│   └── Files/Controllers/         # FilesController
├── Controllers/HealthController.cs
├── Middleware/                    # 审计 / 日志上下文 / 在线用户 / 强制改密 / 限流
├── Filters/                       # ApiExceptionFilter、ValidationFilter
├── Configurations/                # JWT / CORS / Swagger / API 版本 / FluentValidation / Serilog / 异常处理
├── Authorization/                 # 权限策略提供器、当前用户访问器
├── Responses/                     # ApiResponse / PaginatedResponse / ValidationErrorResponse
├── Converters/                    # UtcDateTimeJsonConverter
├── Program.cs                     # 应用入口
└── appsettings.json
```

**职责**：

- 接收 HTTP 请求，经中间件管道处理后路由到控制器
- 通过 `[RequirePermission]` 声明接口权限、`[Authorize]` 要求认证
- 统一用 `ApiResponse` 包装响应，**不包含业务逻辑**

---

### 2️⃣ 应用层：Chet.Admin.Application

```
Chet.Admin.Application/
├── Abstractions/                  # IApplicationDbContext / IUnitOfWork / IMapper / ICacheService / ICurrentUser / IRepository
├── Common/                        # 分页模型、业务异常、CacheKeys
├── Configuration/                 # AppSettings 强类型配置
├── Mappings/                      # Mapster 映射配置与 MapsterObjectMapper
├── Modules/
│   ├── Identity/{Contracts,Dtos,Validators,Services}/
│   ├── Authorization/{Contracts,Dtos,Validators,Services}/
│   ├── Organization/{Contracts,Dtos,Validators,Services}/
│   ├── SystemSettings/{Contracts,Dtos,Validators,Services}/
│   ├── Audit/{Contracts,Dtos,Services}/
│   └── Files/{Contracts,Dtos,Services}/
└── DependencyInjection.cs         # AddApplication
```

**职责**：

- 用例服务（`AuthService`、`UserService`、`RoleService`、`MenuService`、`DepartmentService`、`DictionaryService`、`DashboardService`、`NotificationService`、`AuditLogService`、`FileService` 等）
- DTO 与 FluentValidation 验证器
- 通过端口接口（`IUnitOfWork`、`IApplicationDbContext`、`ICacheService`）访问基础设施，不直接依赖 EF Core 具体实现或其他模块的 DbSet

---

### 3️⃣ 领域层：Chet.Admin.Domain

```
Chet.Admin.Domain/
├── Identity/          # UserEntity / RoleEntity / MenuEntity / UserRoleEntity / RoleMenuEntity / RoleDataScopeDeptEntity
├── Organization/      # DepartmentEntity
├── SystemSettings/    # DictionaryEntity / NotificationEntity / NotificationRecipientEntity
├── Audit/             # AuditLogEntity
├── Files/             # FileEntity
└── BaseEntity.cs      # Id / CreatedAt / UpdatedAt
```

最内层，**不依赖任何其他项目**，不引用 EF Core、Redis、HTTP 或日志实现。

---

### 4️⃣ 基础设施层：Chet.Admin.Infrastructure

```
Chet.Admin.Infrastructure/
├── Persistence/
│   ├── AppDbContext.cs            # EF Core 上下文（DbSet + 实体配置）
│   ├── EfCoreRepository.cs        # 泛型仓储实现
│   ├── UnitOfWork.cs              # 工作单元实现
│   ├── DatabaseInitializationExtensions.cs  # 迁移 + 种子数据
│   ├── Migrations/                # EF Core 迁移历史
│   └── {Identity,Organization,SystemSettings,Audit,Files}/
├── Caching/                       # RedisCacheService / NoOpCacheService
├── Logging/                       # LogContextHelper / SensitiveDataLogFilter
└── DependencyInjection.cs         # AddInfrastructure
```

**职责**：EF Core 持久化、仓储与工作单元、缓存（Redis/NoOp 降级）、日志辅助、种子数据；实现 Application 定义的端口。

---

### 5️⃣ 后台任务：Chet.Admin.Worker

独立宿主，通过引用 Application 与 Infrastructure 复用业务服务，默认执行审计日志定时清理（可通过环境变量 `Worker__AuditCleanup__Enabled` 开关）。

---

### 6️⃣ 测试层

```
tests/
├── Chet.Admin.ArchitectureTests/   # 分层依赖约束校验
├── Chet.Admin.UnitTests/           # 按模块组织的单元测试（xUnit + Moq）
└── Chet.Admin.IntegrationTests/    # 隔离 SQLite + WebApplicationFactory 集成测试
```

---

## 三、前端目录结构（`apps/admin-web`，Vben Admin Monorepo）

### 整体概览

```
apps/admin-web/
├── apps/
│   └── web-antd/                  # ★ 主应用（Ant Design Vue）
├── internal/                      # 内部工具包（不发布）
│   ├── lint-configs/              # ESLint / Oxlint / Stylelint / Commitlint
│   ├── node-utils/                # Node 工具函数（vsh CLI）
│   ├── tailwind-config/           # Tailwind CSS v4 预设
│   ├── tsconfig/                  # TS 配置分层
│   └── vite-config/               # Vite 构建配置封装
├── packages/                      # 可复用包
│   ├── @core/                     # 核心包（base/composables/preferences/ui-kit）
│   ├── effects/                   # 效果包（access/common-ui/hooks/layouts/plugins/request）
│   └── icons/locales/preferences/stores/styles/types/utils/constants
├── scripts/                       # 构建与命令行工具
├── package.json
├── pnpm-workspace.yaml
└── turbo.json
```

**职责划分**：

- `apps/`：可部署的应用入口，业务开发集中在 `apps/web-antd`
- `internal/`：工程配置与构建工具，仅内部使用
- `packages/`：跨应用共享的框架能力与业务无关组件（通过 `workspace:*` 引用）

### 主应用 `apps/web-antd/src/`

```
apps/web-antd/src/
├── api/                     # API 请求层
│   ├── core/                # 核心接口（auth/menu/user）
│   ├── system/              # 业务模块接口（用户/角色/菜单/部门/字典/通知/审计/文件/在线用户/仪表盘）
│   ├── index.ts
│   └── request.ts           # Axios 实例 + 拦截器
├── adapter/                 # 组件适配器（form / vxe-table）
├── composables/             # 组合式函数（useDict 等）
├── layouts/                 # 布局（basic / auth + notification-bell）
├── locales/                 # 国际化（zh-CN / en-US）
├── router/                  # 路由（guard / access / 动态路由）
├── store/                   # Pinia 状态（auth）
├── views/                   # 页面
│   ├── _core/               # 内置页面（登录/个人中心/异常页）
│   ├── dashboard/           # 仪表盘
│   └── system/              # 系统管理（用户/角色/菜单/部门/字典/通知/审计/文件/在线用户）
├── app.vue
├── bootstrap.ts
└── main.ts
```

---

## 四、关键文件速查表

| 作用 | 路径 |
| ---- | ---- |
| 后端解决方案 | `apps/admin-api/Chet.Admin.slnx` |
| 后端启动入口 | `apps/admin-api/src/Chet.Admin.Api/Program.cs` |
| 后端配置 | `apps/admin-api/src/Chet.Admin.Api/appsettings.json` |
| 数据库上下文 | `apps/admin-api/src/Chet.Admin.Infrastructure/Persistence/AppDbContext.cs` |
| 后端业务服务 | `apps/admin-api/src/Chet.Admin.Application/Modules/<Module>/Services/` |
| 后端控制器 | `apps/admin-api/src/Chet.Admin.Api/Modules/<Module>/Controllers/` |
| 后端容器编排 | `apps/admin-api/docker-compose.yml` |
| 前端主应用入口 | `apps/admin-web/apps/web-antd/src/main.ts` |
| 前端路由配置 | `apps/admin-web/apps/web-antd/src/router/` |
| 前端状态管理 | `apps/admin-web/apps/web-antd/src/store/auth.ts` |
| 前端 API 封装 | `apps/admin-web/apps/web-antd/src/api/request.ts` |
| 前端业务页面 | `apps/admin-web/apps/web-antd/src/views/system/` |
| 前端 Vite 配置 | `apps/admin-web/apps/web-antd/vite.config.ts`（代理 `/api` 与 `/uploads` 到 `localhost:5000`） |
| 前端环境变量 | `apps/admin-web/apps/web-antd/.env.development` |
| 重命名工具 | `tools/chet-rename/` |
| 联调冒烟脚本 | `tools/verify-stack.ps1` |

---

## 五、新增模块目录约定

### 后端

```
1. apps/admin-api/src/Chet.Admin.Domain/Article/ArticleEntity.cs
2. apps/admin-api/src/Chet.Admin.Application/Modules/Article/
   ├── Contracts/IArticleService.cs
   ├── Dtos/ArticleDto.cs
   ├── Validators/ArticleCreateDtoValidator.cs
   └── Services/ArticleService.cs
3. apps/admin-api/src/Chet.Admin.Infrastructure/Persistence/Article/
   ├── ArticleConfig.cs
   └── ArticleRepository.cs
4. apps/admin-api/src/Chet.Admin.Api/Modules/Article/Controllers/ArticlesController.cs
5. apps/admin-api/tests/Chet.Admin.UnitTests/Modules/Article/
6. apps/admin-api/tests/Chet.Admin.IntegrationTests/Modules/Article/
```

### 前端

```
1. apps/admin-web/apps/web-antd/src/api/system/article.ts
2. apps/admin-web/apps/web-antd/src/views/system/article/index.vue
3. 路由通常由后端菜单动态返回；如需静态路由可添加
   apps/admin-web/apps/web-antd/src/router/routes/modules/article.ts
```

---

## 六、命名规范

| 类型 | 规范 | 示例 |
| ---- | ---- | ---- |
| 实体 | `<Name>Entity` | `UserEntity`、`ArticleEntity` |
| 服务 | `I<Name>Service` / `<Name>Service` | `IUserService` / `UserService` |
| 仓储 | `I<Name>Repository` / `<Name>Repository` | `IUserRepository` / `UserRepository` |
| 控制器 | `<Plural>Controller` | `UsersController` |
| 前端页面 | `views/system/<module>/index.vue` | `views/system/user/index.vue` |
| 前端接口 | `api/system/<module>.ts` | `api/system/user.ts` |

---

## 七、配置文件一览

| 文件 | 作用 |
| ---- | ---- |
| `apps/admin-api/src/Chet.Admin.Api/appsettings.json` | 数据库、JWT、Redis、密码策略、验证码、上传路径、CORS、Serilog、限流 |
| `apps/admin-api/src/Chet.Admin.Api/appsettings.Development.json` | 开发环境覆盖 |
| `apps/admin-api/Directory.Packages.props` | 中央 NuGet 版本管理 |
| `apps/admin-api/Directory.Build.props` | 统一编译属性（警告即错误、可空引用等） |
| `apps/admin-api/Chet.Admin.slnx` | 后端解决方案 |
| `apps/admin-web/apps/web-antd/vite.config.ts` | 开发代理（`/api`、`/uploads` → `http://localhost:5000`） |
| `apps/admin-web/apps/web-antd/.env.development` | 前端开发环境变量（端口 5666、API 前缀 `/api/v1`） |
| `apps/admin-web/apps/web-antd/.env.production` | 前端生产环境变量 |

---

## 八、依赖关系图

```mermaid
flowchart LR
    Web["apps/admin-web<br/>Vben Admin 5.7"] -->|HTTP /api/v1| Api["Chet.Admin.Api"]
    Api --> App["Chet.Admin.Application"]
    Api --> Infra["Chet.Admin.Infrastructure"]
    Infra --> App
    Infra --> Domain["Chet.Admin.Domain"]
    App --> Domain
    Worker["Chet.Admin.Worker"] --> App
    Worker --> Infra
    Api -->|静态文件 /uploads| Uploads["文件系统 data/uploads"]
    Infra --> SQLite["SQLite data/Chet.Admin.db"]
    Infra -.-> Redis["Redis（可选）"]
```

---

## 九、调试技巧

- 后端：`cd apps/admin-api && dotnet run --project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj`，访问 `http://localhost:5000/swagger`
- 前端：`cd apps/admin-web && pnpm dev:antd`，访问 `http://localhost:5666`
- 用 Rider / Visual Studio 打开 `apps/admin-api/Chet.Admin.slnx`
- 用 VS Code 打开 `apps/admin-web` 目录即可（自动识别 Monorepo）
- 多根工作区示例：

```json
{
  "folders": [
    { "path": "apps/admin-api" },
    { "path": "apps/admin-web" },
    { "path": "docs" }
  ]
}
```

---

## 十、下一步

- [快速开始](/articles/02-quick-start) — 5 分钟启动前后端
- [后端分层架构](/articles/04-backend-architecture) — 深入 Clean Architecture

> 🔗 GitHub：https://github.com/qiect/Chet.Admin
> 🔗 官方文档：https://qiect.github.io/docs.chet.admin/
