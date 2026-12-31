# 后端开发指南

## 1. 概述

后端解决方案位于 `apps/admin-api/`，采用 Clean Architecture + DDD 分层架构。本指南介绍分层职责、依赖注入约定、模块组织以及新增业务模块的标准流程。

## 2. 分层与职责

| 层 | 项目 | 职责 |
| ---- | ---- | ---- |
| 表示层 | `apps/admin-api/src/Chet.Admin.Api` | 控制器、中间件、过滤器、组合根、启动配置 |
| 应用层 | `apps/admin-api/src/Chet.Admin.Application` | 用例服务、契约、DTO、验证器、Mapster 映射与数据访问端口 |
| 领域层 | `apps/admin-api/src/Chet.Admin.Domain` | 领域实体（零外部依赖） |
| 基础设施层 | `apps/admin-api/src/Chet.Admin.Infrastructure` | EF Core、仓储、缓存、日志和种子数据 |
| 后台任务 | `apps/admin-api/src/Chet.Admin.Worker` | 定时任务宿主（审计日志清理） |
| 测试层 | `apps/admin-api/tests` | 架构、单元和集成测试 |

依赖方向：**Api → Application、Infrastructure；Application → Domain；Infrastructure → Application、Domain**（Domain 不依赖任何项目，Application 不引用 Infrastructure、Api 或 ASP.NET Core，由 `ArchitectureTests` 校验）。

## 3. 依赖注入约定

DI 注册通过扩展方法组织，分别位于 API、Application 和 Infrastructure 项目：

| 扩展方法 | 文件 | 作用 |
| ---- | ---- | ---- |
| `AddApplication` | `Chet.Admin.Application/DependencyInjection.cs` | 注册用例服务、验证器与 Mapster 映射 |
| `AddInfrastructure` | `Chet.Admin.Infrastructure/DependencyInjection.cs` | 注册 DbContext、仓储、缓存、种子数据 |
| `ConfigureJwt` | `Chet.Admin.Api/Configurations/JwtConfiguration.cs` | JWT 认证与 TokenVersion 校验 |
| `ConfigureCors` | `CorsConfiguration.cs` | 跨域策略 |
| `ConfigureSwagger` | `SwaggerConfiguration.cs` | OpenAPI 多版本文档 |
| `ConfigureApiVersioning` | `ApiVersionConfiguration.cs` | API 版本控制（Asp.Versioning） |
| `ConfigureFluentValidation` | `FluentValidationConfiguration.cs` | 注册验证器与 `ValidationFilter` |
| `ConfigureSerilog` | `SerilogConfiguration.cs` | 日志系统 |

### 3.1 注册示例

仓储注册（`Chet.Admin.Infrastructure/DependencyInjection.cs`）：

```csharp
services.AddScoped(typeof(IRepository<>), typeof(EfCoreRepository<>));
services.AddScoped<IUserRepository, UserRepository>();
services.AddScoped<IRoleRepository, RoleRepository>();
services.AddScoped<IApplicationDbContext>(provider => provider.GetRequiredService<AppDbContext>());
services.AddScoped<IUnitOfWork, UnitOfWork>();
```

服务注册（`Chet.Admin.Application/DependencyInjection.cs`）：

```csharp
services.AddSingleton(MappingConfiguration.Create());
services.AddSingleton<IMapper, MapsterObjectMapper>();
services.AddValidatorsFromAssembly(typeof(DependencyInjection).Assembly);
services.AddScoped<IUserService, UserService>();
services.AddScoped<IAuthService, AuthService>();
services.AddSingleton<IOnlineUserService, OnlineUserService>();
services.AddSingleton<CaptchaService>();
```

## 4. 领域实体规范

所有实体继承 `BaseEntity`，自动获得基础字段：

```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }            // 主键（自增）
    public DateTime CreatedAt { get; set; } // 创建时间（UTC）
    public DateTime UpdatedAt { get; set; } // 更新时间（UTC）
}
```

以 `UserEntity` 为例：

```csharp
public class UserEntity : BaseEntity
{
    public string Name { get; set; }
    public string Email { get; set; }        // 唯一约束
    public string PasswordHash { get; set; } // BCrypt 哈希
    public string? RefreshToken { get; set; }
    public DateTime? RefreshTokenExpiryTime { get; set; }
    public string? Avatar { get; set; }
    public int? DepartmentId { get; set; }
    public int LoginFailCount { get; set; }
    public DateTime? LockedUntil { get; set; }
    public DateTime? PasswordChangedAt { get; set; }
    public bool MustChangePassword { get; set; }
    public int TokenVersion { get; set; }
}
```

