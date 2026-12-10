# 场景通用规范

> 以下规则适用于各项能力及其[场景指南](../)。执行前的授权要求、操作确认和 `--format json` 的使用条件见[技能入口](../../../SKILL.md)。

## 批量与并行采集

| # | 规范 |
|---|------|
| 1 | 读取多份独立的合同或审批任务时，可用当前执行环境支持的方式并行查询，逐项记录结果。存在前后依赖时按序查询。 |
| 2 | 查询「全部」记录时，核对筛选范围，沿用相同的筛选条件和排序逐页查询，直至没有更多记录。 |
| 3 | 用户明确要求批量办理时，优先使用相应的批量命令。需要逐项办理时，按业务流程核对每项的操作与结果。 |
| 4 | 按用户给出的条件查询列表，复用结果中已有的字段。需要下一页、条件已变化或业务规则要求复查时，再次调用 `list`。 |

## 文件正文读取

- 本地可访问文件：`esign document extract-contract-body --file '<文件的真实可访问路径>'`。
- 已选平台文件：`esign document extract-contract-body --file-key '<真实fileKey>'`，取值来自 `esign contract qa file` 或文件列表，不依据名称或路径拼接。
- 两种方式择一，不重复调用；核对 `code == "0"` 且 `data.content` 非空后才作为正文，仅有文件列表、标识、下载链接或任务状态不代表已取得正文。
- 抽取产物按本轮独立工作目录保存（如 `source.txt`／`base.txt`／`compare.txt`），每份文件独立目录，不覆盖原文件、不混用旧文件。

## 字段术语与 ID 传递

> 列表返回 JSON 后，必须提取下表字段传给后续命令；禁止用其他字段替代。

| 标识 | 来源 | 传递给 |
|------|------|--------|
| `fileKey` | `esign contract qa file`／文件列表 | `esign document extract-contract-body --file-key`（本地路径用 `--file`） |
| `processId` | `esign process list` | `process url --process-id`、`process revoke --process-id`、`process download --process-id`（多个逗号拼接）、`process batch --process-ids`（每个 ID 一个参数）、`approval list --process-id` |
| `approvalCode`、`taskId` | `esign approval list` | `esign approval url` 只传 `--approval-code`。`esign approval agree` 和 `esign approval refuse` 同时传 `--approval-code` 和 `--task-id`。批量审批将两者写入 `--operate-data`。 |
| `draftId` | `esign contract draft start` 或创建草稿的 `esign contract draft set` | 同一入口的 `set --draft-id`、`submit --draft-id` |
| `flowTemplateId` | `esign template select` | `esign template detail --template-id`、`esign contract draft set --template-id`，查询绑定审批用 `esign approval template available --flow-template-id` |
| `dedicatedCloudId` | `esign process list` | 批量下载前校验云归属（全空或同一非空才允许） |

**ID 边界硬约束**：

- `processId` 与 `approvalCode + taskId` 是两类标识，不得互换；从合同进入审批须用 `approval list --process-id` 取得真实任务，不把 `processId` 当审批 ID，也不按同名猜任务。
- `--process-id`（下载／撤回，单个或逗号拼接）与 `--process-ids`（批量签署与批量归档，每个 ID 一个参数）不可混用。
- 内部 ID、编码、命令与日志只保存在执行上下文，不展示给普通用户；名称只用于核对已有对象，不能据名称编造路径、流程 ID 或文件标识。
- 切换账号、企业或环境后，旧身份下的 `fileKey`／流程／草稿／审批对象不能直接跨身份复用。

## 合并相关问题

按[提问与答案处理规则](../../_common/question-rules.md)核对当前任务缺少的信息。可以独立回答的问题一并询问，取决于前一个答案的问题等前提明确后再问。各场景需要用户决定的事项见对应指南和产品说明。自行组合步骤时也遵循本规则，省去额外的「是否开始」或重复确认。
