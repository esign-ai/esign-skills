# 合同生命周期操作

本页覆盖合同托管、分享链接、签署方收集和催办。写操作须对应用户要求的合同、文件或待办。所需标识见[参数说明](parameters.md)和[已有流程与审批工作流](manage-workflow.md)。

## 查看合同状态

用 `esign process list` 获取可见合同的状态，用 `esign contract qa context` 核对选定合同的参与方与节点。

需要合同详情时，当前 CLI 提供的 `esign contract detail --process-id '<实际流程ID>'` 可读取流程状态、参与方、文件和操作记录。

## 签署任务转交与归档

- 用户明确要转交本人待签任务时，使用 `esign contract transfer --process-id '<实际流程ID>' --to '<用户指定的企业成员>'` 检查目标。核对合同和接收人，取得发送确认后才加 `--yes`。确认回执仅代表命令已收到参数，不代表合同或接收人存在且有效——流程须来自查询到的真实记录，接收人须来自用户指定或真实成员列表。确认回执 `data` 只含 `processId` 和 `to`，展示摘要时从当前上下文补齐合同名称与接收人姓名，无上下文时先向用户核对再执行。
- 用 `esign contract archive list` 查询待归档的已完成合同。该命令的 `total` 为过滤前口径且不随归档实时变化，翻页与判断以 `processes` 实际返回为准，不用 `total` 推断剩余数量。选定后，先用 `esign contract archive add --process-ids '<选定流程ID>'` 获取可选目录。用户确认合同和目标目录后，再传该目录的 `--menu-id` 和 `--yes`，核对每份合同的结果。

## 合同托管

**查询托管信息**：`esign contract custody-check`（只读）。

先检查响应内的 `BizCode` 和 `BizMessage`。外层成功、内层返回 `200001` 及“企业租户不支持合同托管”时，向用户说明托管适用个人空间，保留当前身份。

**托管导入**：`esign contract custody-import --file-key '<fileKey>' --file-name '<合同文件名>' --title '<合同名称>' --signers '<签署方JSON>'`。
- `--file-name`、`--title` 最长 95 字符。
- `--signers` 为 JSON 数组字符串。个人项的 `subjectType` 为 `0`，`accountName` 和 `account` 填本次签署人的姓名与账号。企业项的 `subjectType` 为 `1`，`subjectName` 填本次签署企业全称。
- 可选 `--contract-validity '<毫秒时间戳>'`、`--process-complete-time '<毫秒时间戳>'`（不传则由后端用当前时间）。
- 托管导入是写操作，来自用户明确请求；`fileKey` 用 `esign file upload` 实际返回，不据名称或路径拼接。

## 分享链接

执行 `esign contract share-link --process-id '<processId>'`，可选 `--expired-at '<毫秒时间戳>'`（不传由服务端默认有效期控制，此时返回的 `ExpiredAt` 为空串，不解读为永久有效）。返回结构含 `ShareUrl`（主分享链接）、`ShareShortUrl`（短链）和 `QrCode`（二维码图片地址），交付时以 `ShareUrl` 为准、按需附短链或二维码；生成链接不代表合同已签署，未取得链接时不拼接。

## 签署方收集

调用前先解析 `--signers` 并核对它是符合下述结构的 JSON 数组。该命令可能原样回显格式错误的文本并以 0 退出。以返回的签署方、联系人和输入逐项一致为收集成功的依据。

`esign contract signer collect --signers '<签署方JSON>'` 可附带 `--contract-name`、`--sign-finish-time` 和 `--contract-expire-time` 供卡片展示。若命令行只回显签署方数组，只能据此核对名单。合同的实际截止时间以发起草稿及流程记录为准。
- `--signers` 为单个合法 JSON 数组字符串：`[{"label":"甲方","participantId":"...","persons":[{"contact":"...","orgName":"...","userName":"..."}],"signerType":"org"|"personal"}]`。
- 产出签署信息确认卡片的 value；本命令只整理展示信息，不发起签署、不替代发送确认。

## 催办

**签署催办**：`esign process rush --flow-id-list '<flowId1>,<flowId2>'`，`--flow-id-list` 逗号分隔，可选 `--limit '<单批次上限>'`。

先从签署中的合同列表定位目标；签署 `flowId` 以 `esign contract detail` 返回的 `basic.flowId` 为准（发起回执中的 `flowId` 是流程级标识，不用于催办，两者不混用）。若接口返回 `1437137` 并提示发起后半小时内不能催办，说明当前受限，本次未发出催办，等待限制解除后再执行。

审批后才进入签署的合同，以实际签署开始时间判断等待窗口。催办的 JSON 结果使用顶层 `accepted`，按实际返回确认受理范围。请求已提交只说明提交结果，通知是否送达仍需独立证据。

**填写催办**：`esign process cooperation-rush --cooperation-id '<协作流程ID>' --cooperationer-id '<协作人ID>'`。

这两个标识当前没有 CLI 查询入口（合同列表、详情与问答上下文均不返回协作 ID），仅在用户直接提供完整 `--cooperation-id` 与 `--cooperationer-id` 时执行；无法从命令返回取得时，说明缺少催办所需标识并请用户提供，不从其他 ID 推测或拼造。返回 `accepted:true` 表示催办已受理，送达情况需要另行核实。

催办是对外通知（写操作），必须来自用户明确请求。签署催办使用业务结果中真实的签署 `flowId`；只有合同 `processId`、`flowId` 为空或无法核实对应关系时，说明缺少催办所需标识。接口返回「流程不存在」时先核对 ID 类型和实际流程状态。成功后说明实际催办范围，结果不明时先只读核对。
