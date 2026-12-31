# 权限管理

Chet.Admin 的权限体系包含三个层级：

- **菜单级路由权限**：通过菜单表与角色菜单关系动态生成前端可访问路由
- **按钮级操作权限**：通过权限码控制页面按钮显隐与后端接口访问
- **行级数据权限**：通过角色 `DataScope` 过滤列表查询数据

## 按钮级权限实现机制

1. 后端 `Menus` 表中 `Type=Button` 的节点定义权限码（如 `system:user:create`）
2. 角色分配菜单（`RoleMenus` 关联表，按钮节点随父菜单分配）
3. 用户登录后 `GET /api/v1/auth/user-info` 返回 `permissions` 数组（从启用角色的菜单权限码派生）
4. 前端存入 `accessStore`
5. 页面按钮通过 `v-access:code` 或 `hasAccessByCodes` 控制显示
6. 后端控制器通过 `[RequirePermission("...")]` 校验：满足 `admin` 角色或携带匹配的 `permission` 声明才允许访问

## 权限码命名规范

```
模块:资源:操作
```

示例：

| 权限码 | 说明 |
| ---- | ---- |
| `dashboard:view` | 查看仪表盘 |
| `system:user:list` | 查看用户 |
| `system:user:create` | 创建用户 |
| `system:user:update` | 更新用户 / 分配角色 / 解锁 |
| `system:user:delete` | 删除用户 |
| `system:role:list` / `system:role:create` / `system:role:update` / `system:role:delete` | 角色管理 |
| `system:menu:list` / `system:menu:create` / `system:menu:update` / `system:menu:delete` | 菜单管理 |
| `system:dept:list` / `system:dept:create` / `system:dept:update` / `system:dept:delete` | 部门管理 |
| `system:dict:list` / `system:dict:create` / `system:dict:update` / `system:dict:delete` | 字典管理 |
| `system:audit:list` / `system:audit:clear` | 操作日志查询 / 清理 |
| `system:notification:create` / `system:notification:list` / `system:notification:delete` | 通知公告管理 |
| `system:file:list` / `system:file:upload` / `system:file:delete` | 文件管理 |
| `system:online:list` / `system:online:force-offline` | 在线用户查询 / 强制下线 |

## 前端使用

### 指令方式

```vue
<a-button v-access:code="'system:role:create'">新增</a-button>
```

### 函数方式

```vue
<Button v-if="hasAccessByCodes(['system:role:update'])">编辑</Button>
```

## 数据权限

数据权限通过角色 `DataScope` 字段控制，在 Service 层自动过滤用户、部门、在线用户与操作日志等数据，前端无需处理。

| 值 | 说明 |
| ---- | ---- |
| `All` | 全部数据 |
| `Dept` | 本部门数据 |
| `DeptAndChild` | 本部门及下级部门 |
| `Self` | 仅本人数据 |
| `Custom` | 自定义部门（`RoleDataScopeDepts`） |

多角色时取最宽松的范围；管理员角色（`admin`）默认数据范围为 `All`。
