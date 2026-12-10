# CLI 文件与发送命令

本文件覆盖各能力的 CLI 取件与写操作命令：已选流程的文件获取、流程上下文与文件列表、取得选定文件正文、草稿／模板／发送。

仅为已明确的流程获取信息或取得已确定的文件；本文件不提供合同检索能力。用户上传文件直接进入对应能力流程；用户只要求解释命令时不执行。

业务调用使用执行环境提供的当前用户上下文。调用失败、无权限或环境不可用时，如实说明原因并停止受影响的操作，不扩大权限或切换身份。本地可访问文件无需执行本节。

参数取自用户已提供的真实标识、已有目标上下文或真实工具结果，使用参数数组或正确的 shell 转义，避免空格、单引号或含 `$` 的 fileKey 被解释为命令。Windows PowerShell 下经 `.cmd` 入口调用会丢失内联 JSON 的双引号，JSON 参数（`--docs`／`--participants`／`--options`／`--signers`／`--approval-tasks`／`--operate-data` 等）统一写入本地临时文件后以 `@<文件路径>` 传入，全部命令的 JSON 旗标均支持该写法；必须内联时 PowerShell 用反斜杠转义双引号（`'{\"k\":\"v\"}'`），或在 Bash 等可正确转义的环境执行。以下值是形态示例，运行时必须替换。

## 流程上下文与文件列表

```text
esign contract qa context --process-id '<真实processId>' --format json
esign contract qa file --process-id '<上下文中的真实processId>' --format json
```

前者用于状态及流程事实；后者用于文件元数据与角色，不是正文。按真实返回的文件容器和角色信息定位用户选定的合同文件及真实 `fileKey`，不假定固定字段一定存在，不假定所有响应都有相同容器，不自动补取独立附件。多个可能目标按当前能力的文件来源规则处理。

填写中的合同在问答命令里可能返回“合同不存在”。当前 CLI 提供 `esign contract detail --process-id '<真实processId>'` 时，可从 `basic`、`signers`、`docs` 核对同一流程的状态、参与人和文件。也可用 `esign process list --doc-query-type 0` 配合 `--title` 和同一个 `processId` 核对可见记录及 `operations`。仅在该条记录包含 `download` 操作时提供下载操作。

## 取得选定文件正文

```text
esign document extract-contract-body --file-key '<真实fileKey>'
```

- `fileKey` 使用文件列表或用户已有上下文中真实的值，不依据名称或路径拼接。
- 核对退出状态、`code == "0"` 及 `data.content` 非空；只有文件列表、标识或下载链接不等于已取得正文。
- 保留文件标识与已读正文的对应关系；同一任务已读取的同版本文件可复用，不重复抽取。
- 抽取失败、返回空正文或权限不足时不声称已取得正文，说明未完成文件获取并停止依赖该文件的问题；其他独立文件可以继续。
- 文件是否需要重新获取按当前能力的文件来源规则处理；取得后回到该能力主体步骤继续读取与业务分析，不要求用户重复上传。
- 权限失败、不可见或不存在时停止受影响操作，不以失败冒充空结果，不尝试其他身份。

