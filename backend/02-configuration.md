# 配置管理

## 1. 配置概述

后端配置以 `apps/admin-api/src/Chet.Admin.Api/appsettings.json` 为基础，支持环境变量、环境特定文件和命令行覆盖。

## 2. 配置源与优先级

ASP.NET Core 配置提供程序按以下顺序加载（后者覆盖前者）：

1. `appsettings.json`
2. `appsettings.{Environment}.json`（如 `appsettings.Development.json`、`appsettings.Testing.json`）
3. 环境变量（`__` 分隔层级，如 `AppSettings__Jwt__SecretKey`）
4. 命令行参数

环境由 `ASPNETCORE_ENVIRONMENT`（或 `DOTNET_ENVIRONMENT`）决定，默认 `Production`。

## 3. appsettings.json 结构

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=data/Chet.Admin.db"
  },
  "DataProtection": {
    "KeysPath": "data/keys"
  },
  "AppSettings": {
    "Jwt": {
      "Enabled": true,
      "SecretKey": "YourSecretKeyForJWTAuthentication1234567890",
      "Issuer": "Chet.Admin",
      "Audience": "Chet.Admin",
      "AccessTokenExpirationInMinutes": 30,
      "RefreshTokenExpirationDays": 7
    },
    "Redis": {
      "Enabled": false,
      "ConnectionString": "localhost:6379",
      "InstanceName": "ChetAdmin:"
    },
    "PasswordPolicy": {
      "ExpirationDays": 90,
      "MinLength": 6,
      "RequireUppercase": false,
      "RequireLowercase": false,
      "RequireDigit": false,
      "RequireSpecialChar": false
    },
    "Captcha": { "Enabled": true },
    "Storage": { "UploadsPath": "data/uploads" },
    "LoginLockout": { "MaxFailCount": 5, "LockMinutes": 15 }
  },
  "Cors": {
    "AllowedOrigins": ["http://localhost:3000", "http://localhost:5173"]
  },
  "Serilog": { "...": "见日志配置" },
  "AllowedHosts": "localhost;127.0.0.1",
  "RateLimiting": {
    "Enabled": true,
    "LoginPerMinute": 5,
    "CaptchaPerMinute": 30,
    "TrustedProxies": []
  }
}
```

强类型配置模型位于 `apps/admin-api/src/Chet.Admin.Application/Configuration/AppSettings.cs`，与 JSON 结构对应（`JwtSettings`、`RedisSettings`、`PasswordPolicySettings`、`CaptchaSettings`、`StorageSettings`、`LoginLockoutSettings` 等）。

## 4. 配置项详解

### 4.1 数据库连接与数据保护

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `ConnectionStrings:DefaultConnection` | `Data Source=data/Chet.Admin.db` | SQLite 文件连接串（相对 API 运行目录）；生产建议改为环境变量注入 |
| `DataProtection:KeysPath` | `data/keys` | ASP.NET Core DataProtection 密钥目录（容器内需持久化） |

### 4.2 JWT

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `AppSettings:Jwt:Enabled` | `true` | 是否启用 JWT 认证（关闭时降级为 Guest 占位身份，仅建议测试） |
| `AppSettings:Jwt:SecretKey` | 内置开发密钥 | HMAC-SHA256 签名密钥；**生产环境必须修改**（建议 ≥32 位随机字符串） |
| `AppSettings:Jwt:Issuer` / `Audience` | `Chet.Admin` | 签发方与受众 |
| `AppSettings:Jwt:AccessTokenExpirationInMinutes` | `30` | Access Token 有效期（分钟） |
| `AppSettings:Jwt:RefreshTokenExpirationDays` | `7` | Refresh Token 有效期（天） |

### 4.3 Redis

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `AppSettings:Redis:Enabled` | `false` | 是否启用 Redis；关闭时使用 `NoOpCacheService` |
| `AppSettings:Redis:ConnectionString` | `localhost:6379` | Redis 连接串 |
| `AppSettings:Redis:InstanceName` | `ChetAdmin:` | 缓存键前缀 |

### 4.4 密码策略与登录保护

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `AppSettings:PasswordPolicy:ExpirationDays` | `90` | 密码过期天数（>0 时启用强制改密） |
| `AppSettings:PasswordPolicy:MinLength` | `6` | 密码最小长度 |
| `AppSettings:PasswordPolicy:RequireUppercase` 等 | `false` | 大小写/数字/特殊字符要求 |
| `AppSettings:Captcha:Enabled` | `true` | 登录是否校验图形验证码 |
| `AppSettings:LoginLockout:MaxFailCount` | `5` | 连续登录失败锁定阈值 |
| `AppSettings:LoginLockout:LockMinutes` | `15` | 锁定时长（分钟） |

### 4.5 存储

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `AppSettings:Storage:UploadsPath` | `data/uploads` | 文件上传目录，同时映射为静态资源 `/uploads` |

### 4.6 限流

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `RateLimiting:Enabled` | `true` | 是否启用限流中间件 |
| `RateLimiting:LoginPerMinute` | `5` | 登录接口每 IP 每分钟次数 |
| `RateLimiting:CaptchaPerMinute` | `30` | 验证码接口每 IP 每分钟次数 |
| `RateLimiting:TrustedProxies` | `[]` | 信任的代理 IP，用于读取真实客户端 IP |

### 4.7 CORS 与主机

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `Cors:AllowedOrigins` | `http://localhost:3000`、`http://localhost:5173` | 允许的跨域来源；开发时前端走 Vite 代理不触发 CORS，生产需配置实际域名 |
| `AllowedHosts` | `localhost;127.0.0.1` | 允许的 Host 头 |

