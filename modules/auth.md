# 认证登录

## 功能特性

- 账号密码登录获取 JWT 双令牌（Access Token + Refresh Token），**不提供公开自助注册**，账号由管理员创建
- 图形验证码（SVG，5 分钟一次性，登录必填；可通过 `AppSettings:Captcha:Enabled` 开关）
- 登录失败锁定（连续 5 次失败锁定 15 分钟，管理员可通过用户解锁接口恢复）
- 密码过期策略（默认 90 天）与新建用户首次登录强制改密
- 登出、改密、强制下线、角色/菜单变更通过 `TokenVersion` 使旧令牌失效
- 请求限流：登录 5 次/分钟、验证码 30 次/分钟（每 IP）
- 刷新令牌仅保存 SHA-256 摘要，刷新时轮换并作废旧令牌

## 后端接口

基础路径 `/api/v1`。

| 方法 | 路径 | 说明 | 认证 |
| ---- | ---- | ---- | ---- |
| GET | `/auth/captcha` | 获取图形验证码（返回 `{ id, svg }`） | 否 |
| POST | `/auth/login` | 登录（`email`、`password`、`captchaId`、`captchaCode`） | 否 |
| POST | `/auth/refresh-token` | 刷新令牌（`accessToken`、`refreshToken`） | 否 |
| POST | `/auth/logout` | 注销并吊销当前用户令牌 | 是 |
| GET | `/auth/user-info` | 当前用户信息 + 角色 + 权限码 | 是 |
| GET | `/auth/profile` | 获取个人资料 | 是 |
| PUT | `/auth/profile` | 更新个人资料（姓名、头像） | 是 |
| PUT | `/auth/change-password` | 修改密码 | 是 |
| PUT | `/auth/force-change-password` | 强制改密 | 是 |

登录失败、验证码错误、账号锁定均返回 HTTP 200 + `success=false`、`statusCode=400`、`message` 提示；登录成功 `data` 包含 `accessToken`、`refreshToken`、`requireCaptcha`、`lockedUntil`、`mustChangePassword`。

## 实现细节

- `AuthController` 协调 `IAuthService`、`IUserService`、`CaptchaService`、`IOnlineUserService`
- 登录成功后标记用户在线（记录客户端 IP）并写入登录审计日志
- JWT Claims 包含 `sub`（用户 ID）、`email`、`jti`、`name`、`token_version`、`role`、`permission`
- 验证码存储在内存缓存中，5 分钟有效，验证后即失效
- 认证中间件每次请求校验用户存在、`token_version` 一致性与强制下线黑名单，并读取 `MustChangePassword`
- 强制改密期间仅允许访问认证/资料/改密/登出相关接口，其余返回 403

## 已知限制

- 验证码、限流计数、在线用户状态存储于进程内，多实例部署需改为 Redis 等共享存储

更多认证机制说明详见 [认证机制](/backend/10-api-authentication) 与 [后端安全设计](/backend/04-security)。
