# 字典管理

## 功能特性

- 字典 CRUD（类型 + 字典项，树形结构：`ParentId=0` 为字典类型，子项挂在父级下）
- 前端 `useDict` 组合式函数联动业务表单
- 前端内置缓存（重复请求不重复调用）
- 预置字典：`menu_type`（菜单类型）、`status`（状态）、`user_status`（用户状态）、`gender`（性别）、`yes_no`（是否）
- 分页查询支持 `keyword`、`dictType` 过滤

## 后端接口

基础路径 `/api/v1/dictionaries`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/dictionaries` | 全部字典 | `system:dict:list` |
| GET | `/dictionaries/paged` | 分页查询（`keyword`、`dictType`） | `system:dict:list` |
| GET | `/dictionaries/type/{dictType}` | 按类型获取字典项 | `system:dict:list` |
| GET | `/dictionaries/code/{code}` | 按类型编码获取启用子项（`useDict` 调用） | `system:dict:list` |
| GET | `/dictionaries/{id}` | 字典详情 | `system:dict:list` |
| POST | `/dictionaries` | 创建字典 | `system:dict:create` |
| PUT | `/dictionaries/{id}` | 更新字典 | `system:dict:update` |
| DELETE | `/dictionaries/{id}` | 删除字典 | `system:dict:delete` |

## 前端使用

使用 `useDict` 组合式函数从后端字典接口加载选项：

```ts
const { options, loading } = useDict('user_status');
// options → [{ label: '启用', value: '1' }, { label: '禁用', value: '0' }]
```

在表单 schema 中动态注入：

```ts
const formSchema: VbenFormSchema[] = [
  { component: 'Select', fieldName: 'status', label: '状态',
    componentProps: { options: [] } },
];

formApi.updateSchema([
  { fieldName: 'status', componentProps: { options: options.value } },
]);
```

`useDict` 内置缓存，重复调用同字典不会重复请求。

## 预置字典

| 字典编码 | 说明 | 子项示例 |
| ---- | ---- | ---- |
| `menu_type` | 菜单类型 | Directory/Menu/Button |
| `status` | 状态 | 1 启用 / 0 禁用 |
| `user_status` | 用户状态 | 1 启用 / 0 禁用 |
| `gender` | 性别 | 1 男 / 2 女 / 0 未知 |
| `yes_no` | 是否 | 1 是 / 0 否 |
