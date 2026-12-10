# Lite Recipe 速查（高频单步）

> 命中「核心流程已判定为 lite、直接照抄执行」的高频单步操作。参数以 `esign <command-path> --help` 为准；通用规范见 [_common/conventions.md](_common/conventions.md)。

| 意图 | 一条命令 |
|------|---------|
| 抽取正文（本地文件） | `esign document extract-contract-body --file '<文件的真实可访问路径>'` |
| 抽取正文（平台已选文件） | `esign document extract-contract-body --file-key '<真实fileKey>'` |
| 待我签署 | `esign process list --doc-query-type 5 --process-status-list 2 --format json` |
| 我发起的合同 | `esign process list --doc-query-type 1 --format json` |
| 托管信息 | `esign contract custody-check --format json` |
| 分享链接 | `esign contract share-link --process-id '<真实processId>'` |
| 待我审批 | `esign approval list --query-type 3 --format json` |
| 查询文件或模板发起可用的审批流 | `esign approval template available --format json`，查指定模板绑定时加 `--flow-template-id '<真实模板ID>'` |
| 查流程状态 | `esign contract qa context --process-id '<真实processId>' --format json` |
| 流程内文件 | `esign contract qa file --process-id '<真实processId>' --format json` |
| 合同查看／签署入口 | `esign process url --process-id '<真实processId>'` |
| 审批入口 | `esign approval url --approval-code '<真实approvalCode>'` |
| 模板候选 | `esign template select --flow-template-name '<关键词>' --page-num 1 --page-size 50 --format json` |
| 模板候选 | `esign template select --format json` |
| 模板详情（角色与填写项） | `esign template detail --template-id '<真实flowTemplateId>'`（无 `--format` 参数，直接调用） |
| 合同详情（签署方与文件） | `esign contract detail --process-id '<真实processId>'`（无 `--format` 参数，直接调用） |
| 检查 CLI 更新 | `esign update check`，有新版本时 `esign update`（升级后验证 `esign --version` 再继续原任务） |
| 查询命令 | `esign -h` 逐层查看；查无所需命令时用 `esign command-tree tree --all` 核对完整命令树，仍无则 `esign update check` 检查并升级后重试 |
| 流程文件下载地址 | `esign process download --process-id '<真实processId>'` |
| 保存流程文件到指定目录 | `esign process download --process-id '<真实processId>' --output-dir '<目标目录>'`，按[下载流程文件](../products/manage/process.md)核实落盘结果 |

## 返回容器速查

| 命令 | 记录所在位置 |
|------|-------------|
| `process list` | `data.ProcessList`，总数 `data.Total` |
| `approval list` | `data.List`，总数 `data.Total` |
| `template select` | **顶层对象** `{"total":N, "templates":[{flowTemplateId, flowTemplateName, initiatorName, …}]}`；空匹配为 `{"total":N, "templates":[]}` |
| `template list` | **顶层对象** `{total, page, pageSize, templates: [{templateId, name, creator, status, …}]}`（无 `data` 包裹） |
| `contract detail` | **顶层直接是** `{signers, docs, basic, recipients, optLogs}`（无 `data` 包裹）；`basic` 含 `statusDesc`/`processId`/`name`，`signers` 含 `name`/`type`/`transactor`/`statusDesc` |
| `contract qa context` | `data` 下的 `{AccessScope, ApprovalNodes, ProcessTitle, SignParticipants, ProcessFiles, …}`；流程标题字段名是 `ProcessTitle`（不是 `processName`） |

- PowerShell 解析先合并完整 stdout 再 `ConvertFrom-Json`，不逐行匹配 JSON；单条记录与空数组 (`[]`、`total:0`) 均按整段返回处理。
- **列表与查询类命令显式 `--format json`**（`process list`／`approval list`／`template select`／`template list`／`approval template available` 等，以该命令 `--help` 是否列出 `--format` 为准）：`process list`／`approval list` 显式传 `--format text` 会输出宿主专用卡片指令（要求调用 `publish_artifact` 等平台工具），不要使用 text 模式，也不要把该指令文本转述给用户。`template detail`、`contract detail` 等不提供 `--format` 参数的命令直接调用、不追加该参数（追加会报 `unknown flag: --format`）。
- **翻页越过末页可能返回空列表且 `total` 为 0**（服务端在越界页不保留原总数），不能据此断言"没有数据"；从高页得到空结果且 `total` 为 0 时，先回查第 1 页核实再下结论。仅在第 1 页（默认筛选）即空且 `total` 为 0 时，才报告当前条件下无匹配。
- 模板轨命令的失败可能以 `{"success":false,…}` 且退出码 0 返回，判断成败以输出体 `success`/`Code` 字段为准，不单看退出码。
- **注意各命令顶层结构不同**：`template select` 和 `template list` 顶层是对象（含 total/templates，无 `data` 包裹）、`contract detail` 顶层是对象（无 `data` 包裹）、`process list` 和 `contract qa context` 的记录在 `data` 下。不要把所有命令统一按 `data.xxx` 取值——`data` 不存在的命令会取到 `null`，导致"命令成功但结果为空"的误报。
- `--doc-query-type` 等枚举参数：**只用已定义的枚举值**（见 [参数说明](../products/manage/parameters.md)）。非法枚举值会被 CLI 直接报错拦截或静默返回空列表，两种结果都不能当成"没有合同"的证据，不要凭空传值。
- 判断命令是否存在须匹配帮助中的完整 `Usage` 行；`esign api --help` 退出码为 0 但只显示根帮助，不作为该子命令存在的证据。
- 首次建稿可省略 `start`：`esign contract draft set` 不传 `--draft-id` 即新建草稿，回执返回新 `draftId`。

## 使用边界

- 本表供单步只读操作查阅。多步任务参考对应场景的推荐步骤，也可依据产品说明组合本表中的查询命令。
- 写操作（`esign contract draft submit --yes`／`process revoke`／`approval agree|refuse`／`batch-*`／`process batch`／`contract custody-import`／`process rush`／`process cooperation-rush`／`approval urge`／`auth logout --all`）不在速查内直接执行，须走 [SKILL.md](../../SKILL.md) 的「危险操作确认」门禁。
- 抽取正文须核对 `code == "0"` 且 `data.content` 非空；仅有文件列表、`fileKey` 或下载链接不代表已取得正文。
