# 发起与管理场景

> 下表列出常见场景和推荐步骤。按[发起与管理能力](../products/manage.md)的要求，结合当前任务选用。并行处理、分页和 ID 传递见[通用规范](_common/conventions.md)。

| 场景 | 推荐步骤 |
|--------|-------------------|
| manage-classify | 1. 「签合同」明确指向新发起还是已有流程时直接选分支；无法判断只澄清这一点，不默认新建流程<br>2. 新发起 → [发起流程](#发起流程create-flow)；查合同／待我签署／列表进度／查看填写／签署入口／下载／撤回 → [处理流程](#处理流程process)；托管／分享链接／签署方收集／催办 → [合同生命周期](#合同生命周期contract-lifecycle)；待我审批／审批历史／同意拒绝／审批催办／可用审批模板 → [审批](#审批approval)<br>3. 「驳回」按真实审批任务处理，不扩写为拒签或作废；「作废」不能解释为撤回<br>4. 仅咨询方法、要求方案或明确暂不执行时，不调用业务命令 |
| manage-create-flow | 1. 文件发起按[文件选择规则](../products/manage/files.md)取得文件引用和签署名单。模板发起按[模板发送规则](../products/manage/create-workflow.md#模板发送)核对所选模板、角色、绑定文件及填写控件。要求整批一次提交时，先核实当前 CLI 是否支持<br>2. 用 `esign contract draft set` 写入文件或模板、完整签署方及设置，见[草稿命令](../_common/cli.md#创建与设置草稿)。如用户要求发起前预填正文，先核实[填写能力](../_common/cli.md#带填写项的模板)<br>3. 用 不带 `--yes` 的 `esign contract draft submit` 核对当前内容，需要审批时查询[草稿审批候选](../_common/cli.md#草稿审批候选)。信息齐全、检查通过且用户确认本次配置后，加 `--yes` 提交<br>4. 按[发起恢复](../products/manage/create-recovery.md)核对每份合同的正式流程、签署方和文件 |
| manage-process | 1. 查询：`esign process list`（常用 `--doc-query-type`／`--process-status-list`／`--title`／`--contract-no`／`--page-num`／`--page-size`）；待我签署 `--doc-query-type 5 --process-status-list 2`，我发起的 `--doc-query-type 1`，明确查全部 `--doc-query-type 0`<br>2. 保留 `processId`／`processName`／`processStatus`／`processStatusDesc`／`operations`／`dedicatedCloudId`；内部 ID 只存上下文，不展示给用户；成功空结果用文字说明，当前页空但 `total>0` 提示调整页码<br>3. 单个流程打开／查看／填写／签署：`esign process url --process-id '<processId>'`；未取得 URL 时返回流程名或业务编号并提示到系统打开，不拼链接<br>4. 撤回：仅当状态为 `填写中`／`签署中`／`合同审批中` 且 `operations` 含 `revoke` 才执行 `esign process revoke --process-id '<processId>' --revoke-reason '<撤回原因>'`；原因必填且绑定当前 processId<br>5. 下载：每个流程 `operations` 须含 `download`；批量下载校验 `dedicatedCloudId`（全空或同一非空才允许），多个 ID 用英文逗号拼进同一个 `--process-id`（不是 `--process-ids`），返回 `下载地址：<URL>`／任务中心地址／`failReason`<br>6. 批量签署：完整选中范围放同一次 `esign process batch --process-ids '<id1>' --process-ids '<id2>'`，每个 ID 一个参数；禁止逐份调 `process url`、禁止按单个 ID 循环调 `process batch`；成功只交付一个真实 `redirectUrl` |
| manage-approval | 1. 查询：`esign approval list`（常用 `--query-type`／`--approval-type`／`--approval-name`／`--contract-no`／`--process-id`／`--page-num`／`--page-size`）；待我审批 `--query-type 3`，审批历史 `--query-type 4`，我发起 `--query-type 2`，我收到 `--query-type 1`<br>2. 按[审批流程](../products/manage/approval.md)核对查询结果。全部待我审批任务为空时说明截至查询时的状态。筛选结果为空时说明已查范围及可调整的条件。`total>0` 但当前页为空时提示调整页码。保留 `approvalCode`／`taskId`／名称／类型／状态／流程ID／合同编号／操作项供「第 N 条」指代<br>3. 访问入口：`esign approval url --approval-code '<approvalCode>'`；未取得 URL 时给可识别审批名称或业务编号<br>4. 单条同意：用户明确「无意见」时 `esign approval agree --approval-code '<code>' --task-id '<taskId>' --reason '无'`（不是省略或空值）；单条拒绝 `esign approval refuse --approval-code '<code>' --task-id '<taskId>' --reason '<驳回原因>'`（原因必填）<br>5. 批量：`esign approval batch-agree --operate-data '[{"approvalCode":"<code1>","taskId":"<id1>"}]' --remark '<意见或"无">'`；`batch-refuse` 同理，`--remark` 传驳回原因<br>6. 不统一前置 `approval will`；目标、范围及必填信息齐备后直接提交，由服务端决定认证；已明确需认证的任务改给真实审批入口，不再无认证提交 |
| manage-contract-lifecycle | 1. 托管：只读 `esign contract custody-check`；导入 `esign contract custody-import --file-key '<真实fileKey>' --file-name '<文件名>' --title '<合同名称>' --signers '<JSON>'`（`--file-name`、`--title` 各限 95 字；个人 `accountName`+`account`+`subjectType:0`，企业 `subjectName`+`subjectType:1`）<br>2. 分享链接：`esign contract share-link --process-id '<processId>' [--expired-at '<毫秒时间戳>']`；生成链接不代表已签署<br>3. 签署方收集 `esign contract signer collect --signers '<JSON>'`（只整理展示信息，不发起签署）<br>4. 催办：签署 `esign process rush --flow-id-list '<flowId1>,<flowId2>' [--limit]`；填写 `esign process cooperation-rush --cooperation-id '<id>' --cooperationer-id '<id>'`（协作 ID 无 CLI 查询入口，仅用户提供完整标识时执行）；均为对外写操作，须用户明确请求，成功后不承诺对方一定处理 |
| manage-followup | 1. 切换账号／企业／环境后清除旧列表指代、待执行动作、原因意见绑定、认证与批量结果上下文，再查询<br>2. 写操作结果不明或连接中断时通过只读能力核查，不盲目重放；部分成功分别报告实际成功、失败、未知及待处理对象<br>3. 业务已成功但展示失败时只重试展示或输出文本，不再次提交业务<br>4. 用户取消后清除待执行动作，不继续认证后的旧操作<br>5. 选定合同后可将真实流程／文件引用、原问题、来源及已读范围交给包内摘要／比对／审查／问答能力；不传凭据、不声称已读取正文 |

## 发起流程（create-flow）

- 用户要求在模板发起前写入金额、手机号或地址时，先按[带填写项的模板](../_common/cli.md#带填写项的模板)核对草稿能力。需要改由参与方手动填写时，先确认用户同意这种发起方式。
- **发送确认的三个独立条件**：信息完整、用户授权、草稿检查通过，**不能互相代替**。用户一句「帮我发合同」不覆盖尚未选定的文件或未知签署人；命令返回的「请确认」业务文字也不是用户同意。
- 有缺项时用**同一份发送信息**引导补充，而不是先取得一句「确认发送」再发送发现缺项；已知缺项在调用前补齐，服务端检查只负责剩余真实业务校验。
- 用 `esign contract draft set` 在原草稿上写回完整配置后，执行不带 `--yes` 的 `esign contract draft submit` 检查。信息齐全、检查通过且用户确认当前配置后，加 `--yes` 提交。模板草稿按 `docTemplateMode` 选择模式：`NORMAL` 一律 `--mode direct`（含带填写变量的模板）；`EMPTY` 或未返回模式且带变量才默认 auto；文件发起不加 mode。
- 文件／模板／签署人集合变化或后台产生用户未见的配置变化后，**重新展示当前完整发送信息**，不沿用旧确认；用户精确补齐并说「其他不变，可以发」且实际结果无差异时，可按该授权直接发送，不再重复确认。

## 处理流程（process）

- **撤回双校验**：状态 ∈ {`填写中`／`签署中`／`合同审批中`} **且** `operations` 含 `revoke` 才执行；`--revoke-reason` 必填且绑定当前 `processId`。「作废」不当撤回试探。
- **下载**：每个流程 `operations` 须含 `download`；批量下载 `dedicatedCloudId` 须全空或同一非空；多 ID 用英文逗号拼进同一个 `--process-id`（**不是** `--process-ids`）。
- **批量签署**：整批放同一次 `process batch`，每个 ID 一个 `--process-ids`；禁止逐份 `process url`、禁止按单个 ID 循环；成功只交付一个真实 `redirectUrl`。
- 空结果区分「无数据」与「当前页空但 `total>0`」；内部 ID 只存上下文不展示；未取得 URL 不拼链接。

## 审批（approval）

- **认证不前置**：不统一前置 `approval will`，也不要求先取 `NeedAuth=false`；目标、范围、必填信息齐备后直接提交，由服务端决定认证。仅当服务端实际返回或先有有效查询明确需认证时才进认证分支；账号登录或口头确认不能替代意愿认证。
- 单条同意：用户明确「无意见」时 `--reason '无'`（**不是省略或空值**）；拒绝 `--reason '<驳回原因>'` 必填。
- 批量用 `--operate-data` 传 `[{approvalCode, taskId}]`、`--remark` 传意见或驳回原因；`total>0` 但当前页空不得说没有待审批。
- 新合同需要审批时：模板发起核对流程模板绑定的审批（未绑定审批的模板发起后直接进入签署），文件发起在完整草稿配置中指定审批模板。发起部门可按需指定。见[草稿审批候选](../_common/cli.md#草稿审批候选)。已有审批任务需要催办时，用户明确请求后执行 `esign approval urge --approval-code '<code>' [--approver-oid] [--contact]`。

## 合同生命周期（contract-lifecycle）

- **写操作须明确请求**：托管导入、分享链接、催办均为写操作，目标须为真实 `processId`／`flowId`；`processId` 缺失时先 `esign process list` 定位，不让用户填内部 ID。
- **确认码重试**：`DRAFT_SUBMIT_CONFIRM_REQUIRED`／`CONTRACT_TRANSFER_CONFIRM_REQUIRED`／`ARCHIVE_APPLY_CONFIRM_REQUIRED`／`APPROVAL_TRANSFER_CONFIRM_REQUIRED` 按 [SKILL.md](../../SKILL.md) 确认协议展示摘要，取得同意后带 `--yes` 重跑同一条命令，不静默重试。撤回、同意／拒绝审批、批量签署／审批、催办、托管导入等命令没有 CLI 确认门，也不返回确认码——必须在调用前完成用户确认，不要因为"没有确认码"当作已获授权。
- **时间单位**：分享链接 `--expired-at`、托管 `--contract-validity`／`--process-complete-time` 用毫秒时间戳。不混用。
- 托管导入时按[合同托管](../products/manage/contracts.md#合同托管)组织本次签署方的 `--signers`，`fileKey` 取自 `esign file upload` 的实际返回。
- **签署方收集**只整理卡片展示信息，不发起签署、不替代发送确认。
- 详情／分享链接／催办都不代表合同已签署或对方一定处理。

## 关键区分

- **发起 vs 管理 vs 审批**：发起创建新签署流程（`contract draft` 命令族）；管理查询和处理已有合同流程（`process` 命令族）；审批处理合同与用印审批任务（`approval` 命令族）。草稿、合同流程、审批任务和模板的真实标识与对象类型分别保存，不同列表的序号不能混用（见 [_common/conventions.md](_common/conventions.md)）。
- **文件发送 vs 模板发送**：文件发送用真实 `fileId`；模板发送先选模板再用真实模板 ID。用 `esign template select --format json` 查询模板候选，浏览模板不等于创建草稿或发起。
- 模板发起可追加明确指定的普通附件。用户要新增待签文件时，先核对所选模板能否包含该文件，再按[发起流程](../products/manage/create-workflow.md)处理。指定签章位置或签署顺序时，在草稿中设置后随发送信息确认。
- **单份签署 vs 批量签署**：明确只选一份用 `process url`；多份必须同一次 `process batch`、每个 ID 一个 `--process-ids`；不把当前页当全部，不自行剔除对象后用单份入口冒充批次成功。
- **发起确认 vs 查询/选择**：发送确认只能由用户对当前完整配置明确授权；查询结果或对象选择不替代发送确认。
- **撤回 vs 作废 vs 驳回**：撤回走 `process revoke`（状态与 `operations` 双校验）；「作废」不能当撤回试探；「驳回」按真实审批任务处理，不扩写为拒签。
- **认证前置 vs 服务端决定**：不统一前置 `approval will`，也不要求先取 `NeedAuth=false`；账号登录或口头确认不能替代意愿认证。
