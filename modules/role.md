# 角色管理

## 功能特性

- 角色 CRUD
- 菜单分配（树形勾选菜单，含按钮权限；菜单变更会使角色下用户令牌失效）
- 数据权限范围设置（5 种：All/Dept/DeptAndChild/Self/Custom）
- 自定义数据权限（选择部门树）
- 角色编码唯一约束

## 后端接口

基础路径 `/api/v1/roles`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/roles` | 所有角色 | `system:role:list` |
| GET | `/roles/paged` | 分页查询（`keyword` 匹配编码/名称） | `system:role:list` |
| GET | `/roles/{id}` | 角色详情 | `system:role:list` |
| POST | `/roles` | 创建角色 | `system:role:create` |
| PUT | `/roles/{id}` | 更新角色 | `system:role:update` |
| DELETE | `/roles/{id}` | 删除角色 | `system:role:delete` |
| GET | `/roles/{id}/menus` | 获取角色已分配菜单 | `system:role:list` |
| POST | `/roles/{id}/menus` | 分配角色菜单（请求体 `[menuId, ...]`） | `system:role:update` |
| PUT | `/roles/{id}/data-scope` | 设置数据权限范围（`dataScope`、`customDeptIds`） | `system:role:update` |

## 实现细节

- `DataScopeService` 负责根据用户角色计算数据可见范围
- 多角色时使用 `DataScope` 取最宽松的范围
- 角色编码/数据权限/启用状态变更、菜单分配、删除角色会触发相关用户 `TokenVersion` 递增

### 数据权限范围（DataScope）

| 值 | 说明 |
| ---- | ---- |
| `All` | 全部数据 |
| `Dept` | 本部门数据 |
| `DeptAndChild` | 本部门及下级部门 |
| `Self` | 仅本人数据 |
| `Custom` | 自定义部门 |
