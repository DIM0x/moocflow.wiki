# 快速开始：Gitee Go

适用于把仓库放在 [Gitee](https://gitee.com) 的用户。CI 配置已内置在 `.workflow/moocflow-reminder.yml`，由 Gitee Go 执行。

> [!IMPORTANT]
> **必须使用私有仓库。** Gitee Go 没有密文变量，`GITEE_TOKEN`、`MOOC_COOKIE`、`SMTP_PASS` 都会以明文写进 workflow 文件；公开仓库等于公开凭据。

- 免费额度：单仓库约 200 分钟赠额 + 账号每月额度（文档口径有出入，以控制台为准）；
- 定时时区：官方未注明，需要实测；cron 风格为 Quartz（支持 `?`）；
- 通知方式：`gitee`（issue 评论）或 `mail`。

## 1. 导入仓库并设为私有

1. 在 Gitee 新建/导入本项目，可见性选择 **私有**；
2. 确认默认分支为 `main`；
3. `.workflow/moocflow-reminder.yml` 已存在。如果 Gitee Go 没有自动识别，进入「流水线」页面新建，并选择该 YAML。

## 2. 创建提醒 issue（可选）

使用 `mail` 可跳过。

1. 在仓库里手动创建一个 issue，标题任意；
2. 编号默认 `1`；不是 `1` 时，改 YAML 里的 `REMINDER_ISSUE_NUMBER`。

## 3. 创建私人令牌

1. Gitee → **设置 → 安全设置 → 私人令牌**；
2. 勾选 **`issues`** 和 **`notes`**（评论读写；可再加 `projects` 保险）；
3. 生成后复制令牌。Gitee 未逐接口标注 scope，如果调用报权限错误，以实际测试为准。

## 4. 填写 workflow 变量

打开 `.workflow/moocflow-reminder.yml`，在 `variables:` 下填写：

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `GITEE_REPO_SLUG` | ✅ | 仓库路径 `owner/repo`。Gitee Go 的 `GITEE_REPO` 只保证是仓库名，不含 owner，所以必须显式填 |
| `GITEE_TOKEN` | ✅ | 上一步的私人令牌（明文） |
| `MOOC_COURSES` | ✅ | 课程列表，多门用分号分隔 |
| `MOOC_COOKIE` | ✅ | 完整浏览器 Cookie 串（明文） |
| `REMINDER_ISSUE_NUMBER` | ✗ | 提醒 issue 编号，默认 `1` |
| `COMMENT_RETENTION_DAYS` | ✗ | 旧评论保留天数，默认 `7` |
| `SMTP_*` / `NOTIFY_TO` | ✗ | 改用 `mail` 时填写 |

> 这些值会随提交进入仓库历史。除了使用私有仓库，建议给令牌设置最小权限并定期轮换。

## 5. 定时触发

YAML 中已配置：

```yaml
triggers:
  schedule:
    - cron: '54 7,17 * * ?'
```

- 一条流水线**只支持一个** cron 表达式，所以用小时列表覆盖每天两次；
- **时区官方未注明**（文档只提过“周日是 1”）。上线前先把 cron 改到 5 分钟后实测一次：
  - 若按北京时间触发，保持 `54 7,17 * * ?`；
  - 若按 UTC 触发，改成 `54 23,9 * * ?`；
- 星期字段 `1 = 周日`，且「日」和「星期」不能同时用 `*`；
- 社区反馈纯定时流水线可能无法保存，需要临时勾选 Push 事件并推送一次，遇到时按页面提示处理。

## 6. Node 版本

Gitee Go 的 `build@nodejs` 官方最高只支持 **Node 15.12.0**，而本项目需要 Node 20+（依赖全局 `fetch`）。workflow 里因此会在运行时下载 **Node 22** 再执行：

- 需要构建环境能访问 npmmirror 或 nodejs.org；
- 如果环境不能出网，改用自有主机组（`shell@agent`），或只用 `mail` 渠道配合其他 CI。

## 7. 验证

在 Gitee Go 的流水线页面手动运行一次：

- `gitee` 渠道：issue 下出现提醒评论；
- `mail` 渠道：收到邮件；
- 没有待提醒任务时不发送，属正常。

## 8. 通知方式

YAML 默认 `NOTIFY_CHANNEL: gitee`：向提醒 issue 追加评论，并按 `COMMENT_RETENTION_DAYS` 清理旧评论。

- Gitee 的「任务被评论」**站内信默认开启，邮件默认关闭**——收件人要自己去 **设置 → 通知设置** 勾选邮件开关；
- API 创建的评论是否触发通知官方未文档化，建议实测；
- 需要可靠送达：改用 `mail`，或配置仓库 WebHook 的「评论」事件推送到 IM 群机器人。

完整说明见 [[Gitee 通知]]。

## 9. 常见问题

- **401 / 403**：令牌无效、过期或 scope 不足；
- **流水线不存在**：确认 YAML 在 `.workflow/` 下、在默认分支上，必要时在 UI 手动新建流水线；
- **定时不触发**：先按时区实测，再检查流水线页面是否显示定时触发已启用；
- **构建失败在下载 Node**：说明构建环境不能出网，换自有主机组或换平台。

更多变量见 [[配置参考]]，渠道总览见 [[通知方式配置]]。
