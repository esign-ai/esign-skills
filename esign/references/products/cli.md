# 基础 CLI 能力

处理 e签宝 CLI 的登录认证、租户切换、更新，以及当前安装包公开提供的通用 API 操作。

本能力是 `esign` 命令的基础入口，主要覆盖三类高频操作：

1. 登录/登出认证
2. 租户切换与管理
3. CLI 更新与版本检查

用户明确要求检索 API、查看接口定义或调用 API 时，先查看 `esign --help`。若列出 `api` 命令组，按组和子命令帮助确定操作与参数。当前入口未提供该命令组时说明能力范围。发起合同、审批等业务请求直接走包内对应流程，保留各自的授权和确认要求。

## 使用原则

- 统一使用本地 `esign` 命令执行，不要直接调用后端接口替代 CLI。
- 真正有副作用的命令执行前，参数必须来自用户输入、CLI 输出或本地可验证结果，不要编造。
- 只想检查版本或更新状态时，优先用只读命令，不要默认执行升级。
- 若当前环境缺少 CLI，按[CLI 检测与安装](../_common/cli-bootstrap.md)安装并验证，再按任务需要检查登录状态。

## 环境选择规则

- 首次登录且用户未指定环境时，默认登录正式环境（`prod`），使用 `esign auth login`，不加 `--sandbox`。
- 已有环境选择持续有效。先通过 `esign auth status` 确认当前环境，后续操作、登录过期后的重新登录及分步登录都保持该环境；不要因为用户未再次说明环境就切回正式环境。仅检查登录态时不改变环境。
- 只有用户明确要求“切到沙箱环境”“使用沙箱登录”等，才切换或登录沙箱；只有用户明确要求“切到正式环境”“使用正式环境登录”等，才从沙箱切回正式环境。用户先前明确选择的环境在后续任务中继续有效，直到用户要求更改。
- 用户明确要求切沙箱时执行 `esign auth switch --sandbox`，明确要求切正式时执行 `esign auth switch`；目标环境未登录时，CLI 会自动触发登录。
- 正式环境遇到登录失败、未实名、权限不足、接口报错、网络异常或其他阻塞时，必须留在正式环境排查或说明阻塞原因，禁止自动切到沙箱、用沙箱重试或以重新登录沙箱绕过问题。“继续”“重试”“修复”等不代表用户要求更改环境。沙箱遇阻时同样不得自动切回正式环境。

## 1. 登录/登出认证

e签宝 CLI 常用认证命令：

```text
esign auth login
esign auth login --sandbox
esign auth login url --no-browser
esign auth login code --code <auth-code>
esign auth status
esign auth switch
esign auth switch --sandbox
esign auth logout
esign auth logout --all
esign auth tenant list
esign auth tenant set <tenant-id>
```

使用建议：

- CLI 要求实名时，将返回的认证入口提供给用户。用户完成实名后继续企业业务时，先执行 `esign auth tenant list`，按[实名后的企业身份](../_common/login.md#实名后的企业身份)核实沿用或设置目标企业，再恢复原业务。
- 用户只说“登录”“检查登录态”时，用 `esign auth status` 核对当前环境、该环境的登录标记和当前企业。只有当前环境明确未登录或已过期才进入登录流程。
- 未登录或登录过期时，沿用已选环境。允许自动打开授权页且有交互式浏览器时，可用 `esign auth login` 一键登录。用户要求不自动打开页面，或运行环境无法打开页面时，按[分步授权](../_common/login.md#检查与分步授权)取得链接，由用户完成授权。
- 分步授权的两条命令使用同一业务环境。

```text
esign auth login url --no-browser
esign auth login code --code <auth-code>
```

- 已明确选择沙箱时，一键登录或分步登录的 `url`、`code` 两步均加 `--sandbox`；不要在失败后改变环境参数。
- 用户要切换当前企业时，先用 `esign auth tenant list` 查看可用企业，再用 `esign auth tenant set <tenant-id>` 切换。
- 用户要求"退出登录""清除登录态"等**范围不明**的表述时，先确认范围：仅当前环境，还是所有已登录环境；不默认 `--all`。
- 用户明确要求"退出所有环境""清除全部登录态"时，按[危险操作确认](../../SKILL.md#危险操作确认)说明退出范围并取得同意后，执行 `esign auth logout --all`。
- 用户明确要求"登出当前环境"时，执行 `esign auth logout`。
- 用户只是想确认是否已登录时，只执行 `esign auth status`，不要顺手登出。

## 2. CLI 更新与版本

版本和更新相关命令：

```text
esign --version
esign -v
esign update check
esign update
```

使用建议：

- 只看当前版本：`esign --version`
- 只检查是否有更新：`esign update check`
- 会话版本预检发现更新（直接执行，见 [SKILL.md 命令发现](../../SKILL.md#命令发现)）、用户明确要求升级，或 CLI 输出要求升级时，执行：`esign update`

`esign update` 不是每个命令的默认前置步骤。升级在两种情况执行：本会话首次使用 CLI 前的版本预检（见 [SKILL.md 命令发现](../../SKILL.md#命令发现)，有更新且用户未禁止时直接升级），以及用户明确要求或命令缺失排障时。

## CLI 不可用时

短命令不可用时按[CLI 检测与安装](../_common/cli-bootstrap.md)查找已安装入口。确认缺失才安装，验证后继续原任务。

## 决策顺序

遇到 e签宝 CLI 相关问题时，优先按下面顺序处理：

1. 区分登录认证、切换企业、更新 CLI 或通用 API 请求
2. 先用只读命令确认状态
3. 需要变更状态时再执行有副作用命令
4. 如果仍不够，再进入包内更具体的业务能力
