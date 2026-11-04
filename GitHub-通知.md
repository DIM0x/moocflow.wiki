# GitHub 通知

默认通知方式：`NOTIFY_CHANNEL` 留空或填 `github` 时生效。**无需任何 Secret**——只需你自己创建一个 issue，提醒以评论形式发布，由 GitHub 派发通知邮件送达。

## 专属配置

两个参数都在仓库 **Settings → Secrets and variables → Actions → Variables** 中设置：

| 名称 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `REMINDER_ISSUE_NUMBER` | ✗ | `1` | 手动创建的提醒 issue 编号；留空默认 `1`（新建仓库的首个 issue 编号必然是 `1`） |
| `COMMENT_RETENTION_DAYS` | ✗ | `7` | 旧评论保留天数；`0` = 只保留最新一条（详见「旧评论自动清理」） |

运行环境变量（Actions 中自动提供，一般无需手动配置）：

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| `GITHUB_TOKEN` | Actions 自动注入 | 发布评论用的令牌；workflow 已声明 `permissions: issues: write` |
| `GITHUB_REPOSITORY` | Actions 自动注入 | 仓库全名 `owner/repo` |
| `REPO_TOKEN` / `REPO_SLUG` | 可选 | 本地运行时的通用别名（等价上面两项）；平台原生变量优先 |

## 送达原理

workflow 使用 Actions 自动提供的 `GITHUB_TOKEN`，向你手动创建的提醒 issue 追加评论。由于你是该 issue 的创建者（自动成为参与者），thread 上的新评论会触发 GitHub 给你的账号发通知邮件。

> 为什么不用 bot 直接 @你？GitHub 会压制 `github-actions[bot]` 的 @mention 通知，但**不会压制** thread 参与者收到的评论通知。「你建 issue、bot 只评论」即可稳定送达，且不需要管理任何额外 Secret。

通知邮件由 GitHub 派发，到达时间不可控（通常几分钟内）；追求即时送达可改用其他通知方式，如 [[自定义邮箱通知]]。另外，若你先在网页上读掉了这条通知，邮件可能不再发送。

## 初始化设置

1. 在**你自己的仓库**中 **Issues → New issue**，标题随意（如「MOOC 提醒」），由**你本人**创建并提交，后续此标题会显示在你的邮件中；

   > Fork 或 template 创建的仓库中，Issues 功能可能被默认禁用。若仓库页面顶栏没有 **Issues** 标签，请先前往 **Settings → General → Features** 勾选 **Issues** 启用。

2. 看一眼 issue 编号（地址栏最后的数字）：是 `1` 则无需配置（默认即 `1`）；不是 `1` 时，将参数存至`REMINDER_ISSUE_NUMBER`；
3. 确认 GitHub 账号通知设置中 **Participating and @mentions** 的邮件通知为开启状态（默认开启）。

## 提醒长什么样

评论是一个表格，已过期的排在前面：

| 状态 | 课程 | 任务 | 时间 | 剩余 |
| --- | --- | --- | --- | --- |
| ⚠ 已过期 | 概率论与数理统计 | 第 3 章单元测验（测验） | 提交截止 2026-11-01 23:30 | 已截止 |
| 🔔 即将截止 | 数据结构 | 作业 5：树与二叉树（作业） | 提交截止 2026-11-04 23:30 | 剩余 1 天 4 小时 |

- 没有临近截止 / 已过期的任务时**不会评论**；
- 同一作业启用互评时，互评截止会作为单独一行出现；
- 课程列表上方如提示部分课程拉取失败、下方出现 🔑 提示，分别对应抓取异常与 Cookie 自动刷新，含义见 [[配置参考]]。

## 旧评论自动清理

每次发布新评论后，该方式会删除超过保留期的旧 bot 评论，避免 issue 无限变长：

- 保留期由 Variable `COMMENT_RETENTION_DAYS` 控制，默认 `7` 天，`0` 表示只保留最新一条；
- 只删除 **bot 发出的、带项目签名的**提醒评论，你自己写的评论不会被动；
- 删除不会撤回已经发出的通知邮件；清理失败只记日志，不影响本次提醒送达。

## 收不到提醒？

按顺序排查：

0. Workflow有没有实际运行；
1. GitHub 账号 **Settings → Notifications** 中 *Participating and @mentions* 是否开启；
2. 是否已在网页上读掉该通知（读过的不再补发邮件）；
3. 打开 **Actions → mooc deadline reminder** 最近一次运行的日志：
   - `无待提醒事件，跳过发送` → 没有临近截止 / 过期任务，属正常；
   - `github 渠道发送成功` → 评论已发布，问题出在通知设置；
   - 报 `HTTP 404` → 多半是 `REMINDER_ISSUE_NUMBER` 不正确，或 issue 已被删除；
4. 邮件偶发延迟几分钟属正常；若经常延迟或丢失，建议换用其他通知方式，如 [[自定义邮箱通知]]。
