# 在线用户

## 功能特性

- 基于 `ConcurrentDictionary` 追踪在线用户
- 登录成功标记在线，登出 / 强制下线 / 超时（30 分钟无活动）标记离线
- 每次请求刷新用户活跃时间（`OnlineUserTrackingMiddleware`）
- 在线用户列表（用户名、登录 IP、登录时间、最后活跃时间）
- 强制下线：将用户加入令牌黑名单、清空刷新令牌并递增 `TokenVersion`
- 查询受当前用户数据权限范围约束

## 后端接口

基础路径 `/api/v1/onlineusers`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/onlineusers` | 获取在线用户列表 | `system:online:list` |
| DELETE | `/onlineusers/{userId}` | 强制下线 | `system:online:force-offline` |

## 实现细节

- `OnlineUserService` 注册为单例
- 登录时通过 `UserOnline(userId, name, ip)` 标记
- 注销时通过 `UserOffline(userId)` 标记
- 强制下线会写入黑名单（保留 2 小时）并在 JWT 校验阶段拒绝该用户旧令牌
- `OnlineUserTrackingMiddleware` 在每次已认证请求时刷新用户活跃时间
- 在线状态存储于进程内存，多实例部署需改为 Redis 等共享存储
