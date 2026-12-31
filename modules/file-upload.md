# 文件上传

## 功能特性

- 本地存储（`AppSettings:Storage:UploadsPath`，默认 `data/uploads`，GUID 命名）
- 上传 / 分页列表 / 详情 / 下载 / 删除
- 单文件最大 10MB
- 支持 15 种扩展名：`.jpg` `.jpeg` `.png` `.gif` `.bmp` `.pdf` `.doc` `.xls` `.ppt` `.docx` `.xlsx` `.pptx` `.txt` `.zip` `.rar`
- 服务端按扩展名推导 `ContentType`，并校验文件头签名（`.txt` 不允许包含 NUL 字节）
- 静态文件通过 `/uploads/{storedName}` 访问（带 `X-Content-Type-Options: nosniff`）
- 记录上传人、文件大小、MIME 类型

## 后端接口

基础路径 `/api/v1/files`。

| 方法 | 路径 | 说明 | 权限码 |
| ---- | ---- | ---- | ---- |
| GET | `/files` | 分页获取文件列表（`pageNumber`、`pageSize`、`keyword`，返回 `data = { items, total }`） | `system:file:list` |
| POST | `/files/upload` | 上传（`multipart/form-data` 字段 `file`） | `system:file:upload` |
| GET | `/files/{id}` | 获取文件信息 | `system:file:list` |
| GET | `/files/{id}/download` | 下载文件（返回原始文件流） | `system:file:list` |
| DELETE | `/files/{id}` | 删除文件（同时删除物理文件） | `system:file:delete` |

## 上传限制

- 单文件最大 10MB（`RequestSizeLimit(10MB)` 与服务内双重校验）
- 扩展名白名单与文件头签名双重校验，不匹配返回 400（“文件内容与扩展名不匹配”“不支持的文件类型”）
- 静态文件通过 `/uploads/{storedName}` 访问
