# 快速开始：极狐 GitLab

适用于 [极狐 GitLab](https://gitlab.cn)（jihulab.com）或自建 GitLab。CI 配置已内置在仓库根目录的 `.gitlab-ci.yml`，定时计划需要在 GitLab 页面上单独创建。

- 免费额度：基础版 400 计算分钟/月，本项目每天两次、每次约 2–3 分钟，约用 150–180 分钟；
- 定时时区：GitLab 的 cron 默认按 UTC，创建计划时可指定 `Asia/Shanghai`；
- 通知方式：`gitlab`（issue 评论，参与者会收到 New comment 通知）或 `mail`。

## 1. 导入仓库

1. 在极狐 GitLab 新建项目并导入本项目；
2. 确认默认分支为 `main`；
3. `.gitlab-ci.yml` 已限制为只在**定时**（schedule）和**页面手动运行**（web）时创建流水线，push 不会触发，不会浪费免费分钟数。

## 2. 创建提醒 issue（可选）

使用 `mail` 可跳过。

1. 在项目里手动创建一个 issue，标题任意；
2. 编号默认 `1`；不是 `1` 时，在 **Settings → CI/CD → Variables** 添加 `REMINDER_ISSUE_NUMBER`。

## 3. 创建访问令牌

**CI_JOB_TOKEN 不能发 issue 评论**（官方权限清单里只有只读的 MR notes），必须用个人访问令牌：

1. 右上角头像 → **Edit profile → Access Tokens**；
2. 名称随意，Scope 勾选 **`api`**（`read_api` 不够）；
3. 角色：令牌用户必须是项目成员，建议 **Developer** 及以上；
4. 设置过期时间（最长 365 天），到期前记得轮换。

> 极狐 SaaS 免费版**不能使用项目访问令牌**（付费功能），所以只能用个人访问令牌。自建 GitLab 不受此限制。

## 4. 配置 CI/CD Variables

在 **Settings → CI/CD → Variables** 添加：

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `GITLAB_TOKEN` | Variable，勾选 **Masked** | ✅ | 上一步的个人访问令牌 |
| `MOOC_COOKIE` | Variable，勾选 **Masked** | ✅ | 完整浏览器 Cookie 串 |
| `MOOC_COURSES` | Variable | ✅ | 课程列表，多门用分号或换行分隔 |
| `REMINDER_ISSUE_NUMBER` | Variable | ✗ | 提醒 issue 编号，默认 `1` |
| `COMMENT_RETENTION_DAYS` | Variable | ✗ | 旧评论保留天数，默认 `7` |
| `SMTP_*` / `NOTIFY_TO` | Variable | ✗ | 改用 `mail` 渠道时填写 |

- Masked 变量要求单行、至少 8 个字符、不含空格，Cookie 串和 `glpat-` 令牌一般满足；
- 如果勾选了 **Protected**，定时计划的目标分支必须是保护分支，否则作业读不到变量；
- `MOOC_COURSES` 里可以放多门课程，写法见 [[配置参考]]。

## 5. 创建定时计划

`.gitlab-ci.yml` **无法声明定时计划**，必须在页面上创建：

1. **Build → Pipeline schedules → New schedule**；
2. Cron 填 `54 7,17 * * *`（5 段：分 时 日 月 周）；
3. Cron timezone 选 `Asia/Shanghai`（或等价时区）；不选则按 UTC，会变成北京时间 15:54 / 次日 01:54；
4. Target branch 选 `main`；
5. 保存后确认计划状态为 Active。

也可以用 API 创建：

```bash
curl --request POST --header "PRIVATE-TOKEN: <token>" \
  --form "description=moocflow" \
  --form "ref=main" \
  --form "cron=54 7,17 * * *" \
  --form "cron_timezone=Asia/Shanghai" \
  "https://jihulab.com/api/v4/projects/<project_id>/pipeline_schedules"
```

## 6. 验证

**Build → Pipelines → Run pipeline**（选择 `main`）手动运行一次：

- `gitlab` 渠道：issue 下出现提醒评论；
- `mail` 渠道：收到邮件；
- 没有待提醒任务时不发送，属正常。

## 7. 通知方式

`.gitlab-ci.yml` 默认 `NOTIFY_CHANNEL: gitlab`：向提醒 issue 追加评论，参与者会收到 **New comment** 通知；按 `COMMENT_RETENTION_DAYS` 清理旧评论。需要更可控的送达可改用 `mail`。

完整说明见 [[极狐GitLab 通知]]。

## 8. 常见问题

- **403 / 401**：令牌 scope 不是 `api`、令牌已过期，或令牌用户不是项目成员；
- **404**：`REMINDER_ISSUE_NUMBER` 指向的 issue 不存在，或项目 ID / API 地址不对；
- **定时不跑**：检查计划是否 Active、目标分支是否正确、Cron timezone 是否设置；
- **分钟数不够**：免费版每月 400 分钟，已配置 `.npm` 缓存；如果单次超过 6 分钟，可减少依赖安装或调整运行频率。

更多变量见 [[配置参考]]，渠道总览见 [[通知方式配置]]。
