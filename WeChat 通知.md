# WeChat 通知

> [!NOTE]
> 本页以 GitHub 的 Variables / Secrets 为例。其他平台把同样的变量放进对应 CI 的变量/变量组即可，见 [[快速开始-CNB]]、[[快速开始-极狐GitLab]]、[[快速开始-GiteeGo]]、[[快速开始-阿里云云效]]。

一种内置的通知方式（`NOTIFY_CHANNEL=wechat`）：把提醒**推送到个人微信**。它是聚合渠道——按你在 `WECHAT_CHANNELS` 里配置的顺序依次尝试多个推送服务（子渠道），某个失败自动降级到下一个，全部失败该步骤才标红。

## 1. 切换通知方式

在仓库 **Settings → Secrets and variables → Actions → Variables** 中新建（或修改）：

| 名称 | 位置 | 值示例 |
| --- | --- | --- |
| `NOTIFY_CHANNEL` | Variable | `wechat` |
| `WECHAT_CHANNELS` | Variable | `serverchan,wxpusher,pushplus`（按优先级排序，只列想启用的子渠道） |

## 2. 配置至少一个子渠道

| 子渠道 | 变量 | 位置 | 说明 |
| --- | --- | --- | --- |
| `serverchan`（Server酱 Turbo，推荐首选） | `SERVERCHAN_SENDKEY` | Secret | [sct.ftqq.com](https://sct.ftqq.com) 微信扫码登录后复制 SendKey；需保持关注「方糖」服务号。免费 5 条/天（本项目每天 2 条足够，失败请求也计数） |
| `wxpusher` | `WXPUSHER_SPT` 或 `WXPUSHER_APP_TOKEN` + `WXPUSHER_UID` | Secret | [wxpusher.zjiecode.com](https://wxpusher.zjiecode.com)：最简路径是扫官方二维码拿 SPT 令牌（免建应用）；标准推送需创建应用取 `appToken` 并关注公众号取 UID。免费无每日条数限制；多个接收方逗号分隔 |
| `pushplus` | `PUSHPLUS_TOKEN` | Secret | [pushplus.plus](https://www.pushplus.plus) 关注公众号绑定。**需实名认证后才有免费额度**（200 次/天；实名流程收费，或开一个月会员免费实名） |

## 3. fallback 行为

- 按顺序发送：第一个发送成功即结束（日志 `wechat 渠道发送成功：serverchan：…` 标明实际使用的子渠道）；
- 某个子渠道失败（网络错误、HTTP 非 2xx、业务错误码）：日志打印原因，自动尝试下一个；
- 全部失败：步骤失败并打印完整提醒预览（不会静默丢失）；
- 顺序中未配置 key 的子渠道自动跳过（日志提示缺哪个变量）。

## 注意事项

- GitHub Actions 在境外，访问国内推送端点可能偶发变慢或失败——配置两个子渠道可互为兜底；
- Server酱 免费额度为 5 条/天，若与其他用途共用同一 SendKey 注意计数；
- 各服务额度与实名政策可能调整，接入前以官方页面为准；
- 想要更稳的兜底，可叠加 `mail` 渠道（见 [[自定义邮箱通知]]），但 `NOTIFY_CHANNEL` 一次只能选一种方式。
