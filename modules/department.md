# 部门管理

## 功能特性

- 部门 CRUD（树形结构）
- 负责人、联系电话、邮箱
- 排序、启用/禁用
- 作为数据权限过滤的基础
- 存在子部门时禁止删除

## 后端接口

基础路径 `/api/v1/departments`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/departments` | 当前数据范围内全部部门 | `system:dept:list` |
| GET | `/departments/tree` | 部门树 | `system:dept:list` |
| GET | `/departments/paged` | 分页查询（`keyword` 匹配编码/名称/负责人） | `system:dept:list` |
| GET | `/departments/{id}` | 部门详情 | `system:dept:list` |
| POST | `/departments` | 创建部门 | `system:dept:create` |
| PUT | `/departments/{id}` | 更新部门 | `system:dept:update` |
| DELETE | `/departments/{id}` | 删除部门 | `system:dept:delete` |

## 实现细节

- 部门采用树形结构（`ParentId` 自关联，0 表示顶级）
- 部门是数据权限过滤的基础，角色的 `DataScope` 通过部门进行数据范围控制
- 创建/更新/删除/查询均受当前用户数据权限范围约束，越权返回 404 或 400
