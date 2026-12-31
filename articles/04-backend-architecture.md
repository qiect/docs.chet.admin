# Chet.Admin 后端架构：Clean Architecture + DDD 落地实践 🏗️

> 《Chet.Admin 全栈实战》系列第 4 篇

---

## 前言

很多 .NET 项目写着写着就变成了「Controller 直接操作 DbContext」的大泥球：业务逻辑散落在控制器、SQL 到处拼、换个数据库伤筋动骨、想写单元测试无从下手。

Chet.Admin 后端采用 **Clean Architecture + DDD**，用五个项目把边界固定下来：

- **Chet.Admin.Api**：表示层与组合根
- **Chet.Admin.Application**：应用用例与端口
- **Chet.Admin.Domain**：领域模型
- **Chet.Admin.Infrastructure**：基础设施实现
- **Chet.Admin.Worker**：后台任务宿主

本文基于 `apps/admin-api/` 当前实现，讲清楚分层、依赖方向、DI 约定、数据访问与新增模块流程。

---

## 一、为什么要分层？

| 问题 | 分层后的解决方式 |
| ---- | ---- |
| 业务逻辑混在 Controller 中，难以复用/测试 | 用例集中在 `Application/Modules/*/Services`，控制器只做 HTTP 适配 |
| 换数据库/缓存改动面大 | `Application` 只依赖 `IApplicationDbContext`、`ICacheService` 等端口，实现放在 `Infrastructure` |
| 多人协作互相踩踏 | 业务模块内聚在 `Modules/<Module>`（Contracts/Dtos/Validators/Services），改一个模块只动一个目录 |
| 敏感字段泄漏、权限遗漏 | 统一 DTO 映射、`[RequirePermission]`、数据权限、全局异常/校验过滤器 |
| 架构随时间腐化 | `ArchitectureTests` 校验项目依赖方向，`Directory.Build.props` 开启警告即错误 |

---

## 二、五层项目总览

```mermaid
flowchart TB
    subgraph Api["Chet.Admin.Api（表示层 + 组合根）"]
        Controllers["Modules/*/Controllers"]
        Middleware["Middleware / Filters / Configurations"]
    end
    subgraph App["Chet.Admin.Application（应用层）"]
        Modules["Modules/*（Contracts / Dtos / Validators / Services）"]
        Abstractions["Abstractions（IApplicationDbContext / IUnitOfWork / IMapper / ICacheService）"]
        Mappings["Mappings（Mapster）"]
    end
    subgraph Domain["Chet.Admin.Domain（领域层）"]
        Entities["Entity：UserEntity / RoleEntity / MenuEntity / DepartmentEntity ..."]
    end
    subgraph Infra["Chet.Admin.Infrastructure（基础设施层）"]
        Persistence["Persistence：AppDbContext / Repository / Migrations / Seeds"]
        Caching["Caching：Redis / NoOp"]
        Logging["Logging：LogContextHelper / SensitiveDataLogFilter"]
    end
    Worker["Chet.Admin.Worker（后台任务）"]

    Api --> App
    Api --> Infra
    Infra --> App
    Infra --> Domain
    App --> Domain
    Worker --> App
    Worker --> Infra
```

### 依赖方向原则

- **Api** 是唯一组合根，引用 Application 与 Infrastructure。
- **Application** 只引用 Domain；不引用 Infrastructure、Api、ASP.NET Core。
- **Domain** 零依赖：不引用 EF Core、Redis、HTTP、日志实现。
- **Infrastructure** 实现 Application 的端口接口，引用 Application 与 Domain。
- **Worker** 复用 Application/Infrastructure，运行后台任务（审计日志清理）。

上述约束由 `apps/admin-api/tests/Chet.Admin.ArchitectureTests` 中的 `LayerDependencyTests` 自动检查。

---

## 三、各层详解

### 1️⃣ 表示层：Chet.Admin.Api

**目录结构**：