> 安全提示：包含敏感字段（`PasswordHash`、`RefreshToken`）的实体**禁止直接返回客户端**，必须通过 Mapster（`IMapper` 封装）映射为 DTO。

## 5. 接口与模块组织

端口接口定义在 `Chet.Admin.Application/Abstractions` 与 `Modules/<Module>/Contracts`；通用抽象包括 `IRepository<T>`、`IUnitOfWork`、`IApplicationDbContext`、`IMapper`、`ICacheService`、`ICurrentUser`。

业务模块内聚在 `Application/Modules/<Module>`：

```
Application/
├── Abstractions/            # IApplicationDbContext、IUnitOfWork、IMapper、ICacheService、IRepository
├── Common/                  # 分页、异常、缓存键
├── Configuration/           # AppSettings 等强类型配置
├── Mappings/                # Mapster 映射配置
└── Modules/
    ├── Identity/            # Contracts / Dtos / Validators / Services
    ├── Authorization/
    ├── Organization/
    ├── SystemSettings/      # 字典、仪表盘、通知
    ├── Audit/
    └── Files/
```

Domain 与 Infrastructure 按相同模块划分：

```
Domain/{Identity,Organization,SystemSettings,Audit,Files}/
Infrastructure/Persistence/{Identity,Organization,SystemSettings,Audit,Files}/ + AppDbContext + Migrations
```

跨模块调用通过 Application 契约完成，禁止直接引用其他模块的 EF Entity 或 Infrastructure 实现。

## 6. 业务服务与控制器规范

服务实现位于 `Application/Modules/<Module>/Services`，通过构造函数注入端口：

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

控制器位于 `Chet.Admin.Api/Modules/<Module>/Controllers`，统一路由前缀 + 权限码 + `ApiResponse` 包装：

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[Authorize]
[SwaggerTag("用户管理")]
public class UsersController : ControllerBase
{
    [HttpGet]
    [RequirePermission("system:user:list")]
    public async Task<IActionResult> GetAllUsers()
    {
        var users = await _userService.GetAllUsersAsync();
        return Ok(ApiResponse.Ok(users, "Users retrieved successfully"));
    }
}
```

- 统一使用 `ApiResponse.Ok/Error/NoContent` 包装响应；分页使用 `PaginatedResponse<T>.Ok(...)`（`data.items + data.metadata.totalCount`）
- 写接口与查询接口按权限码标注 `[RequirePermission("module:resource:action")]`
- 业务失败抛出 `NotFoundException` / `BadRequestException` / `ConflictException` 等，由 `ApiExceptionFilter` 统一转换
- 控制器不写业务逻辑，仅做模型绑定与转发

## 7. 新增业务模块流程

以新增「文章管理」模块为例：

1. **领域层**：`Domain/Article/ArticleEntity.cs`
2. **应用层契约与 DTO**：`Application/Modules/Article/{Contracts,Dtos,Validators}/`
3. **应用服务**：`Application/Modules/Article/Services/ArticleService.cs`，并在 `Application/DependencyInjection.cs` 注册
4. **基础设施层**：在 `Infrastructure/Persistence/Article/` 添加 `ArticleConfig.cs` 与仓储实现，在 `AppDbContext` 添加 `DbSet<ArticleEntity>`，在 `Infrastructure/DependencyInjection.cs` 注册仓储
5. **映射**：在 `Application/Mappings/MappingConfiguration.cs` 增加 Mapster 映射
6. **表示层**：`Api/Modules/Article/Controllers/ArticlesController.cs`
7. **权限与菜单**：在种子数据 / 菜单管理中配置权限码
8. **数据库迁移**：

```bash
cd apps/admin-api
dotnet ef migrations add AddArticle \
  --project .\src\Chet.Admin.Infrastructure\Chet.Admin.Infrastructure.csproj \
  --startup-project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj
```

9. **测试**：按模块添加单元测试与集成测试（`tests/`）。

## 8. 测试命令

```bash
cd apps/admin-api
dotnet test
# 仅运行指定项目
dotnet test .\tests\Chet.Admin.ArchitectureTests\Chet.Admin.ArchitectureTests.csproj
dotnet test .\tests\Chet.Admin.UnitTests\Chet.Admin.UnitTests.csproj
dotnet test .\tests\Chet.Admin.IntegrationTests\Chet.Admin.IntegrationTests.csproj
```

更多细节见 [后端架构](/backend/01-architecture)、[测试策略](/backend/07-testing) 与 [后端架构系列文章](/articles/04-backend-architecture)。
