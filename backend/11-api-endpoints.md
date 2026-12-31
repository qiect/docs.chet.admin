# 接口清单

所有接口基础路径为 `/api/v1`，完整交互式文档请访问 Swagger UI：`http://localhost:5000/swagger`。

::: tip 响应格式
所有接口返回统一的 `ApiResponse` 结构，详见 [统一响应格式](/backend/09-api-response)。
:::

## 1. 认证模块（Auth）

| 方法 | 路径 | 说明 | 权限 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/auth/captcha` | 获取图形验证码（SVG，5 分钟一次性） | 匿名 |
| POST | `/api/v1/auth/login` | 登录获取令牌（失败返回 HTTP 200 + `success=false`） | 匿名 |
| POST | `/api/v1/auth/refresh-token` | 刷新令牌（旧刷新令牌立即失效） | 匿名 |
| POST | `/api/v1/auth/logout` | 退出登录并吊销当前令牌 | 已登录 |
| GET | `/api/v1/auth/user-info` | 当前用户信息 + 角色 + 权限码 | 已登录 |
| GET | `/api/v1/auth/profile` | 获取个人资料 | 已登录 |
| PUT | `/api/v1/auth/profile` | 更新个人资料（姓名、头像） | 已登录 |
| PUT | `/api/v1/auth/change-password` | 修改密码 | 已登录 |
| PUT | `/api/v1/auth/force-change-password` | 强制修改密码 | 已登录 |

## 2. 用户模块（Users）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/users` | 获取当前数据范围内全部用户 | `system:user:list` |
| GET | `/api/v1/users/paged` | 分页获取用户（`pageNumber`、`pageSize`、`keyword`） | `system:user:list` |
| GET | `/api/v1/users/{id}` | 获取用户详情 | `system:user:list` |
| POST | `/api/v1/users` | 创建用户（含角色分配，新用户强制改密） | `system:user:create` |
| PUT | `/api/v1/users/{id}` | 更新用户（姓名/邮箱/密码/部门/角色） | `system:user:update` |
| DELETE | `/api/v1/users/{id}` | 删除用户（不能删除当前登录用户） | `system:user:delete` |
| POST | `/api/v1/users/{id}/roles` | 分配用户角色（请求体 `[roleId, ...]`） | `system:user:update` |
| POST | `/api/v1/users/{id}/unlock` | 解锁登录失败锁定 | `system:user:update` |

## 3. 在线用户模块（OnlineUsers）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/onlineusers` | 获取在线用户列表 | `system:online:list` |
| DELETE | `/api/v1/onlineusers/{userId}` | 强制下线（加入黑名单并吊销令牌） | `system:online:force-offline` |

## 4. 角色模块（Roles）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/roles` | 获取全部角色 | `system:role:list` |
| GET | `/api/v1/roles/paged` | 分页获取角色 | `system:role:list` |
| GET | `/api/v1/roles/{id}` | 获取角色详情 | `system:role:list` |
| POST | `/api/v1/roles` | 创建角色 | `system:role:create` |
| PUT | `/api/v1/roles/{id}` | 更新角色 | `system:role:update` |
| DELETE | `/api/v1/roles/{id}` | 删除角色 | `system:role:delete` |
| GET | `/api/v1/roles/{id}/menus` | 获取角色菜单 | `system:role:list` |
| POST | `/api/v1/roles/{id}/menus` | 分配角色菜单（请求体 `[menuId, ...]`） | `system:role:update` |
| PUT | `/api/v1/roles/{id}/data-scope` | 设置数据权限范围 | `system:role:update` |

**数据权限范围（DataScope）：**

| 值 | 说明 |
| ---- | ---- |
| `All` | 全部数据 |
| `Dept` | 本部门数据 |
| `DeptAndChild` | 本部门及下级部门 |
| `Self` | 仅本人数据 |
| `Custom` | 自定义部门（`customDeptIds`） |

## 5. 菜单模块（Menus）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/menus` | 获取全部菜单 | `system:menu:list` |
| GET | `/api/v1/menus/tree` | 获取菜单树 | `system:menu:list` |
| GET | `/api/v1/menus/my-tree` | 获取当前用户菜单树 | 已登录 |
| GET | `/api/v1/menus/paged` | 分页获取菜单 | `system:menu:list` |
| GET | `/api/v1/menus/{id}` | 获取菜单详情 | `system:menu:list` |
| POST | `/api/v1/menus` | 创建菜单 | `system:menu:create` |
| PUT | `/api/v1/menus/{id}` | 更新菜单 | `system:menu:update` |
| DELETE | `/api/v1/menus/{id}` | 删除菜单 | `system:menu:delete` |

菜单类型：`Directory`（目录）/ `Menu`（菜单）/ `Button`（按钮，携带权限码）。