```
Chet.Admin.Api/
├── Modules/
│   ├── Identity/Controllers/          # AuthController / UsersController / OnlineUsersController
│   ├── Authorization/Controllers/     # RolesController / MenusController
│   ├── Organization/Controllers/      # DepartmentsController
│   ├── SystemSettings/Controllers/    # DictionariesController / DashboardController / NotificationsController
│   ├── Audit/Controllers/             # AuditLogsController
│   └── Files/Controllers/             # FilesController
├── Controllers/HealthController.cs
├── Middleware/                        # AuditLog / LogContext / OnlineUserTracking / PasswordChangeRequired / RateLimiting
├── Filters/                           # ApiExceptionFilter / ValidationFilter
├── Configurations/                    # Serilog / Jwt / Cors / Swagger / ApiVersion / FluentValidation / ExceptionHandling
├── Authorization/                     # PermissionPolicyProvider / PermissionAuthorizationHandler / HttpContextCurrentUser
├── Responses/                         # ApiResponse / PaginatedResponse / ValidationErrorResponse
├── Converters/                        # UtcDateTimeJsonConverter
├── Program.cs
└── appsettings.json
```

**职责与约定**：

- 控制器继承 `ControllerBase`，标注 `[ApiController]`、`[Route("api/v{version:apiVersion}/[controller]")]`、`[Authorize]`、`[SwaggerTag]`。
- 接口级权限使用 `[RequirePermission("system:user:list")]`，由权限策略提供器动态生成策略：满足 `admin` 角色或 JWT 携带匹配的 `permission` 声明即通过。
- 响应统一使用 `ApiResponse.Ok/NoContent/Error` 或 `PaginatedResponse<T>.Ok(...)`。
- 业务异常（`BadRequestException`、`NotFoundException`、`UnauthorizedAccessException`）由 `ApiExceptionFilter` 转为统一错误响应；验证器失败由 `ValidationFilter` 返回 400 `ValidationErrorResponse`。

**中间件管道**：

```csharp
app.ConfigureExceptionHandling();                 // 异常处理
app.UseLogContext();                              // 日志上下文（用户/请求信息）
app.UseCors("DefaultPolicy");                     // CORS
app.UseRateLimiting();                            // 登录/验证码限流
app.ConfigureSwaggerUI();                         // Swagger（Development）
app.ConfigureAuthMiddleware(appSettings);         // JWT 认证（含 TokenVersion / 强制下线 / 强制改密标记）
app.UseMiddleware<AuditLogMiddleware>();          // 写操作审计（脱敏 + 异步落库）
app.UseMiddleware<OnlineUserTrackingMiddleware>();// 在线用户活跃时间
app.UseStaticFiles(...);                          // /uploads 静态文件
app.MapControllers();                             // 路由映射
```

### 2️⃣ 应用层：Chet.Admin.Application

```
Chet.Admin.Application/
├── Abstractions/            # IApplicationDbContext、IUnitOfWork、IMapper、ICacheService、ICurrentUser、IRepository
├── Common/                  # PagedRequest/PagedResult、业务异常、CacheKeys
├── Configuration/           # AppSettings 等强类型配置模型
├── Mappings/                # Mapster 映射配置与 MapsterObjectMapper
├── Modules/<Module>/
│   ├── Contracts/           # 服务/仓储接口（如 IUserService、IUserRepository）
│   ├── Dtos/                # 请求/响应模型
│   ├── Validators/          # FluentValidation 验证器
│   └── Services/            # 用例实现
└── DependencyInjection.cs   # AddApplication
```

**模块划分**：

| 模块 | 包含内容 |
| ---- | ---- |
| Identity | 登录/令牌/验证码、用户管理、角色分配、在线用户、密码服务 |
| Authorization | 角色、菜单、数据权限 |
| Organization | 部门树与部门管理 |
| SystemSettings | 字典、仪表盘、通知公告 |
| Audit | 操作日志查询与清理 |
| Files | 文件上传/下载/删除 |

**示例：用户服务**

