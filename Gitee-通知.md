# Gitee 通知

当 `NOTIFY_CHANNEL=gitee` 时生效。提醒以 issue 评论的形式发布，适合在 Gitee 平台内留痕。

> [!IMPORTANT]
> Gitee Go **没有密文变量**，`GITEE_TOKEN`、`MOOC_COOKIE`、`SMTP_PASS` 都是明文。**必须使用私有仓库**，否则等于公开凭据。

## 专属配置

以下配置都写在 `.workflow/moocflow-reminder.yml` 的 `variables:` 下：

| 名称 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `GITEE_TOKEN` | ✅ | — | 个人访问令牌，scope 建议 `issues` + `notes` |
| `GITEE_REPO_SLUG` | ✅ | — | 仓库路径 `owner/repo`（Gitee Go 的 `GITEE_REPO` 不含 owner，需显式填） |
| `REMINDER_ISSUE_NUMBER` | ✗ | `1` | 提醒 issue 编号 |
| `COMMENT_RETENTION_DAYS` | ✗ | `7` | 旧评论保留天数；`0` = 只保留最新一条 |
| `GITEE_BOT_LOGIN` | ✗ | 不设置 | 限定「自己」的评论作者名；不设置时只按正文签名识别 |

另可用 `GITEE_API_URL` / `GITEE_WEB_URL` 覆盖默认的 `https://gitee.com/api/v5` 和 `https://gitee.com`（私有化/镜像实例）。

本地调试或复用通用配置时：`REPO_TOKEN` 可代替 `GITEE_TOKEN`，`REPO_SLUG` 可代替 `GITEE_REPO_SLUG`；平台原生变量优先。`GITEE_REPO` 只有在包含 `/` 时才会被当作仓库路径使用。

## 送达原理

渠道调用 Gitee API v5：

- `POST /api/v5/repos/{owner}/{repo}/issues/{number}/comments`：发布评论（`body` + `access_token` 表单参数）；
- `GET .../comments`：列出评论，用于清理；
- `DELETE /api/v5/repos/{owner}/{repo}/issues/comments/{id}`：删除自己的旧评论。

Gitee 的通知设置里，「任务被评论」**站内信默认开启**，但**邮件默认关闭**——每个收件人都要自己去 **设置 → 通知设置** 勾选对应邮件的开关。通过 API 创建的评论是否触发通知，官方没有文档化，建议先手动跑一次确认。

## 初始化设置

1. 在 Gitee 仓库里手动创建一个 issue，标题任意；编号默认 `1`，不是 `1` 时设置 `REMINDER_ISSUE_NUMBER`；
2. 创建**私人令牌**：设置 → 安全设置 → 私人令牌，勾选 **`issues`** 和 **`notes`**（可再加 `projects`）；
3. 把 `GITEE_TOKEN`、`GITEE_REPO_SLUG` 和课程/Cookie 等填进 workflow 的 `variables`；
4. 确认 `.workflow/moocflow-reminder.yml` 里 `NOTIFY_CHANNEL: gitee`（模板默认已配）；
5. 到 Gitee **设置 → 通知设置**，确认「任务被评论」的**邮件**开关已打开（默认关闭）。

完整的仓库导入、Node 运行时下载与定时时区说明见 [[快速开始-GiteeGo]]。

## 提醒长什么样

与 [[GitHub 通知]] 相同的 Markdown 表格（状态 / 课程 / 任务 / 时间 / 剩余），已过期的排在前面。

- 没有临近截止 / 已过期任务时**不会评论**；
- 部分课程拉取失败时，表格上方会出现 ⚠️ 提示；
- Cookie 自动刷新时，下方会出现 🔑 说明。

## 旧评论自动清理

- 保留期由 `COMMENT_RETENTION_DAYS` 控制，默认 `7` 天，`0` 表示只保留最新一条；
- 只删除**带项目签名**的提醒评论，你自己写的评论不会被动；
- 清理失败只记日志，不影响本次提醒送达；
- 默认按正文签名识别历史评论；使用独立 bot 账号的令牌时，可用 `GITEE_BOT_LOGIN` 精确限定作者。

## 收不到提醒？

0. 确认 Gitee Go 流水线实际运行（流水线 → 构建记录）；
1. 日志出现 `gitee 渠道发送成功` 说明评论已写入，问题在通知设置；
2. **最常见原因：邮件开关没开**——Gitee 的评论邮件默认关闭，需要收件人自己勾选；
3. 报 `HTTP 401`：令牌无效、过期或 scope 不足；
4. 报 `HTTP 403`：令牌无权操作该仓库，或缺少 `issues` / `notes` 权限；
5. 报 `HTTP 404`：issue 编号不对、issue 已删除，或仓库路径 `GITEE_REPO_SLUG` 填错。

平台完整配置见 [[快速开始-GiteeGo]]，渠道总览见 [[通知方式配置]]。