## 6. 部门模块（Departments）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/departments` | 获取当前数据范围内全部部门 | `system:dept:list` |
| GET | `/api/v1/departments/tree` | 获取部门树 | `system:dept:list` |
| GET | `/api/v1/departments/paged` | 分页获取部门 | `system:dept:list` |
| GET | `/api/v1/departments/{id}` | 获取部门详情 | `system:dept:list` |
| POST | `/api/v1/departments` | 创建部门 | `system:dept:create` |
| PUT | `/api/v1/departments/{id}` | 更新部门 | `system:dept:update` |
| DELETE | `/api/v1/departments/{id}` | 删除部门（存在子部门时拒绝） | `system:dept:delete` |

## 7. 字典模块（Dictionaries）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/dictionaries` | 获取全部字典 | `system:dict:list` |
| GET | `/api/v1/dictionaries/paged` | 分页查询字典（`keyword`、`dictType`） | `system:dict:list` |
| GET | `/api/v1/dictionaries/type/{dictType}` | 按类型获取字典项 | `system:dict:list` |
| GET | `/api/v1/dictionaries/code/{code}` | 按类型编码获取启用子项（`useDict` 调用） | `system:dict:list` |
| GET | `/api/v1/dictionaries/{id}` | 获取字典详情 | `system:dict:list` |
| POST | `/api/v1/dictionaries` | 创建字典 | `system:dict:create` |
| PUT | `/api/v1/dictionaries/{id}` | 更新字典 | `system:dict:update` |
| DELETE | `/api/v1/dictionaries/{id}` | 删除字典 | `system:dict:delete` |

预置字典：`menu_type`（菜单类型）、`status`（状态）、`user_status`（用户状态）、`gender`（性别）、`yes_no`（是否）。

## 8. 仪表盘模块（Dashboard）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/dashboard/stats` | 统计数据（用户/角色/菜单/部门数、今日登录、活跃用户） | `dashboard:view` |
| GET | `/api/v1/dashboard/trend?days=7` | 近 N 天登录趋势（`MM-dd` 日期项） | `dashboard:view` |
| GET | `/api/v1/dashboard/recent-logs?count=10` | 最近操作日志 | `dashboard:view` |

## 9. 操作日志模块（AuditLogs）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/auditlogs/paged` | 分页查询日志（`keyword`、`userId`、`module`、`action`、`startTime`、`endTime`） | `system:audit:list` |
| DELETE | `/api/v1/auditlogs/clear?before=` | 清理截止时间之前的日志 | `system:audit:clear` |

## 10. 通知公告模块（Notifications）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| POST | `/api/v1/notifications` | 发送通知 / 公告 | `system:notification:create` |
| GET | `/api/v1/notifications/paged` | 分页查询通知列表 | `system:notification:list` |
| GET | `/api/v1/notifications/my` | 获取当前用户通知 | 已登录 |
| GET | `/api/v1/notifications/unread-count` | 获取未读数量 | 已登录 |
| PUT | `/api/v1/notifications/{id}/read` | 标记单条已读 | 已登录 |
| PUT | `/api/v1/notifications/read-all` | 全部标记已读 | 已登录 |
| DELETE | `/api/v1/notifications/{id}` | 删除通知 | `system:notification:delete` |

通知类型：`Announcement`（公告）/ `Notification`（通知）/ `Todo`（待办）；优先级：`Low` / `Normal` / `High` / `Urgent`。

## 11. 文件模块（Files）

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/files` | 分页获取文件列表（`data = { items, total }`） | `system:file:list` |
| POST | `/api/v1/files/upload` | 上传文件（`multipart/form-data` 字段 `file`） | `system:file:upload` |
| GET | `/api/v1/files/{id}` | 获取文件信息 | `system:file:list` |
| GET | `/api/v1/files/{id}/download` | 下载文件（原始流） | `system:file:list` |
| DELETE | `/api/v1/files/{id}` | 删除文件 | `system:file:delete` |
| GET | `/uploads/{storedName}` | 访问上传文件（静态） | 无 |

**上传限制：** 单文件最大 10MB；扩展名白名单 `.jpg` `.jpeg` `.png` `.gif` `.bmp` `.pdf` `.doc` `.xls` `.ppt` `.docx` `.xlsx` `.pptx` `.txt` `.zip` `.rar`（共 15 种）；同时校验文件头签名。

## 12. 健康检查模块（Health）

| 方法 | 路径 | 说明 | 认证 |
| ---- | ---- | ---- | ---- |
| GET | `/api/v1/health` | 存活检查（返回 `{ status, timestamp, version }`） | 否 |
| GET | `/api/v1/health/ready` | 就绪检查（数据库与 Redis，异常返回 503） | 否 |
