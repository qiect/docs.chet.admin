---
description: 13 个核心功能模块的全景地图：认证、用户、角色、菜单、部门、权限、日志、通知等。
---

# 模块总览

本文档概述 Chet.Admin 各业务模块的功能特性、后端接口与前端页面。各模块的详细说明请参考左侧各模块页面。

## 1. 模块清单

| 模块 | 路由 | 后端控制器 | 前端页面 |
| ---- | ---- | ---- | ---- |
| 认证登录 | `/auth/login` | Identity：`AuthController` | `_core/authentication` |
| 用户管理 | `/system/user` | Identity：`UsersController` | `system/user` |
| 角色管理 | `/system/role` | Authorization：`RolesController` | `system/role` |
| 菜单管理 | `/system/menu` | Authorization：`MenusController` | `system/menu` |
| 部门管理 | `/system/department` | Organization：`DepartmentsController` | `system/department` |
| 字典管理 | `/system/dictionary` | SystemSettings：`DictionariesController` | `system/dictionary` |
| 仪表盘 | `/dashboard` | SystemSettings：`DashboardController` | `dashboard` |
| 操作日志 | `/system/audit-log` | Audit：`AuditLogsController` | `system/audit-log` |
| 通知公告 | `/system/notification` | SystemSettings：`NotificationsController` | `system/notification` |
| 文件上传 | `/system/file` | Files：`FilesController` | `system/file` |
| 在线用户 | `/system/online-user` | Identity：`OnlineUsersController` | `system/online-user` |
| 个人中心 | `/profile` | Identity：`AuthController` | `_core/profile` |

> 后端控制器位于 `Chet.Admin.Api/Modules/<Module>/Controllers`。所有业务接口基础路径为 `/api/v1`，统一返回 `ApiResponse` 包装；详细清单见 [接口清单](/backend/11-api-endpoints)。

## 2. 各模块核心能力

| 模块 | 核心能力 |
| ---- | ---- |
| **认证登录** | 登录、刷新令牌、图形验证码、登录失败锁定、注销/改密/强制下线令牌吊销、密码过期强制改密（无公开自助注册） |
| **用户管理** | 用户 CRUD、密码策略校验、分配角色、解锁、数据权限过滤、头像上传 |
| **角色管理** | 角色 CRUD、菜单分配（含按钮权限）、数据权限范围（5 种） |
| **菜单管理** | 菜单 CRUD、树形展示、我的菜单树、动态路由生成 |
| **部门管理** | 部门 CRUD、树形结构、数据权限基础 |
| **字典管理** | 字典 CRUD、`useDict` 组合式函数联动业务表单 |
| **仪表盘** | 统计卡片、SVG 趋势图、最近操作记录 |
| **个人中心** | 资料修改、密码修改、头像上传 |
| **操作日志** | 中间件自动记录写操作、分页查询、清理 |
| **通知公告** | 全局公告、个人通知、未读计数、标记已读 |
| **文件上传** | 本地存储、上传 / 下载 / 删除、10MB 限制、扩展名白名单与文件头签名校验 |
| **在线用户** | 登录追踪、强制下线 |

## 3. 权限码总览

| 模块 | 权限码 |
| ---- | ---- |
| 仪表盘 | `dashboard:view` |
| 用户 | `system:user:list`、`system:user:create`、`system:user:update`、`system:user:delete` |
| 角色 | `system:role:list`、`system:role:create`、`system:role:update`、`system:role:delete` |
| 菜单 | `system:menu:list`、`system:menu:create`、`system:menu:update`、`system:menu:delete` |
| 部门 | `system:dept:list`、`system:dept:create`、`system:dept:update`、`system:dept:delete` |
| 字典 | `system:dict:list`、`system:dict:create`、`system:dict:update`、`system:dict:delete` |
| 审计日志 | `system:audit:list`、`system:audit:clear` |
| 通知公告 | `system:notification:create`、`system:notification:list`、`system:notification:delete` |
| 文件 | `system:file:list`、`system:file:upload`、`system:file:delete` |
| 在线用户 | `system:online:list`、`system:online:force-offline` |

## 4. 相关文档

- [认证登录](/modules/auth)
- [用户管理](/modules/user)
- [角色管理](/modules/role)
- [菜单管理](/modules/menu)
- [部门管理](/modules/department)
- [字典管理](/modules/dictionary)
- [权限管理](/modules/permission)
- [操作日志](/modules/audit-log)
- [通知公告](/modules/notification)
- [文件上传](/modules/file-upload)
- [在线用户](/modules/online-user)