CLI 能力未知或参数不兼容时查看对应命令 `--help`；版本检查以[会话预检](../../SKILL.md#命令发现)与命令缺失排障为限，不在每个命令前重复检查，也不因这两种情况以外的原因修改运行环境；如实反馈兼容性缺口。业务环境限制由部署方处理，不要求关闭 Agent 的执行隔离。命令返回结构不符合已知契约时，按实际输出核对，不能编造正文或字段。

## 草稿、模板与发送命令

仅在用户要求发送的范围内执行；当前身份、文件接入和展示见[执行规则](../products/manage/execution.md)。参数必须来自用户输入、真实文件或实际返回；JSON 使用序列化和参数数组或正确 shell 转义，不把姓名、文件名等拼成可执行代码。

### 创建与设置草稿

使用当前安装包公开的 `esign contract draft`。文件或模板已明确、确需准备发送且身份可用时，首次建稿可直接执行 `esign contract draft set`（不传 `--draft-id` 即新建草稿，回执返回新 `draftId`），省略单独的 `start`；沿用同一 ID 更新。已有本任务有效草稿时复用其 ID。每次 `set` 都按本次参数重建配置。只改邮箱或补审批，也要保留原文件或模板、完整签署名单、填写值、名称和其他已确认选项。用对应旗标组装，仅回读的状态、版本等字段留在回执中。

```text
esign contract draft start
esign contract draft set --draft-id '<实际draftId>' --docs '<签署文件数组>' --process-name '<合同名称>' --participants '<完整参与方数组>'
esign contract draft set --draft-id '<实际draftId>' --template-id '<所选模板ID>' --participants '<完整模板角色数组>'
```

- 文件发起的 `--docs` 使用上传返回的 `fileId`，可带 `fileName` 和 `order`。有文件时填写 `--process-name`；模板发起未传 `--process-name` 时合同名继承模板名，需要自定义名称时同样填写该参数。普通附件及签章定位见[签署文件设置](../products/manage/files.md)。
- `--participants` 中每个 `participantLabel` 唯一。个人使用 `participantSubjectType: 0`、`name` 和 `contact`。企业使用 `participantSubjectType: 1`、企业全称 `name`、经办人姓名 `contactName` 和经办人手机号或邮箱 `contact`。按用户要求在相应参与方设置 `signOrder`，同轮取相同值，不从名单的排列推断签署顺序。
- 模板发起按 `esign template detail` 返回的角色 ID 填 `participantId`，沿用固定成员。`instances` 非空的角色在该数组内传成员信息，该角色的外层省略 `name` 和 `contact`。同一份合同下的多个成员与分别发起多份合同见[模板发送](../products/manage/create-workflow.md#模板发送)。固定模板直接发起时，检查和提交均带 `--mode direct`。

### 草稿审批候选

1. 本次业务需要审批时，文件发起用 `esign approval template available --format json` 查询。模板发起加 `--flow-template-id '<所选流程模板ID>'` 查询该模板的绑定，按返回展示名称和适用范围。绑定查询为空时，只说明未查到该模板绑定的审批流程。本次发起是否必选审批，以草稿检查或提交的实际要求为据。
2. **模板发起的审批以流程模板绑定为准**：绑定审批的模板发起后先审后签；未绑定审批的模板发起后直接进入签署，不因草稿显式指定审批模板而改变。文件发起在完整配置上加 `--approval-template-id '<所选审批模板ID>'` 显式选择审批。默认省略发起部门。用户已指定、原草稿已有仍适用的部门，或实际回执要求填写时，按下方规则处理。
3. 用不带 `--yes` 的 `esign contract draft submit` 检查同一草稿。核对 `data.content.approvalTemplateId` 与所选审批模板一致。传入了部门时，同时核对 `data.content.initiatorDeptId`。按[发送确认规则](../products/manage/confirmation.md#审批流与必要设置)决定能否继续。

#### 发起部门

- 用户指定部门时，用当前企业可用的发起部门记录核对名称与部门 ID。租户列表中的企业 ID 不能代作部门 ID。指定部门无法核实时，保留草稿并说明缺少哪项信息。用户未指定时，沿用同一草稿已确认且仍适用的部门，否则默认只写审批模板。
- 尚未选定部门且当前入口要求 `--initiator-dept-id` 时，从当前企业和发起人实际可用的部门中取值。平台明确返回唯一默认发起部门，或可用部门只有一个时，直接使用其 ID，在发送确认中展示部门名称。多个可用部门且无唯一默认项时，再请用户按名称选择。
- 没有可核实的部门 ID 且命令要求必填时，保留草稿和用户已选的审批模板，说明审批设置尚未保存。模板的“全员可用”表示模板使用范围，不能据此推导发起部门。

### 模板作为发送的一步

```text
esign template select --flow-template-name '<用户提供的关键词>' --page-num 1 --page-size 50 --format json
```

没有关键词时省略该参数。模板查询每页最多 50 条，需要继续查找时递增 `--page-num`。仅查询模板时展示本页可用的候选和分页情况。用户要求基于模板发起时，按当前包支持的发起能力处理，通过草稿检查核对绑定文件，审批流程见[草稿审批候选](#草稿审批候选)。

按名称、分类、标签或启用状态筛选模板时，`esign template list` 分别使用 `--name`、`--category`、`--tag`、`--status`，分页使用 `--page` 和 `--page-size`。分类和标签按当前页返回的 `templates` 核对，`total` 不能当作筛选后的匹配数。用户要求“默认启用”时，用 `--default-enabled` 核实该条件是否受支持。命令明确报暂不支持时，说明无法核实默认启用，保留用户的筛选条件。

### 带填写项的模板

- 用 `esign template detail --template-id '<实际模板ID>'` 查填写项。按 `controls` 的 `label`、`type`、`required`、`signerRole` 和 `fieldId` 核对名称、类型、必填、归属及赋值标识。即使 `dataSourceFields` 为空，仍需读取 `controls`。签章控件和业务填写项分别识别。
- 发起前预填时，在包含 `--template-id` 和 `--participants` 的完整 `set` 命令上为每项传 `--field '<实际fieldId>=<用户确认的值>'`，可重复传入。没有提供的值留给对应填写方。需直接发起带变量模板时，检查和正式提交均使用 `--mode direct`。填写环节仍由实际填写方完成。
- 用不带 `--yes` 的 `submit` 核对草稿里的模板、填写值和角色。正式流程进入“填写中”后按实际状态交付，填写方实际看到的内容以实例值或填写后的正文为准。

### 检查草稿与提交合同

```text
esign contract draft submit --draft-id '<实际draftId>'
esign contract draft submit --draft-id '<实际draftId>' --yes
```

第一条用于检查。非交互环境通常以 `DRAFT_SUBMIT_CONFIRM_REQUIRED` 返回 `data.content`。核对文件或模板、参与方、联系方式及所有指定设置。该回执说明草稿已到发送确认步骤，以下服务端规则检查阶段不拦截、要到正式提交才返回，能提前满足的先补齐：企业租户强制审批时未选审批模板（`31202025`）、企业参与方缺签章方式（`31200002`）、关键字定位多处命中需 `--sign-pos-hit` 指定序号。信息齐全且用户明确确认当前配置后才执行第二条，并沿用相同的模式和签章位置选择。

遇到 `blocked`、只返回继续操作的入口或提交结果不明，保留回执，按[结果与恢复规则](../products/manage/create-recovery.md)核对流程。只在实际回查到发起结果后报告成功。已确定未发起、需要直接提交模板时，可在同一草稿上以 `--mode direct` 重新检查，按原授权范围决定是否提交。

### 旧版安装包升级

**会话级预检**：本会话首次执行任何 `esign` 命令前，先执行 `esign update check`（只读）。有可用更新且用户未明确禁止升级时，直接执行 `esign update` 升级、验证 `esign --version` 后继续原任务，不逐条向用户请示；用户已禁止升级或升级失败时用当前版本继续。每会话只查一次。

安装包查无本文档使用的命令（如 `contract draft set` 返回 `unknown command`，或其 `--help` 只显示根命令用法）时，先用 `esign command-tree tree --all` 核对完整命令树确认命令确实不存在，再升级 CLI：执行 `esign update check` 查看是否有新版本，有可用更新且用户未禁止升级时执行 `esign update`，用 `esign --version` 确认后重试原命令。已执行命令后收到的参数或业务错误不属于命令缺失，在原命令上处理。没有可用更新、升级失败或用户暂不升级时，说明当前 CLI 版本不支持该操作，保留任务进度与已确认信息，不降级到 `sign` 等旧命令组执行。
