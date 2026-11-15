# CNB 通知

> [!WARNING]
> **本渠道已弃用（2026-11-15 实测）**：提醒评论能正常发布，但实测**不会触发邮件、微信等任何站外通知**（CNB 官方文档亦无此承诺），渠道仅剩平台内留痕价值。CNB 用户请改用 [[自定义邮箱通知]]（`mail`），或在流水线里加 CNB 插件市场的 WPush / 钉钉 / 飞书 / 企微插件。下文为兼容已部署用户而保留。

当 `NOTIFY_CHANNEL=cnb` 时生效。提醒以 issue 评论的形式发布（或覆盖更新），适合在 CNB 平台内留痕。

## 专属配置

| 名称 | 位置 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| `REMINDER_ISSUE_NUMBER` | `.cnb.yml` 的 `env` | ✗ | `1` | 手动创建的提醒 issue 编号 |
| `CNB_ISSUE_UPDATE_MODE` | `.cnb.yml` 的 `env` | ✗ | `1` | `1` = 覆盖更新最近一条自己的提醒评论；`0` = 每次发新评论、不改旧评论 |
| `CNB_BOT_LOGIN` | 环境变量 | ✗ | `CNB_TOKEN_USER_NAME`（固定 `cnb`） | 仅本地调试用：指定「自己」的用户名，用于识别历史评论 |

运行环境变量（流水线自动注入，一般无需手动配置）：

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| `CNB_TOKEN` | 自动注入 | 临时令牌，scope 含 `repo-notes:rw`；本地调试时用个人访问令牌 |
| `CNB_REPO_SLUG` | 自动注入 | 仓库路径 `group/repo`；本地调试可用 `REPO_SLUG` 代替 |
| `CNB_API_ENDPOINT` | 自动注入 | API 地址，默认 `https://api.cnb.cool` |
| `CNB_TOKEN_USER_NAME` | 自动注入 | 令牌用户名，固定 `cnb` |
| `CNB_WEB_ENDPOINT` | 可选 | 默认 `https://cnb.cool`，仅用于拼接评论展示链接 |

## 送达原理

CNB 流水线会自动注入临时令牌 `CNB_TOKEN`（scope 含 `repo-notes:rw`），渠道用它调用：

- `POST /{repo}/-/issues/{n}/comments`：新建评论；
- `PATCH /{repo}/-/issues/{n}/comments/{id}`：覆盖已有评论。

评论作者是令牌对应用户（`CNB_TOKEN_USER_NAME` 固定为 `cnb`），渠道按「作者 + 正文签名」识别自己发布的历史评论。

> [!IMPORTANT]
> **2026-11-15 实测确认**：CNB issue 评论发布成功后**不触发邮件、微信等任何站外通知**（官方文档亦无此承诺）。这正是本渠道弃用的原因；需要可靠送达请改用 [[自定义邮箱通知]]，或在流水线里加 CNB 插件市场的 WPush / 钉钉 / 飞书 / 企微 / Webhook 插件。

## 初始化设置

1. 在 CNB 仓库里手动创建一个 issue，标题任意；
2. 看一眼编号（默认 `1`）：不是 `1` 时改 `.cnb.yml` 的 `env.REMINDER_ISSUE_NUMBER`；
3. 确认 `.cnb.yml` 里 `NOTIFY_CHANNEL: cnb`（模板默认已配）；
4. **不需要额外 token**——`CNB_TOKEN` 由流水线自动注入。

完整的仓库导入、密钥仓库与定时配置见 [[快速开始-CNB]]。

## 提醒长什么样

与 [[GitHub 通知]] 相同的 Markdown 表格（状态 / 课程 / 任务 / 时间 / 剩余），已过期的排在前面。

- 没有临近截止 / 已过期任务时**不会评论**；
- 部分课程拉取失败时，表格上方会出现 ⚠️ 提示；
- Cookie 自动刷新时，下方会出现 🔑 说明。

## 评论更新行为

CNB 的 API **没有删除评论的接口**，所以本渠道不用「发新评论 + 清理旧评论」，而是：

- `CNB_ISSUE_UPDATE_MODE=1`（默认）：找到最近一条自己发布的提醒评论，用 PATCH 覆盖内容，issue 始终保持一条提醒；
- `CNB_ISSUE_UPDATE_MODE=0`：每次新建评论，旧评论保留（issue 会逐渐变长）。

> `COMMENT_RETENTION_DAYS` 对本渠道无效——CNB 无法删除评论。

## 收不到提醒？

0. 确认定时流水线真的运行了（CNB → 云原生构建 → 定时任务 / 构建记录）；
1. 日志出现 `cnb 渠道发送成功` 说明评论已写入，问题在通知环节；
2. 如果你期望的是邮件：**实测 CNB 评论不会触发任何站外通知**（这也是渠道弃用的原因），改用 [[自定义邮箱通知]]；
3. 报 `HTTP 404`：`REMINDER_ISSUE_NUMBER` 指向的 issue 不存在，或编号不对；
4. 报 `HTTP 401/403`：本地调试用的 `CNB_TOKEN` 缺少 `repo-notes:rw`，或令牌用户无权访问该仓库。

平台完整配置见 [[快速开始-CNB]]，渠道总览见 [[通知方式配置]]。
