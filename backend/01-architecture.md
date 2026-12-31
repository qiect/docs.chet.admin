---
description: 从 Clean Architecture 分层到 DDD 落地，理解 Chet.Admin 后端为什么这样组织。
---

# 后端架构

## 1. 架构概述

Chet.Admin 后端位于 `apps/admin-api/`，基于 **.NET 10 + C# 14** 构建，采用 **Clean Architecture + 领域驱动设计（DDD）** 分层架构，部署形态为**模块化单体**：所有业务模块在同一 API 进程中运行，但代码边界按模块隔离，为未来拆分服务保留清晰边界。

### 1.1 技术栈

| 类别 | 技术 | 说明 |
| ---- | ---- | ---- |
| 运行时 | .NET 10 | 最新稳定版 |
| 语言 | C# 14 | 现代化语言特性 |
| ORM | Entity Framework Core 10 | SQLite（开发）/ PostgreSQL（生产可选迁移） |
| 缓存 | Redis + MemoryCache | Redis 不可用时自动降级为 NoOp |
| 认证 | JWT (Bearer) | 双令牌机制（Access + Refresh） |
| 密码 | BCrypt.Net-Next | 不可逆哈希 |
| 对象映射 | Mapster | 封装为 `IMapper` |
| 日志 | Serilog | 结构化日志，文件输出 |
| API 文档 | Swashbuckle + Asp.Versioning | 多版本 OpenAPI 文档 |
| 参数校验 | FluentValidation | `ValidationFilter` 执行校验器 |
| 容器化 | Docker | Dockerfile + docker-compose |

## 2. 解决方案结构

解决方案文件 `apps/admin-api/Chet.Admin.slnx`：

```
apps/admin-api/
├── Chet.Admin.slnx
├── Directory.Build.props            # 公共编译属性与警告即错误
├── Directory.Packages.props         # 中央包版本管理
├── global.json                      # SDK 版本锁定（10.0.300）
├── Dockerfile
├── docker-compose.yml
├── src/
│   ├── Chet.Admin.Api/              # ① 表示层（组合根）
│   │   ├── Modules/<Module>/Controllers/   # 按模块组织的控制器
│   │   ├── Middleware/              # 审计/日志上下文/在线用户/强制改密/限流
│   │   ├── Filters/                 # ApiExceptionFilter、ValidationFilter
│   │   ├── Configurations/          # DI 扩展：Serilog/Database/JWT/CORS/Swagger/ApiVersion/FluentValidation/Exception
│   │   ├── Authorization/           # 权限策略提供器、当前用户访问器
│   │   ├── Responses/               # ApiResponse / PaginatedResponse / ValidationErrorResponse
│   │   ├── Converters/              # UtcDateTimeJsonConverter
│   │   ├── Controllers/HealthController.cs
│   │   ├── Program.cs
│   │   └── appsettings.json
│   ├── Chet.Admin.Application/      # ② 应用层
│   │   ├── Abstractions/            # IApplicationDbContext、IUnitOfWork、IMapper、ICacheService、ICurrentUser、IRepository
│   │   ├── Common/                  # 分页、异常、缓存键
│   │   ├── Configuration/           # AppSettings 等强类型配置模型
│   │   ├── Mappings/                # Mapster 映射配置
│   │   ├── Modules/<Module>/{Contracts,Dtos,Validators,Services}
│   │   └── DependencyInjection.cs   # AddApplication
│   ├── Chet.Admin.Domain/           # ③ 领域层（零外部依赖）
│   │   └── {Identity,Organization,SystemSettings,Audit,Files}/
│   ├── Chet.Admin.Infrastructure/   # ④ 基础设施层
│   │   ├── Persistence/             # AppDbContext、按模块划分的实体配置/仓储、Migrations、种子数据
│   │   ├── Caching/                 # RedisCacheService / NoOpCacheService
│   │   ├── Logging/                 # LogContextHelper、SensitiveDataLogFilter
│   │   └── DependencyInjection.cs   # AddInfrastructure
│   └── Chet.Admin.Worker/           # 后台任务宿主（定时清理审计日志）
└── tests/
    ├── Chet.Admin.ArchitectureTests/
    ├── Chet.Admin.UnitTests/
    └── Chet.Admin.IntegrationTests/
```

## 3. 分层详解

依赖方向：**Api → Application / Infrastructure；Application → Domain；Infrastructure → Application / Domain；Domain 不依赖任何项目**。

```mermaid
flowchart LR
    Api["Chet.Admin.Api"] --> App["Chet.Admin.Application"]
    Api --> Infra["Chet.Admin.Infrastructure"]
    Infra --> App
    Infra --> Domain["Chet.Admin.Domain"]
    App --> Domain
    Worker["Chet.Admin.Worker"] --> App
    Worker --> Infra
```

### 3.1 表示层（Api）

- **Controllers**：按模块放在 `Modules/<Module>/Controllers`，包含 `AuthController`、`UsersController`、`OnlineUsersController`、`RolesController`、`MenusController`、`DepartmentsController`、`DictionariesController`、`DashboardController`、`NotificationsController`、`AuditLogsController`、`FilesController` 与 `HealthController`。
- **Controllers 约定**：`[Route("api/v{version:apiVersion}/[controller]")]`、`[Authorize]`、`[RequirePermission("模块:资源:操作")]`、统一 `ApiResponse` 包装。
- **Middleware**：
  - `AuditLogMiddleware`：记录已认证用户对 `/api/v` 的写操作并异步落库（敏感字段脱敏、截断）
  - `OnlineUserTrackingMiddleware`：刷新在线用户活跃时间
  - `LogContextMiddleware`：注入日志上下文（用户、请求信息等）
  - `PasswordChangeRequiredMiddleware`：强制改密期间限制仅可访问认证/资料/改密接口
  - `RateLimitingMiddleware`：登录与验证码接口限流
