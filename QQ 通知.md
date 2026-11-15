# QQ 通知

> [!NOTE]
> 本页以 GitHub 的 Variables / Secrets 为例。其他平台把同样的变量放进对应 CI 的变量/变量组即可，见 [[快速开始-CNB]]、[[快速开始-极狐GitLab]]、[[快速开始-GiteeGo]]、[[快速开始-阿里云云效]]。

一种内置的通知方式（`NOTIFY_CHANNEL=qq`）：把提醒**推送到 QQ**（私聊或群聊）。它是聚合渠道——按你在 `QQ_CHANNELS` 里配置的顺序依次尝试多个推送服务（子渠道），某个失败自动降级到下一个，全部失败该步骤才标红。

## 1. 切换通知方式

在仓库 **Settings → Secrets and variables → Actions → Variables** 中新建（或修改）：

| 名称 | 位置 | 值示例 |
| --- | --- | --- |
| `NOTIFY_CHANNEL` | Variable | `qq` |
| `QQ_CHANNELS` | Variable | `qmsg,qqbot,pushplus`（按优先级排序，只列想启用的子渠道） |

## 2. 配置至少一个子渠道

| 子渠道 | 变量 | 位置 | 说明 |
| --- | --- | --- | --- |
| `qmsg`（Qmsg酱） | `QMSG_KEY`，可选 `QMSG_GROUP`（发已绑定的群） | Secret | [qmsg.zendee.cn](https://qmsg.zendee.cn)：QQ 扫码加其机器人为好友并在控制台绑定，复制 API Key。免费 500 条/日。**消息禁止 URL，代码会自动剥离课程链接**；该服务 2026-08 曾整体停运约 2-3 个月，建议不作唯一通道 |
| `qqbot`（QQ 官方机器人，合规首选） | `QQ_BOT_APP_ID` / `QQ_BOT_SECRET` / `QQ_BOT_GROUP_OPENID` | Secret | [QQ 开放平台](https://bot.qq.com) 创建机器人（个人主体可建、可加入自己管理的群），QQ 扫码把机器人拉进群，**群主开启「机器人主动发言」开关**。`group_openid` 只能从群事件获取：本地跑一次临时回调脚本、在群里 @机器人一次即可采集，之后 CI 纯 HTTP 发送，无需常驻 webhook。每群每天主动消息上限 1000 条（本项目每天 2 条足够） |
| `pushplus`（QQ 渠道） | `PUSHPLUS_TOKEN` | Secret | [pushplus.plus](https://www.pushplus.plus)：实名后在「渠道配置 → QQ机器人」扫码绑定其**共享机器人**即可（无需自建机器人）。**仅展示标题摘要**，正文不显示 |

## 3. fallback 行为

- 按顺序发送：第一个发送成功即结束（日志 `qq 渠道发送成功：qmsg：…` 标明实际使用的子渠道）；
- 某个子渠道失败：日志打印原因，自动尝试下一个；
- 全部失败：步骤失败并打印完整提醒预览（不会静默丢失）；
- 顺序中未配置 key 的子渠道自动跳过。

## 注意事项

- 顺序里不能出现微信侧的子渠道（如 `serverchan`），配置错误会在发送时报「子渠道不可用」；
- `qqbot` 的 `QQ_BOT_GROUP_OPENID` 是**群 openid**（一串随机字符），不是群号——从群事件回调的 JSON payload 里复制；
- QQ 开放平台政策有波动（2025-04 曾移除主动消息、2026-06 以群主授权形式恢复），个人主体机器人暂不支持公开使用；
- 想要更稳的兜底，可叠加 `mail` 渠道（见 [[自定义邮箱通知]]），但 `NOTIFY_CHANNEL` 一次只能选一种方式。
