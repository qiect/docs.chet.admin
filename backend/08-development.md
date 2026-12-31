# 后端开发指南

## 1. 概述

后端解决方案位于 `apps/admin-api/`，采用 Clean Architecture + DDD 分层。本文聚焦开发约定、DI 注册、模块新增流程与迁移命令；完整分层说明见 [后端架构](/backend/01-architecture)。

## 2. 分层与依赖

| 层 | 项目 | 职责 |
| ---- | ---- | ---- |
| 表示层 | `src/Chet.Admin.Api` | 控制器、中间件、过滤器、DI 注册、启动配置 |
| 应用层 | `src/Chet.Admin.Application` | 用例服务、契约、DTO、验证器、Mapster 映射、配置模型、数据访问端口 |
| 领域层 | `src/Chet.Admin.Domain` | 领域实体（零外部依赖） |
| 基础设施层 | `src/Chet.Admin.Infrastructure` | EF Core、仓储、缓存、日志、种子数据 |
| 后台任务 | `src/Chet.Admin.Worker` | 定时任务宿主（审计清理） |
| 测试层 | `tests/` | 架构、单元、集成测试 |

依赖方向：`Api → Application、Infrastructure`；`Application → Domain`；`Infrastructure → Application、Domain`；`Domain` 零依赖。

## 3. 依赖注入约定

| 扩展方法 | 文件 | 作用 |
| ---- | ---- | ---- |
| `AddApplication` | `Application/DependencyInjection.cs` | 服务、验证器、Mapster 映射、配置模型 |
| `AddInfrastructure` | `Infrastructure/DependencyInjection.cs` | DbContext、仓储、缓存、种子数据 |
| `ConfigureJwt` | `Api/Configurations/JwtConfiguration.cs` | JWT 认证、TokenVersion 与强制改密标记 |
| `ConfigureCors` | `Api/Configurations/CorsConfiguration.cs` | CORS 策略 |
| `ConfigureSwagger` | `Api/Configurations/SwaggerConfiguration.cs` | Swagger 多版本文档 |
| `ConfigureApiVersioning` | `Api/Configurations/ApiVersionConfiguration.cs` | API 版本控制 |
| `ConfigureFluentValidation` | `Api/Configurations/FluentValidationConfiguration.cs` | 注册验证器 |
| `ConfigureSerilog` | `Api/Configurations/SerilogConfiguration.cs` | 日志系统 |
| `ConfigureExceptionHandling` | `Api/Configurations/ExceptionHandlingConfiguration.cs` | 异常处理管道 |

`Program.cs` 中已包含 `ApiExceptionFilter` 与 `ValidationFilter`，统一处理业务异常与校验错误。

## 4. 模块结构

```
Application/Modules/<Module>/
├── Contracts/       # 服务与仓储接口
├── Dtos/            # 请求/响应模型
├── Validators/      # FluentValidation 验证器
└── Services/        # 用例实现

Domain/<Module>/          # 领域实体（继承 BaseEntity）
Infrastructure/Persistence/<Module>/   # 实体 EF 配置与仓储实现
Api/Modules/<Module>/Controllers/      # 控制器
```

现有模块：`Identity`（认证/用户/在线用户）、`Authorization`（角色/菜单/权限）、`Organization`（部门）、`SystemSettings`（字典/仪表盘/通知）、`Audit`（操作日志）、`Files`（文件）。

## 5. 编码规范

- 实体继承 `BaseEntity`；敏感字段（`PasswordHash`、`RefreshToken`）禁止直接返回客户端，通过 DTO 映射输出。
- 服务通过构造函数注入 `IUnitOfWork`、仓储、`IMapper`、`ICacheService` 等端口；业务失败抛 `BadRequestException` / `NotFoundException`，由 `ApiExceptionFilter` 转换。
- 控制器使用 `[ApiController]`、`[Route("api/v{version:apiVersion}/[controller]")]`、`[Authorize]`、`[RequirePermission("模块:资源:操作")]`；只做绑定与转发，响应统一 `ApiResponse.Ok/NoContent/Error` 或 `PaginatedResponse<T>.Ok`。
- 分页参数统一使用 `pageNumber` / `pageSize`（`pageSize` 有上限保护）。

## 6. 新增业务模块流程

以「文章管理」为例：

1. **领域层**：`Domain/Article/ArticleEntity.cs`
2. **应用层**：`Application/Modules/Article/{Contracts,Dtos,Validators,Services}/`
3. **注册服务**：`Application/DependencyInjection.cs` 添加 `services.AddScoped<IArticleService, ArticleService>();`
4. **基础设施**：`Infrastructure/Persistence/Article/ArticleConfig.cs` 与仓储实现；`AppDbContext` 添加 `DbSet<ArticleEntity>`；`Infrastructure/DependencyInjection.cs` 注册仓储
5. **映射**：`Application/Mappings/MappingConfiguration.cs` 增加 DTO ↔ Entity 映射
6. **控制器**：`Api/Modules/Article/Controllers/ArticlesController.cs`，声明权限码
7. **权限菜单**：在菜单/种子数据中增加菜单与按钮权限码
8. **迁移**：

```bash
cd apps/admin-api
dotnet ef migrations add AddArticle \
  --project .\src\Chet.Admin.Infrastructure\Chet.Admin.Infrastructure.csproj \
  --startup-project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj

dotnet ef database update \
  --project .\src\Chet.Admin.Infrastructure\Chet.Admin.Infrastructure.csproj \
  --startup-project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj
```

9. **测试**：在 `tests/Chet.Admin.UnitTests/Modules/Article` 与 `tests/Chet.Admin.IntegrationTests/Modules/Article` 添加测试。

## 7. 常用命令

```bash
cd apps/admin-api
dotnet restore
dotnet build Chet.Admin.slnx
dotnet test
dotnet run --project .\src\Chet.Admin.Api\Chet.Admin.Api.csproj
dotnet run --project .\src\Chet.Admin.Worker\Chet.Admin.Worker.csproj
```

## 8. 相关文档

- [后端架构](/backend/01-architecture)
- [配置管理](/backend/02-configuration)
- [数据库设计](/backend/03-database)
- [统一响应格式](/backend/09-api-response)
