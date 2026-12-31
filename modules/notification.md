# 通知公告

## 功能特性

- 管理员发布全局公告 / 个人通知（可指定接收用户）
- 通知类型：公告（`Announcement`）、通知（`Notification`）、待办（`Todo`）
- 优先级：低（`Low`）/ 普通（`Normal`）/ 高（`High`）/ 紧急（`Urgent`）
- 我的通知支持全局通知 + 个人通知，含已读状态
- 未读计数、单条标记已读、全部标记已读
- 顶部导航栏铃铛图标 + 通知面板

## 后端接口

基础路径 `/api/v1/notifications`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| POST | `/notifications` | 发送通知 / 公告 | `system:notification:create` |
| GET | `/notifications/paged` | 分页查询通知列表 | `system:notification:list` |
| GET | `/notifications/my` | 获取我的通知（全局 + 个人） | 已登录 |
| GET | `/notifications/unread-count` | 获取未读数量 | 已登录 |
| PUT | `/notifications/{id}/read` | 标记单条已读 | 已登录 |
| PUT | `/notifications/read-all` | 全部标记已读 | 已登录 |
| DELETE | `/notifications/{id}` | 删除通知 | `system:notification:delete` |

## 前端组件

- `layouts/components/notification-bell.vue`：铃铛 + 角标 + 下拉面板

## 通知类型与优先级

### 通知类型

| 类型 | 说明 |
| ---- | ---- |
| `Announcement` | 公告（全局） |
| `Notification` | 通知（个人） |
| `Todo` | 待办 |

### 优先级

| 优先级 | 说明 |
| ---- | ---- |
| `Low` | 低 |
| `Normal` | 普通 |
| `High` | 高 |
| `Urgent` | 紧急 |
