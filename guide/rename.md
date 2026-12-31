# 项目重命名

## 1. 为什么需要重命名

从模板仓库复制代码后做二次开发时，通常要把 `Chet.Admin` 改造成自己的产品名。需要替换的位置包括：

- C# namespace、`AssemblyName`、`RootNamespace`、`.csproj` 与 `.slnx` 文件名
- 文件夹名（`Chet.Admin.Api`、`Chet.Admin.Application` 等）
- 配置：数据库文件名、Redis 前缀、JWT Issuer/Audience、前端 `VITE_APP_NAMESPACE` / `VITE_APP_TITLE`
- 文档、Docker 镜像名、GitHub 仓库路径、`package.json` 名称等

`ChetAdmin` 是 `Chet.Admin` 的子串，简单全文替换会破坏命名。项目内置零依赖重命名工具 `tools/chet-rename`，可一键完成所有改名并自动编译校验。

## 2. 工具位置与依赖

```
tools/chet-rename/
├── bin.mjs              # 入口脚本
├── package.json
├── src/
│   ├── names.js         # 命名风格派生
│   ├── fs.js            # 文件系统操作
│   ├── validate.js      # 编译校验
│   └── log.js           # 彩色日志
└── test/                # 测试（node --test）
```

- **零依赖**：纯 Node.js 内置模块，无需 `npm install`
- **Node 18+**、**.NET SDK 10**（编译校验）、**git**（工作区检查与回滚提示）
- 仅处理文本文件和文件/文件夹名称，自动跳过 `node_modules`、`bin`、`obj`、`.git`、`dist` 等目录，以及 `pnpm-lock.yaml` 等锁文件

## 3. 命名风格派生

只需输入一个 PascalCase 项目名与 GitHub 仓库地址，工具自动派生所有命名风格：

| 字段 | 示例（输入 `MyApp.Admin`、`mycompany/MyApp.Admin`） |
| ---- | ---- |
| `pascal` | `MyApp.Admin` |
| `display` | `MyApp Admin` |
| `kebab` | `myapp-admin` |
| `pascalNoDot` | `MyAppAdmin` |
| `githubUser` / `github` | `mycompany` / `mycompany/MyApp.Admin` |

含点号的名字在 namespace 中保留点号，在展示名中变空格，在 kebab-case 中变连字符。工具按 token 长度降序替换（长 token 优先），并按「先改文件内容、再改文件名、最后改文件夹（叶子优先）」执行，避免引用断裂。

## 4. 使用方法

### 4.1 第一步：fork 并 clone 仓库

```bash
git clone https://github.com/yourname/Chet.Admin.git MyApp.Admin
cd MyApp.Admin
```

> ⚠️ 不要在原始 `Chet.Admin` 仓库上直接执行，应在复制出的新仓库中运行。

### 4.2 预览（推荐）

```bash
node tools/chet-rename/bin.mjs --dry-run --name MyApp.Admin --github mycompany/MyApp.Admin
```

`--dry-run` 不写入任何文件，只打印命名映射预览、待修改文件数量与匹配数，以及将要重命名的文件 / 文件夹清单。

### 4.3 执行重命名

**交互式（推荐）**：

```bash
node tools/chet-rename/bin.mjs
```

按提示输入项目名与 GitHub 仓库地址，展示映射预览，二次确认后执行；执行前若工作区有未提交更改会中止并提示先提交或暂存；`dotnet build` 失败时可选择一键回滚。

**非交互式**：

```bash
node tools/chet-rename/bin.mjs --name MyApp.Admin --github mycompany/MyApp.Admin
```

常用参数：

| 参数 | 说明 |
| ---- | ---- |
| `--name <PascalName>` | 新项目名（如 `MyApp.Admin`） |
| `--github <user/repo>` | 新 GitHub 仓库路径（如 `mycompany/MyApp.Admin`） |
| `--dry-run` | 仅预览，不写入 |
| `--yes` | 跳过确认（自动化环境） |
| `--force` | 工作区有未提交更改时仍继续 |
| `--no-build` | 跳过执行后的 `dotnet build` 校验 |

脚本依次完成：

1. 分析并替换所有文件内容（namespace、配置、文档、`.env`、`.svg`、测试快照等）
2. 重命名文件（`.csproj`、`.slnx`、`.db` 等）
3. 重命名文件夹（从最深层向根目录）
4. 运行 `dotnet build` 校验（失败返回非零退出码并提示回滚命令）

## 5. 验证

### 后端编译与启动

```bash
dotnet build apps\admin-api\MyApp.Admin.slnx
cd apps/admin-api
dotnet run --project .\src\MyApp.Admin.Api\MyApp.Admin.Api.csproj
```

访问 `http://localhost:5000/swagger`，Swagger 标题应显示为新项目名。

### 前端启动

另开终端：

```bash
cd apps/admin-web
pnpm install
pnpm dev:antd
```

访问 `http://localhost:5666/`，标题应显示为新展示名，登录页与接口正常。

## 6. 常见问题

- **为什么不能直接全文替换？**：`ChetAdmin` 是 `Chet.Admin` 的子串，直接替换会破坏 `ChetAdmin:` / `ChetAdmin` 等命名，工具按派生 token 长度降序替换。
- **重命名后前端仍显示旧标题？**：检查 `apps/admin-web/apps/web-antd/.env` 中的 `VITE_APP_NAMESPACE` 是否已替换；清空浏览器 localStorage 后重试。
- **数据库找不到？**：重命名会修改数据库文件名，删除旧 `.db` 后重启即可重新创建并写入种子数据。
- **执行失败如何回滚？**：工具在执行前检测 Git 工作区状态，失败时可选择自动回滚（`git reset --hard HEAD && git clean -fd`），或手动执行该命令恢复。

更多细节见 [系列文章：项目重命名](/articles/19-rename)。
