# 测试策略

## 1. 测试概述

测试代码位于 `apps/admin-api/tests/`，按质量层级与业务模块组织，测试文件与生产模块保持同名：

| 项目 | 路径 | 说明 |
| ---- | ---- | ---- |
| `Chet.Admin.ArchitectureTests` | `tests/Chet.Admin.ArchitectureTests/` | 架构依赖测试（`LayerDependencyTests`） |
| `Chet.Admin.UnitTests` | `tests/Chet.Admin.UnitTests/` | 单元测试（Moq / 纯内存对象验证服务分支与映射） |
| `Chet.Admin.IntegrationTests` | `tests/Chet.Admin.IntegrationTests/` | 集成测试（隔离 SQLite + `WebApplicationFactory`） |

```
apps/admin-api/tests/
├── Chet.Admin.ArchitectureTests/
│   └── LayerDependencyTests.cs
├── Chet.Admin.UnitTests/
│   ├── Common/
│   └── Modules/{Identity,Authorization,Organization,SystemSettings,Audit,Files}/
└── Chet.Admin.IntegrationTests/
    ├── Modules/
    │   ├── ApiModuleTestBase.cs
    │   ├── ApiSmokeTests.cs
    │   ├── Identity/
    │   ├── Authorization/
    │   ├── Organization/
    │   ├── SystemSettings/
    │   ├── Audit/
    │   └── Files/
    └── Properties/
```

约定：

- 命名空间与所在目录保持一致（如 `Chet.Admin.UnitTests.Modules.Identity`），测试类名为生产类名 + `Tests`。
- `ArchitectureTests` 验证项目引用方向：Domain 零依赖、Application 不引用 Infrastructure/Api、Api 为组合根。
- `IntegrationTests` 每个测试类声明自己的 API 场景，通过 `ApiModuleTestBase` 复用登录与鉴权流程；使用隔离 SQLite 数据库与真实 HTTP 管道（认证、验证、异常处理、迁移、种子数据）。
- 单元测试使用 `xUnit` + `Moq`，覆盖服务业务分支、异常、映射和副作用。
- 新增业务模块时，至少创建对应的 `UnitTests/Modules/<Module>` 与 `IntegrationTests/Modules/<Module>` 目录。

## 2. 单元测试示例

```csharp
public sealed class PasswordServiceTests
{
    [Fact]
    public void HashAndVerify_RoundTrips()
    {
        var service = new PasswordService(Options.Create(new AppSettings()));
        var hash = service.Hash("Admin@123");
        Assert.True(service.Verify("Admin@123", hash));
        Assert.False(service.Verify("Wrong@123", hash));
    }
}
```

## 3. 集成测试示例

`ApiModuleTestBase` 通过 `WebApplicationFactory<Program>` 启动完整后端管道，登录后提供带 Bearer Token 的 `HttpClient`，各模块测试在独立测试类中验证接口行为：

```csharp
public sealed class UserEndpointTests : ApiModuleTestBase
{
    [Fact]
    public async Task GetPagedUsers_ReturnsPagedResult()
    {
        var response = await Client.GetFromJsonAsync<ApiResponse<PagedResult<UserDto>>>(
            "/api/v1/users/paged?pageNumber=1&pageSize=10");
        Assert.True(response!.Success);
        Assert.NotNull(response.Data);
    }
}
```

测试覆盖认证登录、JWT 刷新/吊销、权限码校验（403）、数据权限过滤、用户/角色/菜单/部门/字典/通知/审计/文件各模块接口、参数校验 400、健康检查 `/api/v1/health` 与 `/api/v1/health/ready`。

## 4. 运行测试

```bash
# 在仓库根目录执行全部测试
cd apps/admin-api
dotnet test

# 只运行某个测试项目
dotnet test .\tests\Chet.Admin.ArchitectureTests\Chet.Admin.ArchitectureTests.csproj
dotnet test .\tests\Chet.Admin.UnitTests\Chet.Admin.UnitTests.csproj
dotnet test .\tests\Chet.Admin.IntegrationTests\Chet.Admin.IntegrationTests.csproj
```

一键联调冒烟脚本 `tools/verify-stack.ps1` 会构建后端、运行测试，并启动 API 与前端 Vite 代理验证登录与用户列表接口。

## 5. CI 建议

- `dotnet build` 开启“警告即错误”，需保持 0 警告。
- PR 流水线依次执行：还原 → 构建 → 架构/单元/集成测试 → 前端 `pnpm build:antd`。
- 集成测试使用临时 SQLite 文件，测试结束自动清理，不依赖外部数据库或 Redis。

## 6. 相关文档

- [后端开发指南](/backend/08-development)
- [数据库设计](/backend/03-database)
- [服务开发与架构](/backend/01-architecture)
