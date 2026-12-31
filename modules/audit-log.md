# 操作日志

## 功能特性

- `AuditLogMiddleware` 自动记录已认证用户对 `/api/v` 的写操作（POST/PUT/PATCH/DELETE）
- 记录操作人、模块、操作类型、请求参数（脱敏）、响应状态码、IP、User-Agent、耗时
- 登录/失败登录由认证流程手动记录（Action 为 `Login` / `LoginFailed`）
- 分页查询（支持关键字、用户、模块、操作类型、时间范围筛选），受当前用户数据权限范围约束
- 按时间清理日志（Worker 也可定时清理）

## 后端接口

基础路径 `/api/v1/auditlogs`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/auditlogs/paged` | 分页查询 | `system:audit:list` |
| DELETE | `/auditlogs/clear?before=` | 清理指定时间之前的日志 | `system:audit:clear` |

**查询参数：** `pageNumber`、`pageSize`、`keyword`、`userId`、`module`、`action`、`startTime`、`endTime`

## 实现细节

- 中间件异步写入数据库（`Task.Run`），不阻塞请求响应；写入失败仅记录错误日志
- 请求体按敏感字段（`password`、`token`、`secret`、`captcha`、`apikey`、`api_key`、`authorization`）脱敏并截断至 2000 字符
- 请求参数以 JSON 存储，支持详情展开查看（非 JSON 请求体省略）
- 模块/动作按路径与 HTTP 方法映射，描述格式为 `"{模块中文名} - {动作中文名}"`

## 日志字段

| 字段 | 说明 |
| ---- | ---- |
| UserId | 操作人 ID |
| UserName | 操作人用户名 |
| Action | 操作类型（Create/Update/Delete/Login/LoginFailed/Logout 等） |
| Module | 模块（User/Role/Menu/Department/Dictionary/Auth/AuditLog/File/Notification/Dashboard/OnlineUser） |
| Description | 操作描述 |
| TargetId | 操作目标 ID |
| HttpMethod | 请求方法 |
| RequestPath | 请求路径 |
| RequestData | 请求参数（脱敏 JSON） |
| StatusCode | 响应状态码 |
| ClientIp | 客户端 IP |
| UserAgent | User-Agent |
| Duration | 执行耗时（ms） |
| OperatedAt | 操作时间（UTC） |