```csharp
public class UserService : IUserService
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly IPasswordService _passwordService;
    private readonly IMapper _mapper;

    public UserService(IUnitOfWork unitOfWork, IPasswordService passwordService, IMapper mapper)
    {
        _unitOfWork = unitOfWork;
        _passwordService = passwordService;
        _mapper = mapper;
    }

    public async Task<UserDto> GetUserByIdAsync(int id)
    {
        var user = await _unitOfWork.Users.GetByIdAsync(id)
            ?? throw new NotFoundException($"User {id} not found");
        return _mapper.Map<UserDto>(user);
    }
}
```

### 3️⃣ 领域层：Chet.Admin.Domain

- 所有实体继承 `BaseEntity`（`Id`、`CreatedAt`、`UpdatedAt`）。
- 按模块目录组织：`Identity`、`Organization`、`SystemSettings`、`Audit`、`Files`。
- 包含领域关系实体（`UserRoleEntity`、`RoleMenuEntity`、`RoleDataScopeDeptEntity`、`NotificationRecipientEntity` 等）。
- 零外部依赖，便于单元测试和未来拆分服务。

### 4️⃣ 基础设施层：Chet.Admin.Infrastructure

```
Chet.Admin.Infrastructure/
├── Persistence/
│   ├── AppDbContext.cs                # DbContext + DbSet + 实体配置
│   ├── EfCoreRepository.cs            # 泛型仓储实现
│   ├── UnitOfWork.cs                  # 工作单元实现
│   ├── DatabaseInitializationExtensions.cs  # 迁移与种子数据
│   ├── Migrations/                    # EF Core 迁移
│   └── {Identity,Organization,SystemSettings,Audit,Files}/  # 模块实体配置与仓储
├── Caching/                           # RedisCacheService / NoOpCacheService
├── Logging/                           # LogContextHelper / SensitiveDataLogFilter
└── DependencyInjection.cs             # AddInfrastructure
```

### 5️⃣ 后台任务：Chet.Admin.Worker

独立进程宿主，复用 `AddApplication` 与 `AddInfrastructure`，默认通过定时任务清理过期审计日志（`Worker:AuditCleanup` 配置开关），Docker Compose 中通过 `--profile with-worker` 启用。

---

## 四、DI 约定与生命周期

| 注册扩展 | 文件 | 内容 |
| ---- | ---- | ---- |
| `AddApplication()` | `Application/DependencyInjection.cs` | 用例服务、验证器、Mapster 映射、配置模型 |
| `AddInfrastructure(configuration, appSettings)` | `Infrastructure/DependencyInjection.cs` | DbContext、仓储、工作单元、缓存（Redis/NoOp）、种子数据 |
| `ConfigureJwt` 等 | `Api/Configurations/*.cs` | 认证、CORS、Swagger、版本、校验、日志、异常处理 |

**生命周期约定**：

- Scoped：`DbContext`、仓储、`IUnitOfWork`、`ICacheService`、业务服务（`UserService`、`AuthService` 等）
- Singleton：`IMapper`、`AppSettings`、`CaptchaService`、`OnlineUserService`、`IConnectionMultiplexer`（启用 Redis 时）

```csharp
// 仓储与工作单元（Infrastructure/DependencyInjection.cs）
services.AddScoped(typeof(IRepository<>), typeof(EfCoreRepository<>));
services.AddScoped<IUserRepository, UserRepository>();
services.AddScoped<IRoleRepository, RoleRepository>();
services.AddScoped<IApplicationDbContext>(provider => provider.GetRequiredService<AppDbContext>());
services.AddScoped<IUnitOfWork, UnitOfWork>();

// 业务服务（Application/DependencyInjection.cs）
services.AddSingleton(MappingConfiguration.Create());
services.AddSingleton<IMapper, MapsterObjectMapper>();
services.AddValidatorsFromAssembly(typeof(DependencyInjection).Assembly);
services.AddScoped<IUserService, UserService>();
services.AddScoped<IAuthService, AuthService>();
services.AddSingleton<IOnlineUserService, OnlineUserService>();
services.AddSingleton<CaptchaService>();
```

---

## 五、数据访问：仓储 + 工作单元

应用层通过接口访问数据，基础设施提供实现：

