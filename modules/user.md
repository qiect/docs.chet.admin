# 用户管理

## 功能特性

- 用户 CRUD（创建、查询、更新、删除）
- 分页查询（支持关键字搜索：姓名/邮箱）
- 密码强度校验（由 `AppSettings:PasswordPolicy` 控制）
- 分配角色（多角色）、解锁登录失败锁定
- 隶属部门
- 数据权限过滤（根据当前用户角色 `DataScope` 与部门范围过滤可见用户）
- 个人资料与头像上传、修改密码
- 新建用户默认 `mustChangePassword=true`，首次登录需强制改密

## 后端接口

基础路径 `/api/v1/users`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/users` | 当前数据范围内全部用户 | `system:user:list` |
| GET | `/users/paged` | 分页查询（`pageNumber`、`pageSize`、`keyword`） | `system:user:list` |
| GET | `/users/{id}` | 用户详情 | `system:user:list` |
| POST | `/users` | 创建用户（`name`、`email`、`password`、`departmentId`、`roleIds`） | `system:user:create` |
| PUT | `/users/{id}` | 更新用户（可同时更新角色/密码） | `system:user:update` |
| DELETE | `/users/{id}` | 删除用户（禁止删除当前登录用户） | `system:user:delete` |
| POST | `/users/{id}/roles` | 分配角色（请求体 `[roleId, ...]`） | `system:user:update` |
| POST | `/users/{id}/unlock` | 解锁登录失败锁定 | `system:user:update` |

## 前端页面

`views/system/user/index.vue`：使用 `useVbenVxeGrid` 表格 + `useVbenModal` 弹窗表单，支持角色分配、部门选择、密码输入与状态展示。