- **Filters**：`ApiExceptionFilter`（业务异常转统一错误响应）、`ValidationFilter`（解析并执行 FluentValidation 验证器，失败返回 400 `ValidationErrorResponse`）。
- **Configurations**：`SerilogConfiguration`、`JwtConfiguration`、`CorsConfiguration`、`SwaggerConfiguration`、`ApiVersionConfiguration`、`FluentValidationConfiguration`、`ExceptionHandlingConfiguration`；数据库/仓储/缓存注册位于 Infrastructure 的 `AddInfrastructure`。

### 3.2 应用层（Application）

- `Abstractions`：`IApplicationDbContext`、`IUnitOfWork`、`IMapper`、`ICacheService`、`ICurrentUser`、`IRepository<T>`。
- `Common`：分页模型（`PagedRequest`/`PagedResult`）、业务异常（`BadRequestException`、`NotFoundException`）、`CacheKeys`。
- `Configuration`：`AppSettings`、Jwt/Redis/PasswordPolicy/Captcha/Storage/LoginLockout 等配置模型。
- `Mappings`：Mapster 配置与 `MapsterObjectMapper`。
- `Modules/<Module>`：`Contracts`（服务/仓储接口）、`Dtos`（传输模型）、`Validators`（FluentValidation 规则）、`Services`（用例实现：`AuthService`、`UserService`、`RoleService`、`MenuService`、`DepartmentService`、`DictionaryService`、`DashboardService`、`NotificationService`、`AuditLogService`、`FileService` 等）。
- 应用层允许使用 EF Core 查询扩展通过 `IApplicationDbContext` 访问数据，但不引用 Infrastructure、Api 或 ASP.NET Core。

### 3.3 领域层（Domain）

最内层，零外部依赖：

- 按模块目录组织实体：`Identity`（`UserEntity`、`RoleEntity`、`MenuEntity`、`UserRoleEntity`、`RoleMenuEntity`、`RoleDataScopeDeptEntity`）、`Organization`（`DepartmentEntity`）、`SystemSettings`（`DictionaryEntity`、`NotificationEntity`、`NotificationRecipientEntity`）、`Audit`（`AuditLogEntity`）、`Files`（`FileEntity`）等，统一继承 `BaseEntity`。
- 不引用 EF Core、Redis、HTTP 或日志实现。

### 3.4 基础设施层（Infrastructure）

- `Persistence`：`AppDbContext`、`EfCoreRepository<T>`、各模块仓储实现与实体配置（`*Config.cs`）、Migrations、`DatabaseInitializationExtensions` 种子数据。
- `Caching`：`RedisCacheService` + `NoOpCacheService`（未启用 Redis 时降级）。
- `Logging`：`LogContextHelper`、`SensitiveDataLogFilter`。
- `DependencyInjection.cs`：`AddInfrastructure(builder.Configuration, appSettings)` 注册 DbContext、仓储、缓存、种子与配置模型。

### 3.5 后台任务（Worker）

`Chet.Admin.Worker` 为独立宿主，通过引用 Application 与 Infrastructure 复用业务服务，默认运行审计日志定时清理任务（可用 `Worker__AuditCleanup__Enabled` 配置开关）。

### 3.6 测试层

- `Chet.Admin.ArchitectureTests`：验证项目依赖方向约束。
- `Chet.Admin.UnitTests`：按模块组织，使用 Moq 或纯内存对象验证应用服务。
- `Chet.Admin.IntegrationTests`：使用隔离 SQLite + `WebApplicationFactory` 验证真实 HTTP 管道与模块 API。

## 4. 启动流程

`Program.cs` 按阶段组织：

1. `ConfigureSerilog()` 初始化日志；加载 `AppSettings` 并绑定为单例配置模型。
2. 注册 `ICurrentUser`、权限策略提供器/处理器、Controllers（`ApiExceptionFilter`、`ValidationFilter`、UTC 时间转换器）、DataProtection、API 版本、Swagger。
3. `AddApplication()`、`AddInfrastructure(...)`、`ConfigureFluentValidation()`、`ConfigureJwt(...)`、`ConfigureCors(...)`。
4. 构建应用后执行 `InitializeDatabaseAsync(seedEnabled)`（自动迁移 + 按需种子数据；`Production` 默认关闭种子，可用 `Seed:Enabled=true` 开启）。
5. 中间件管道：异常处理 → 日志上下文 → CORS → 限流 → HTTPS 重定向（非开发）→ Swagger UI → 认证/授权 → 审计日志 → 在线用户追踪 → 静态文件 `/uploads` → 控制器路由。
6. 开发环境根路径 `/` 重定向到 `/swagger`；启动完成后输出监听地址。

## 5. 设计约束

- 控制器只负责 HTTP 协议与权限声明，不承载业务逻辑。
- 跨模块调用通过 Application 契约完成，禁止直接访问其他模块的 Repository 或 `DbSet`。
- 所有表结构与种子数据变更均通过 EF Core 迁移管理，启动时自动执行。
- 统一响应、业务异常、校验错误均通过过滤器/中间件收敛到 `ApiResponse` 体系。
