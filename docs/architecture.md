# IfaceForge 架构导读

**桌面与 CLI 如何共享一份目录，扫描器怎样从 Git 文件得到可追溯的能力记录？**

![架构图。桌面经 IPC 进入主进程，与 CLI 共享本地服务。任务引擎分派扫描、版本和协议操作，项目数据独立存储。](assets/architecture.svg)

[运行边界](#运行边界) · [扫描路径](#扫描路径) · [协议与执行](#协议与执行) · [存储布局](#存储布局) · [依赖地图](#依赖地图) · [修改指南](#修改指南)

## 运行边界

| 从哪里进入 | 经过哪些模块                                                | 由谁负责                                                                                                                     |
| ---------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 桌面窗口   | `web/client.ts` → `desktop/preload.cjs` → `desktop/main.ts` | React 渲染界面。沙箱通过预加载桥调用受限方法，主进程处理文件对话框、剪贴板和系统操作。                                       |
| 终端与 AI  | `cli/main.ts` → `cli/commands.ts`、`cli/workspace.ts`       | 解析参数、选择项目并格式化结果。后台任务走共享服务，本地命令也可直接使用 `Workbench`。                                       |
| 共享任务   | `desktop/service-client.ts` → `service.ts` → `engine.ts`    | 按用户和数据目录定位本地服务。Windows 使用命名管道，其他平台使用 Unix 套接字。服务校验令牌、限制报文大小并管理任务生命周期。 |
| 项目业务   | `app/workbench.ts` → `app/`、`protocols/`、`storage/`       | 在已解析的项目范围内查询目录、运行测试、生成 Wiki 和管理快照。                                                               |

上表中的路径相对 [src](https://github.com/qq940500529/ifaceforge/tree/main/src)。跨进程请求与结果类型见 `desktop/protocol.ts`。`server/test-host.ts` 供浏览器测试使用。桌面应用无需单独部署 Web 服务。

## 扫描路径

以同一条 HTTP 路由同时出现在 OpenAPI 和 Express 中为例。

1. **选择范围**　`app/project.ts` 定位 Git 根，`app/config.ts` 读取扫描配置。`app/files.ts` 限制可读取的路径。工作区和提交使用不同的文件来源。
2. **分派任务**　`desktop/engine.ts` 把普通扫描交给 `scan-worker.ts`，把版本任务交给 `version-worker.ts`。进度和取消信号在任务与界面之间传递。
3. **提取证据**　`scanner/adapters.ts` 按文件调用解析器。`openapi.ts` 读取声明，`express.ts` 检查接收者的绑定，区分服务端路由和客户端调用。每个来源保留位置及定义。
4. **合并目录**　`scanner/model.ts` 定义观察记录和标识。`app/catalog.ts` 的 `mergeObservations` 将同一服务、方法和规范化路径的证据归到同一条目。打开「来源」可分别核对声明与实现。
5. **保存与消费**　扫描结果形成快照。解析诊断随结果返回，目录、版本对比和 Wiki 可以复用结果。扫描规则变化时需检查 `scannerVersion`，避免复用旧解析结果。

> **大仓库**　浏览分支、标签和网络图时只读取所需 Git 元数据。`app/git-history.ts` 和 `git-graph.ts` 负责历史与图形数据，`version-compare.ts` 按所选端点比较快照。无需切换当前分支或遍历每个提交做扫描。

## 协议与执行

| 操作         | 执行位置                                                        | 结果的含义                                                                     |
| ------------ | --------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| MCP 源码扫描 | `scanner/mcp-discovery.ts`、`mcp-python.ts`、`mcp-languages.ts` | 从配置、注册代码和协议证据推断能力。不会启动仓库程序，动态注册可能缺失。       |
| 隔离临时发现 | `protocols/mcp-sandbox.ts`、`mcp-relay.ts`                      | 通过 Docker 使用选定提交的只读快照和隔离网络。先检查镜像、启动器和目录兼容性。 |
| 本机临时发现 | `protocols/mcp-native.ts`、`mcp-process.ts`                     | 按当前用户权限运行已确认的启动命令。只对可信代码启用，检查退出码和清理状态。   |
| MCP 交互     | `protocols/mcp.ts`、`mcp-versions.ts`、`mcp-template.ts`        | 协商协议、分页列举能力、展开资源模板。工具调用和资源读取需要单独执行。         |
| HTTP 与测试  | `app/api.ts`、`protocols/http.ts`、`app/runs.ts`                | 从接口定义构造请求，执行断言并形成运行记录。真实请求可能修改目标系统。         |

服务成功退出只说明清理完成。判断发现是否成功还需查看握手、能力列表和诊断。详见 [MCP 使用指南](mcp.md) 和 [兼容范围](compatibility.json)。

## 存储布局

```text
Git 工作树                         应用数据目录
├── .ifaceforge.json  可选配置      ├── projects.sqlite       项目登记
└── 源码、声明与技能                ├── .ipc-token            本地通信凭据
                                   └── projects/<id>/
                                       └── workbench.sqlite  项目记录
```

`storage/projects.ts` 通过路径和文件系统标识识别项目。`storage/database.ts` 校验数据库标识和版本，`storage/repository.ts` 封装记录访问。`app/maintenance.ts` 管理备份与恢复，`app/wiki.ts` 处理预览、人工说明和导出。共享报告前应检查导出的路径及内容，切勿附带通信凭据。

| 平台    | 默认数据目录                                                              |
| ------- | ------------------------------------------------------------------------- |
| Windows | `%LOCALAPPDATA%\IfaceForge`                                               |
| macOS   | `$HOME/Library/Application Support/IfaceForge`                            |
| Linux   | `$XDG_DATA_HOME/ifaceforge`，未设置时使用 `$HOME/.local/share/ifaceforge` |

测试和自动化可以设置 `IFG_DATA_HOME` 指向单独目录。需要共享任务的桌面与终端应使用相同的数据目录。

## 依赖地图

**运行时**　Git 提供工作树、引用与提交对象，Node.js 提供进程、线程、文件系统和 `node:sqlite`。Docker 仅用于隔离执行。项目声明与精确解析版本分别见 [package.json](https://github.com/qq940500529/ifaceforge/blob/main/package.json) 和 [package-lock.json](https://github.com/qq940500529/ifaceforge/blob/main/package-lock.json)。

| 职责                    | 直接依赖                                                             | 选用与维护要点                                                                      |
| ----------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| JavaScript / TypeScript | `@babel/parser`、`@babel/traverse`                                   | 从语法树追踪导入、别名和作用域。升级后验证路由识别与变量遮蔽。                      |
| Python                  | `@lezer/common`、`@lezer/python`                                     | 读取语法节点、常量、条件分支及 MCP 装饰器。注意下标与切片的节点结构。               |
| 多语言语法              | `web-tree-sitter`、`@repomix/tree-sitter-wasms`、`tree-sitter-wasms` | 按语言加载 WASM 语法。运行时和两套语法包须一起验证，当前保留兼容的 0.25.10 运行时。 |
| 文件与配置              | `minimatch`、`yaml`、`jsonc-parser`、`smol-toml`                     | 匹配扫描范围并解析多种声明格式。文件访问还受路径检查约束。                          |
| 契约与模板              | `ajv`、`ajv-formats`、`uri-template`                                 | 校验 JSON Schema、格式和资源模板参数。                                              |
| MCP 双向角色            | `@modelcontextprotocol/client`、`@modelcontextprotocol/server`       | 客户端对接被测服务，服务端支持 `cli/guide-server.ts` 提供只读开发指南。             |

**界面、构建与验证**　以下包在开发阶段安装。React 等前端代码经过 Vite 打包后随桌面应用分发。

| 阶段     | 直接依赖及工具                                                                                                    | 产出                                                                                 |
| -------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 界面     | `react`、`react-dom`、`antd`、`react-markdown`、`remark-gfm`                                                      | 双语组件与支持表格、任务列表的 Markdown 视图                                         |
| 编译     | `typescript`、`vite`、`@vitejs/plugin-react`、`@types/node`、`@types/react`、`@types/react-dom`、`@types/express` | Node 模块与静态渲染资源                                                              |
| 桌面发行 | `electron`、`electron-builder`、`electron-builder.yml`                                                            | Windows 安装程序、macOS DMG 和 Linux 安装包。`scripts/package.mjs` 另行构建 CLI 包。 |
| 测试服务 | `express`、`@modelcontextprotocol/node`、`zod`、FastAPI、Uvicorn                                                  | 本机 HTTP 和 MCP 测试服务，Python 版本锁定见 `fixtures/fastapi/requirements.txt`     |
| 质量检查 | `eslint`、`prettier`、`vitest`、`@playwright/test`                                                                | 静态检查、单元与集成测试、浏览器和真实桌面窗口操作                                   |

[发行附件](https://github.com/qq940500529/ifaceforge/releases/latest) 中的 `sbom-*.json` 按平台列出 npm 生产依赖。检查构建工具或前端打包依赖时还应查看锁文件。`overrides` 对传递依赖施加版本约束，升级打包工具时应复核这些约束能否移除。

## 修改指南

| 要改什么            | 先看这里                                                                      | 最小验证路径                                                                           |
| ------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 新增扫描规则        | `scanner/adapters.ts` 和 `scanner/model.ts`                                   | 在 `tests/unit` 同时加入可识别、应排除和无法静态确定的输入，运行 `npm run test:unit`。 |
| 新增桌面与 CLI 操作 | `app/workbench.ts`、`desktop/protocol.ts`、`cli/commands.ts`、`web/client.ts` | 核对 IPC 白名单、参数、JSON 错误及双语界面，执行集成和桌面测试。                       |
| 变更协议执行        | `protocols/` 和 `app/runs.ts`                                                 | 验证成功、超时、取消、清理与诊断脱敏，隔离测试还需 Docker。                            |
| 更改存储或发行      | `storage/`、`scripts/`、`.github/workflows/verify.yml`                        | 检查备份恢复、升级、安装后 CLI 与桌面版本一致性。                                      |

[构建与验收](release.md) · [CLI 参考](cli.md) · [AI 调用指南](cli-agent.md) · [参与贡献](https://github.com/qq940500529/ifaceforge/blob/main/CONTRIBUTING.md)
