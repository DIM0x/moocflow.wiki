# 快速开始：腾讯云 CNB

适用于把仓库放在 [CNB](https://cnb.cool)（cnb.cool）的用户。CI 配置已内置在仓库根目录的 `.cnb.yml`，定时任务由 CNB 的云原生构建执行。

- 免费额度：160 核时/月（公开/私有仓库同额度），本项目每天两次、每次几分钟，约用 20–40 核时/月；
- 定时时区：CNB 固定使用 **Asia/Shanghai**，cron 直接写北京时间；
- 通知方式：推荐 `mail`（SMTP 邮件）；`cnb` issue 渠道**已弃用**（2026-11-15 实测：评论能发布但不触发邮件/微信等任何站外通知）。

## 1. 导入仓库

1. 登录 CNB，新建仓库；根据提示点击“云原生开发”，选择WebIDE；进入后根据提示，输入本仓库地址，点击导入；导入完成后，可关闭工作区界面，回到仓库界面。
2. 确认默认分支为 `main`——`.cnb.yml` 的顶层键是分支名，默认分支不同时要改这个键；
3. 导入得到的是独立副本，上游更新需要自行同步（CNB 不提供 GitHub 的 Sync fork）。

## 2. 创建提醒 issue（可选）

如果使用 `NOTIFY_CHANNEL=mail`，可跳过本步。

1. 在仓库的 Issues 里手动创建一个 issue，标题任意；
2. 看一眼编号（地址栏数字）：默认 `1`，无需配置；不是 `1` 时，改 `.cnb.yml` 的 `env.REMINDER_ISSUE_NUMBER`。

> `REMINDER_ISSUE_NUMBER` 与 GitHub / GitLab / Gitee 渠道共用，非必填，默认 `1`。

## 3. 配置课程与凭据

`.cnb.yml` 里的配置分两类：

**非敏感项**直接写在 `env`：

```yaml
env:
  MOOC_COURSES: "https://www.icourse163.org/learn/... # 课程名"
```

**敏感项**（Cookie、SMTP 密码）推荐走 CNB 的「密钥仓库」（CNB 没有 GitHub Secrets 那种仓库级密钥）：

1. 新建一个仓库，类型选择 **密钥仓库**（只能网页编辑，不能 clone 到本地）；
2. 在网页里新建 `moocflow.yml`，写入键值对：

   ```yaml
   MOOC_COOKIE: 完整浏览器 Cookie 串，无需额外引号
   # 使用 mail 渠道时再填：
   SMTP_HOST: smtp.qq.com
   SMTP_PORT: "465"
   SMTP_USER: you@example.com
   SMTP_PASS: "授权码"
   NOTIFY_TO: you@example.com
   ```

3. 回到主仓库，取消 `.cnb.yml` 里 `imports:` 的注释并填入该文件地址：

   ```yaml
   imports:
     - https://cnb.cool/<你的密钥仓库路径>/-/blob/main/moocflow.yml
   ```

4. 非敏感项（`MOOC_COURSES` 等）继续放在 `env`。

> 密钥仓库默认只允许其管理员/负责人触发的流水线引用。如果定时任务提示无权读取，按 CNB 文档在密钥文件里配置 `allow_slugs` / `allow_events` / `allow_branches`。

Cookie 的取法见 [[配置参考]]。如果要启用 Cookie 自动刷新，串中需包含 `STUDY_PERSIST`；CNB 上 `COOKIE_REFRESH_MODE` 只能用 `0` 或 `1`（没有 GitHub Secrets 写回能力）。由于刷新会轮换 `STUDY_PERSIST` 且旧值立即失效，模式 `1` 不写回，自动刷新最多只生效一次、无法长期续期——Cookie 失效时请手动重新抓取并更新密钥仓库中的 `MOOC_COOKIE`。

## 4. 定时触发

`.cnb.yml` 已配置：

```yaml
"crontab: 54 7,17 * * *":
```

- 时区固定 `Asia/Shanghai`，即北京时间 07:54 / 17:54；
- 最小调度间隔 5 分钟；
- 必须写明确的单一分支，不支持通配；
- 执行身份是「最后添加或修改该 crontab 并推送的用户」；该用户被移出仓库后任务会失败，需要重新推送一次配置。

推送后到仓库的 **云原生构建 → 定时任务** 页面确认已同步。

## 5. 验证

切换到仓库“云原生构建”标签页，点击右侧···>定时任务，点击触发。

正常效果如下：

- `cnb` 渠道（已弃用）：issue 下应出现（或更新）提醒评论，但**不会收到任何邮件/微信通知**；
- `mail` 渠道：收件箱应收到提醒邮件；
- 没有待提醒任务时，日志显示无待提醒事件，属正常。

## 6. 通知方式

`.cnb.yml` 默认 `NOTIFY_CHANNEL: cnb`（issue 评论），**但该渠道已弃用（2026-11-15 实测）**：评论能正常发布，却不会触发邮件、微信等任何站外通知（官方文档亦无此承诺），仅剩平台内留痕价值：

- **推荐改成 `mail`**：配置 `SMTP_*` / `NOTIFY_TO`（见第 3 步密钥仓库示例）；
- 也可在流水线里加 CNB 插件市场的 WPush / 钉钉 / 飞书 / 企微插件；
- 仍想留痕再用 `cnb`：覆盖更新同一条提醒评论；`CNB_ISSUE_UPDATE_MODE=0` 改为每次新增。

详细说明见 [[CNB 通知]]。

## 7. 常见问题

- **定时任务没跑**：确认「定时任务」页面已同步、分支名正确、最后修改配置的用户仍在仓库；
- **评论 404**：`REMINDER_ISSUE_NUMBER` 指向的 issue 不存在，或令牌缺少 `repo-notes:rw`；
- **构建被终止**：CNB 的 job 连续 10 分钟无输出会被判定超时；本项目正常只需几分钟；
- **本地调试**：手动设置 `CNB_TOKEN`、`CNB_REPO_SLUG`，若令牌对应用户不是 `cnb`，再设 `CNB_BOT_LOGIN` 为对应用户名，否则识别不到历史评论。

更多变量见 [[配置参考]]，渠道总览见 [[通知方式配置]]。
