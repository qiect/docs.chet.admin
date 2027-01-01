# 微服务版本

Chet.Admin 同时提供 **单体版**（本仓库对应的 Chet.Admin 主仓库）与 **微服务版** 两套模板。微服务版拆分为独立仓库维护，避免两套架构在同一仓库内互相干扰：

- 仓库地址：<https://github.com/qiect/Chet.Admin.Microservices>
- 官方文档：<https://qiect.github.io/docs.chet.admin.microservices/>
- 架构：YARP API 网关 + 7 个独立服务（`identity`、`authorization`、`organization`、`settings`、`notification`、`audit`、`files`），每个服务拥有独立解决方案、独立 SQLite 数据库与 EF Migrations、独立 Dockerfile 与测试
- 通信：同步内部接口（`/internal/*`，不经网关暴露）+ 异步事件（Outbox/Inbox + RabbitMQ，topic exchange `chet.events`）
- 前端：保留 `apps/admin-web`（Vben Admin 5.7），网关按单体旧路径前缀转发（`/api/v1/auth/**`、`/api/v1/roles/**`、`/api/v1/auditlogs/**` 等），接口契约与 `{ statusCode, success, message, timestamp, data }` 响应格式保持一致
- 能力对齐：验证码/登录锁定/刷新令牌轮换/强制改密、用户管理、在线用户与强制下线、角色/菜单/数据权限（All/Self/Dept/DeptAndChild/Custom）、部门、字典、仪表盘聚合、通知公告、审计日志、文件上传与静态 `/uploads` 托管

## 如何选择

| 场景 | 推荐 |
| --- | --- |
| 中小规模业务、快速交付、单团队维护、追求简单部署 | 单体版（本主仓库） |
| 需要独立扩缩容、服务隔离、多团队协作或多部署单元 | 微服务版 |

两套模板共用同一套前端接口契约与种子账号：

- 管理员：`admin@example.com / Admin@123`
- 普通用户：`user@example.com / User@123`

> 如果你从本仓库模板初始化自己的项目，重命名工具 `tools/chet-rename` 同样适用于单体版；微服务版的目录结构、启动方式与配置请以微服务仓库内 README 与文档为准。