### 4.8 种子数据

| 配置项 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `Seed:Enabled` | `false`（Production） | 生产环境默认不写入种子数据；Development/Testing 默认写入；可显式设为 `true` 开启（不建议生产使用演示账号） |

## 5. 环境变量覆盖

采用双下划线 `__` 分隔层级，容器部署时推荐注入：

```bash
ConnectionStrings__DefaultConnection=Data Source=/data/Chet.Admin.db
DataProtection__KeysPath=/data/keys
AppSettings__Storage__UploadsPath=/data/uploads
AppSettings__Jwt__SecretKey=YourVeryStrongSecretKeyHere
AppSettings__Jwt__Issuer=Chet.Admin
AppSettings__Jwt__Audience=Chet.Admin
AppSettings__Redis__Enabled=true
AppSettings__Redis__ConnectionString=redis:6379
AppSettings__Captcha__Enabled=true
Seed__Enabled=false
AllowedHosts=localhost;127.0.0.1
Cors__AllowedOrigins__0=https://admin.example.com
```

## 6. 多环境配置

| 环境 | 典型用途 | 差异点 |
| ---- | ---- | ---- |
| `Development` | 本地开发 | 自动写入种子数据、启用 Swagger、根路径重定向 `/swagger` |
| `Testing` | 集成测试 | 测试配置（临时 SQLite、关闭验证码等） |
| `Production` | 生产部署 | 默认不写种子、关闭 Swagger、关闭 HTTPS 重定向可交由反代处理，必须覆盖 JWT 密钥与连接串 |

## 7. 生产配置清单

- [ ] 覆盖 `AppSettings:Jwt:SecretKey` 为强随机密钥（≥32 字符）
- [ ] 覆盖 `ConnectionStrings:DefaultConnection` 为持久化数据库地址
- [ ] 持久化 `DataProtection:KeysPath` 与 `AppSettings:Storage:UploadsPath`
- [ ] 配置 `Cors:AllowedOrigins` 为实际前端域名
- [ ] 配置 `AllowedHosts` 为实际域名
- [ ] 确认 `Seed:Enabled` 为 `false`
- [ ] 按需启用 `AppSettings:Redis:Enabled=true` 与对应连接串
- [ ] 配置 `RateLimiting:TrustedProxies`（位于反向代理之后时）
- [ ] 通过 `ASPNETCORE_ENVIRONMENT=Production` 关闭 Swagger