```csharp
public interface IRepository<T> where T : BaseEntity
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    void Update(T entity);
    void Remove(T entity);
}

public interface IUnitOfWork
{
    IUserRepository Users { get; }
    IRoleRepository Roles { get; }
    // ... 各模块仓储
    Task<int> SaveChangesAsync();
}
```

- 通用仓储 `EfCoreRepository<T>` 提供基础 CRUD；复杂查询使用各模块专用仓储/读接口，便于优化分页、投影与数据权限过滤。
- `AppDbContext` 继承自 `DbContext` 并实现 `IApplicationDbContext`，实体配置按模块放在 `Persistence/<Module>/*Config.cs`。
- 分页统一使用 `PagedRequest` / `PagedResult<T>`，接口返回 `PaginatedResponse<T>`（`data.items + data.metadata.totalCount`）。
- 数据库迁移位于 `Infrastructure/Persistence/Migrations`，启动时 `InitializeDatabaseAsync` 自动执行 `MigrateAsync()`；`Production` 默认不写入种子数据。

---

## 六、缓存与横切能力

- **缓存**：`ICacheService` 有 `RedisCacheService` 与 `NoOpCacheService` 两种实现；`AppSettings:Redis:Enabled=false` 时自动降级，不影响启动。
- **验证码/在线用户**：使用内存存储（`IMemoryCache` / `ConcurrentDictionary`），单实例部署开箱即用；多实例需切换 Redis 等共享存储。
- **审计日志**：`AuditLogMiddleware` 记录已认证用户对 `/api/v` 的写操作，请求体按敏感字段脱敏并截断 2000 字符，异步落库不阻塞请求；登录/失败登录由认证流程手动记录。
- **日志**：Serilog 输出到 `logs/log-{date}.txt`（按天滚动，保留 7 天），`LogContextMiddleware` 注入用户与请求上下文。

---

## 七、新增模块完整流程

1. **Domain**：`apps/admin-api/src/Chet.Admin.Domain/Article/ArticleEntity.cs`（继承 `BaseEntity`）
2. **Application**：
   - `Modules/Article/Contracts/IArticleService.cs`
   - `Modules/Article/Dtos/ArticleDto.cs`、`ArticleCreateDto.cs`
   - `Modules/Article/Validators/ArticleCreateDtoValidator.cs`
   - `Modules/Article/Services/ArticleService.cs`
   - `Application/DependencyInjection.cs` 注册 `services.AddScoped<IArticleService, ArticleService>();`
3. **Infrastructure**：
   - `Persistence/Article/ArticleConfig.cs`（`ToTable("Articles")` 等配置）与 `ArticleRepository.cs`
   - `AppDbContext` 添加 `DbSet<ArticleEntity>`
   - `DependencyInjection.cs` 注册仓储，`IUnitOfWork` 暴露属性
4. **Mappings**：`Application/Mappings/MappingConfiguration.cs` 配置 DTO ↔ Entity 映射
5. **Api**：`Modules/Article/Controllers/ArticlesController.cs`，标注权限码
6. **菜单与权限**：在菜单/种子数据中配置菜单与按钮权限码
7. **数据库迁移**：

```bash
cd apps/admin-api
dotnet ef migrations add AddArticle \
  --project .\src\Chet.Admin.Infrastructure\Chet.Admin.Infrastructure.csproj \
  --startup-project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj
```

8. **测试**：新增 `tests/Chet.Admin.UnitTests/Modules/Article` 与 `tests/Chet.Admin.IntegrationTests/Modules/Article`

---

## 八、架构约束检查

- `Chet.Admin.ArchitectureTests` 校验项目依赖方向（Domain 零依赖、Application 不引用 Infrastructure/Api、Api 为组合根）。
- `Directory.Build.props` 开启警告即错误与可空引用类型，保持代码质量。
- `Directory.Packages.props` 集中管理 NuGet 版本，避免版本漂移。

---

## 九、下一步

- [项目结构全解析](/articles/03-project-structure) — 目录与文件速查
- [安全基石 JWT 认证](/articles/05-jwt-auth) — 双令牌与权限体系
- [系列教程总览](/articles/overview) — 更多模块详解与部署上线

> 🔗 GitHub：https://github.com/qiect/Chet.Admin
