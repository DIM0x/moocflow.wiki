# 极狐 GitLab 通知

当 `NOTIFY_CHANNEL=gitlab` 时生效。提醒以 issue 评论（note）的形式发布，issue 参与者会收到 GitLab 的 **New comment** 通知。

## 专属配置

| 名称 | 位置 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| `GITLAB_TOKEN` | CI/CD Variable（Masked） | ✅ | — | 个人访问令牌，scope 必须包含 `api` |
| `REMINDER_ISSUE_NUMBER` | CI/CD Variable | ✗ | `1` | 提醒 issue 编号（iid） |
| `COMMENT_RETENTION_DAYS` | CI/CD Variable | ✗ | `7` | 旧评论保留天数；`0` = 只保留最新一条 |
| `GITLAB_BOT_LOGIN` | CI/CD Variable | ✗ | 不设置 | 限定「自己」的评论作者名；不设置时只按正文签名识别 |

运行环境变量（CI 自动注入；后三项用于本地运行或覆盖）：

| 名称 | 来源 | 说明 |
| --- | --- | --- |
| `CI_PROJECT_ID` | 自动注入 | 项目 ID |
| `CI_API_V4_URL` | 自动注入 | API 地址，如 `https://jihulab.com/api/v4` |
| `CI_PROJECT_URL` | 自动注入 | 项目页面地址，用于拼接 issue 链接 |
| `GITLAB_PROJECT` | 可选 | 项目 ID 或 `group/project` 路径；本地调试时替代 `CI_PROJECT_ID` |
| `GITLAB_API_URL` | 可选 | 覆盖 API 地址；本地调试极狐时设为 `https://jihulab.com/api/v4` |
| `GITLAB_PROJECT_URL` | 可选 | 覆盖项目页面地址 |
| `REPO_TOKEN` / `REPO_SLUG` | 可选 | 通用别名：`REPO_TOKEN` 可代替 `GITLAB_TOKEN`；`REPO_SLUG`（`owner/repo`）可在没有 CI 变量时作为项目标识 |

## 送达原理

渠道调用 GitLab notes API：

- `POST /api/v4/projects/:id/issues/:iid/notes`：发布评论；
- `GET .../notes`：列出评论，用于清理；
- `DELETE .../notes/:note_id`：删除自己发布的旧评论。

鉴权用 `PRIVATE-TOKEN` 头。**`CI_JOB_TOKEN` 不能发 issue 评论**——官方权限清单里它只有只读的 MR notes，没有任何写评论的通路。

由于你是 issue 的创建者/参与者，新评论会触发 GitLab 的 **New comment** 通知（站内 + 邮件，取决于你的通知设置）。

## 初始化设置

1. 在项目里手动创建一个 issue，标题任意；编号默认 `1`，不是 `1` 时设置 `REMINDER_ISSUE_NUMBER`；
2. 创建**个人访问令牌**：User Settings → Access Tokens，scope 勾选 **`api`**，令牌用户需为项目成员（建议 Developer 及以上）；
   > 极狐 SaaS 免费版**不能使用项目访问令牌**（付费功能），只能用个人访问令牌；令牌最长 365 天，记得轮换。
3. 在 **Settings → CI/CD → Variables** 添加 `GITLAB_TOKEN`，勾选 **Masked**；
4. 确认 `.gitlab-ci.yml` 里 `NOTIFY_CHANNEL: gitlab`（模板默认已配）；
5. 检查 **User Settings → Notifications** 的通知级别，至少 **Participating**，否则收不到 New comment 邮件。

完整的仓库导入、定时计划与变量配置见 [[快速开始-极狐GitLab]]。

## 提醒长什么样

与 [[GitHub 通知]] 相同的 Markdown 表格（状态 / 课程 / 任务 / 时间 / 剩余），已过期的排在前面。

- 没有临近截止 / 已过期任务时**不会评论**；
- 部分课程拉取失败时，表格上方会出现 ⚠️ 提示；
- Cookie 自动刷新时，下方会出现 🔑 说明。

## 旧评论自动清理

每次发布新评论后，渠道会删除超过保留期的旧提醒评论：

- 保留期由 `COMMENT_RETENTION_DAYS` 控制，默认 `7` 天，`0` 表示只保留最新一条；
- 只删除**带项目签名**的提醒评论；GitLab 的删除权限只覆盖自己发布的 note；
- 清理失败只记日志，不影响本次提醒已经发出；
- 可选 `GITLAB_BOT_LOGIN`：如果使用独立 bot 账号的令牌，设置它可精确限定作者，避免误删。

## 收不到提醒？

0. 确认流水线实际运行（Build → Pipelines）；
1. 日志出现 `gitlab 渠道发送成功` 说明评论已发布，问题在通知设置；
2. 检查 **User Settings → Notifications** 的通知级别，至少 Participating；
3. 报 `HTTP 401`：令牌无效或已过期；
4. 报 `HTTP 403`：令牌缺少 `api` scope，或令牌用户不是项目成员；
5. 报 `HTTP 404`：issue 编号（iid）不对、issue 已删除，或项目 ID / API 地址配置错误。

平台完整配置见 [[快速开始-极狐GitLab]]，渠道总览见 [[通知方式配置]]。
