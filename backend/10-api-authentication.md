# 认证机制

## 1. JWT 双令牌

- **Access Token**：短期有效（默认 30 分钟），用于 API 调用，Claims 包含 `sub`（用户 ID）、`email`、`jti`、`name`、`token_version`、`role`（角色编码）与 `permission`（权限码）
- **Refresh Token**：长期有效（默认 7 天），服务端保存 SHA-256 摘要，刷新时轮换并作废旧刷新令牌
- **令牌版本（TokenVersion）**：登出、改密、强制下线、角色/菜单/数据范围变更时递增，旧令牌立即失效

所有受保护接口需在请求头携带：

```
Authorization: Bearer {accessToken}
```

## 2. 认证流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as 后端 API
    C->>A: GET /api/v1/auth/captcha
    A-->>C: { id, svg }
    C->>A: POST /api/v1/auth/login (email/password/captchaId/captchaCode)
    A-->>C: accessToken + refreshToken + requireCaptcha + mustChangePassword
    C->>A: 后续请求 Authorization: Bearer accessToken
    A-->>C: 401（过期）→ POST /api/v1/auth/refresh-token → 新令牌对
    C->>A: POST /api/v1/auth/logout → 吊销当前令牌
```

### 2.1 登录请求示例

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "Admin@123",
  "captchaId": "验证码接口返回的 id",
  "captchaCode": "图形验证码"
}
```

验证码默认开启（`AppSettings:Captcha:Enabled=true`），登录时必须提供 `captchaId` 与 `captchaCode`。

### 2.2 登录成功响应

```json
{
  "statusCode": 200,
  "success": true,
  "message": "Login successful",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "rt_xxxxx...",
    "requireCaptcha": true,
    "lockedUntil": null,
    "mustChangePassword": false
  },
  "timestamp": "2026-12-31T07:00:00+00:00"
}
```

不提供公开自助注册，账号由管理员在「用户管理」中创建；新建用户默认要求首次登录后强制改密。

## 3. 安全特性

- 登录限流：每 IP 每分钟最多 5 次；验证码接口每分钟最多 30 次
- 连续失败 5 次锁定账户 15 分钟（管理员可通过 `POST /api/v1/users/{id}/unlock` 解锁）
- 密码 BCrypt 哈希存储，策略由 `AppSettings:PasswordPolicy` 校验
- 密码过期策略（默认 90 天，过期后强制改密，仅允许认证/资料/改密接口）
- 接口权限码校验（`[RequirePermission]`：`admin` 角色或匹配的 `permission` 声明）
- 行级数据权限由角色 `DataScope` 控制（All/Dept/DeptAndChild/Self/Custom）
- 认证中间件在每次请求校验用户存在、`token_version` 与 `MustChangePassword` 状态

## 4. 限流规则

`RateLimitingMiddleware` 对敏感接口实施限流：

| 接口 | 限制 |
| ---- | ---- |
| `/api/v1/auth/login` | 每 IP 每分钟 5 次 |
| `/api/v1/auth/captcha` | 每 IP 每分钟 30 次 |

超限返回 `429 Too Many Requests`。

## 5. 认证相关接口

| 方法 | 路径 | 说明 | 认证 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/auth/captcha` | 获取图形验证码（SVG） | 否 |
| POST | `/api/v1/auth/login` | 登录获取令牌 | 否 |
| POST | `/api/v1/auth/refresh-token` | 刷新令牌 | 否 |
| POST | `/api/v1/auth/logout` | 退出登录 | 是 |
| GET | `/api/v1/auth/user-info` | 获取当前用户信息 + 角色 + 权限码 | 是 |
| GET | `/api/v1/auth/profile` | 获取个人资料 | 是 |
| PUT | `/api/v1/auth/profile` | 更新个人资料 | 是 |
| PUT | `/api/v1/auth/change-password` | 修改密码 | 是 |
| PUT | `/api/v1/auth/force-change-password` | 强制修改密码 | 是 |

更多接口详见 [接口清单](/backend/11-api-endpoints)。

## 6. 相关文档

- [统一响应格式](/backend/09-api-response) — ApiResponse 结构与错误码
- [安全设计](/backend/04-security) — 密码哈希、登录锁定、限流中间件
- [前端 API 请求层](/frontend/05-api-layer) — 前端 Token 自动刷新机制
