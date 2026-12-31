# 菜单管理

## 功能特性

- 菜单 CRUD（树形结构，`ParentId` 自关联，0 为顶级）
- 三种菜单类型：目录（`Directory`）、菜单（`Menu`）、按钮（`Button`）
- 按钮权限码管理（`Type=Button` 节点定义权限码，如 `system:user:create`）
- 动态路由生成（前端根据后端 `/menus/my-tree` 返回菜单构建路由）
- 图标配置（Lucide 图标库）
- 排序、启用/禁用、可见性、外链、缓存配置

## 后端接口

基础路径 `/api/v1/menus`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/menus` | 全部菜单 | `system:menu:list` |
| GET | `/menus/tree` | 菜单树 | `system:menu:list` |
| GET | `/menus/my-tree` | 当前用户菜单树 | 已登录 |
| GET | `/menus/paged` | 分页查询 | `system:menu:list` |
| GET | `/menus/{id}` | 菜单详情 | `system:menu:list` |
| POST | `/menus` | 创建菜单 | `system:menu:create` |
| PUT | `/menus/{id}` | 更新菜单 | `system:menu:update` |
| DELETE | `/menus/{id}` | 删除菜单 | `system:menu:delete` |

## 前端页面

`views/system/menu/index.vue`：树形表格展示，使用 `treeConfig.transform` 转换扁平数据。

## 菜单类型

| 类型 | 说明 |
| ---- | ---- |
| `Directory` | 目录（容器节点） |
| `Menu` | 菜单（可访问页面） |
| `Button` | 按钮（权限码节点） |
