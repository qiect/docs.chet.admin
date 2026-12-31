# 统一响应格式

## 1. 概述

后端提供 RESTful API，所有接口基础路径为 `/api/v1`，遵循统一响应包装 `ApiResponse`。完整交互式文档可在开发环境通过 **Swagger UI** 访问：`http://localhost:5000/swagger`。

## 2. 统一响应格式

### 2.1 基本结构

```json
{
  "statusCode": 200,
  "success": true,
  "message": "操作描述",
  "data": { },
  "timestamp": "2026-12-31T07:00:00+00:00"
}
```

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `statusCode` | number | 业务状态码，通常与 HTTP 状态码一致 |
| `success` | boolean | 业务是否成功（前端据此判断） |
| `message` | string | 提示消息 |
| `data` | object/array/null | 业务数据 |
| `timestamp` | string | 响应时间（UTC，`UtcDateTimeJsonConverter` 统一输出） |

### 2.2 分页结构

分页接口 `data` 为 `PagedResult<T>`：

```json
{
  "statusCode": 200,
  "success": true,
  "message": "Users retrieved successfully",
  "data": {
    "items": [],
    "metadata": {
      "pageNumber": 1,
      "pageSize": 20,
      "totalCount": 100
    }
  },
  "timestamp": "2026-12-31T07:00:00+00:00"
}
```

前端分页封装通常取 `result.items` 与 `result.metadata.totalCount`。

### 2.3 校验错误响应

`ValidationFilter` 执行 FluentValidation 校验器，失败时返回 HTTP 400 `ValidationErrorResponse`：

```json
{
  "statusCode": 400,
  "success": false,
  "message": "Validation failed",
  "errors": {
    "Email": ["请输入有效的邮箱地址"],
    "Password": ["密码不能为空"]
  },
  "timestamp": "2026-12-31T07:00:00+00:00"
}
```

### 2.4 业务异常响应

`ApiExceptionFilter` 将业务异常转换为对应状态码：

| 异常 | HTTP 状态码 | `statusCode` |
| ---- | ---- | ---- |
| `BadRequestException` | 400 | 400 |
| `NotFoundException` | 404 | 404 |
| `UnauthorizedAccessException` | 401 | 401 |

业务错误（如登录失败、验证码错误）按兼容契约返回 **HTTP 200 + `success: false`**，`message` 为错误提示，前端通过 `success` 字段判断业务结果。

## 3. 错误码

| 状态码 | 说明 | 触发场景 |
| ---- | ---- | ---- |
| 200 | 成功 | 正常请求 / 业务失败（`success=false`） |
| 201 | 创建成功 | POST 创建资源 |
| 400 | 请求参数错误 | 参数校验失败 / 业务校验失败 |
| 401 | 未认证 | Token 无效 / 过期 / 未登录 |
| 403 | 无权限 | 已登录但缺少权限码 / 强制改密受限 |
| 404 | 资源不存在 | 资源 ID 无效 / 超出数据范围 |
| 429 | 请求过多 | 触发限流（登录 / 验证码） |
| 500 | 服务器错误 | 未捕获异常 |

## 4. API 版本控制

接口路径包含版本号 `api/v{version}`，当前为 `v1`；版本控制通过 `ConfigureApiVersioning` 配置（Asp.Versioning），详见 [API 版本控制](/backend/12-api-versioning)。

## 5. CORS 配置

跨域配置位于 `appsettings.json`：

```json
{
  "Cors": {
    "AllowedOrigins": ["http://localhost:3000", "http://localhost:5173"]
  }
}
```

开发环境前端通过 Vite 代理转发（同源），生产环境需在此配置实际前端域名或通过反向代理同域部署。

## 6. 相关文档

- [认证机制](/backend/10-api-authentication) — JWT 双令牌与登录流程
- [接口清单](/backend/11-api-endpoints) — 全部接口一览
- [安全设计](/backend/04-security) — 限流、登录锁定、验证码
- [前端 API 请求层](/frontend/05-api-layer) — 前端如何调用这些接口
