# 触发器模式：Cloudflare Workers

用 [Cloudflare Workers](https://workers.cloudflare.com) 的 Cron Triggers 当定时触发器。严格说它不是 CI：**零仓库文件，控制台全程配置**，免费版即可长期使用。Cron 触发与仓库活跃度、GitHub 调度负载完全无关，可靠性最高，适合做第二层冗余触发器。

- 额度消耗：每次调用 CPU 毫秒级，免费版每天 2 次可忽略；
- 定时时区：**UTC**（模板的 cron 已换算为北京 07:54 / 17:54）；
- 免费版每个 Worker 最多 5 条 cron（这里用 2 条）；
- 前置：先完成 [[触发器模式]] 总纲页的 GitHub 仓库准备（fine-grained PAT + 删除 `remind.yml` 的 schedule 段）。

## 1. 创建 Worker 并粘贴代码

1. 登录 [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages → Create → Worker**，起名（如 `moocflow-trigger`），先用默认代码部署；
2. **Edit code**：全选替换为下面的脚本，**Deploy**。

（控制台入口名称以当前版本为准。）

```js
// 触发器模式：查后触发，逻辑与 wiki「触发器模式」总纲页一致，仅适配 Worker 运行时
// 变量：GH_REPO（Text）、GH_DISPATCH_PAT（Secret）；cron 按 UTC 配置
export default {
  async scheduled(event, env, ctx) {
    const h = { Authorization: `Bearer ${env.GH_DISPATCH_PAT}`, Accept: 'application/vnd.github+json' };
    const since = new Date(Date.now() - 5 * 3600e3).toISOString(); // 查重窗口 5 小时
    const { workflow_runs = [] } = await (await fetch(
      `https://api.github.com/repos/${env.GH_REPO}/actions/workflows/remind.yml/runs?per_page=20`,
      { headers: h })).json();
    const recent = workflow_runs.filter((r) => r.created_at > since &&
      (r.status === 'in_progress' || r.status === 'queued' ||
       (r.status === 'completed' && r.conclusion === 'success')));
    if (recent.length) { console.log('窗口内已有 run，跳过触发'); return; }
    const res = await fetch(
      `https://api.github.com/repos/${env.GH_REPO}/actions/workflows/remind.yml/dispatches`,
      { method: 'POST', headers: h, body: JSON.stringify({ ref: 'main' }) });
    if (res.status !== 204) throw new Error(`dispatch 失败: HTTP ${res.status}`);
    console.log('已触发');
  },
};
```

非 204 抛错的作用：让这次 Cron 触发在 Cloudflare 的监控里标记为失败，便于发现。

## 2. 配置变量与 Secret

Worker → **Settings → Variables**（界面名以当前版本为准）添加：

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `GH_REPO` | Text | GitHub 仓库坐标 `owner/moocflow` |
| `GH_DISPATCH_PAT` | **Secret**（加密） | GitHub fine-grained PAT |

## 3. 添加 Cron Triggers

Worker → **Settings → Trigger Events → Cron Triggers** 添加两条（**UTC**，等于北京 07:54 / 17:54）：

```
54 23 * * *
54 9 * * *
```

换算规则：北京时间 − 8 小时（07:54 → 23:54 前一天，17:54 → 09:54）。改时段时自行换算。

## 4. 验证

1. **实测一次触发**：Cron Triggers 页面可能没有「立即运行」按钮——最简单的办法是临时添加一条几分钟后到点的 cron（注意按 UTC 换算），到点后在 **Logs**（Real-time Logs）里看输出；
2. GitHub Actions 应出现一条 `workflow_dispatch` 触发的 run，随后正常收到通知；
3. 5 小时窗口内再触发一次，日志应显示「窗口内已有 run，跳过触发」——查重生效；
4. 历史触发成功/失败可在 Worker 的 **Metrics** 里查看；
5. 本地调试：`wrangler dev --test-scheduled` 启动后访问 `http://localhost:8787/__scheduled`。

## 5. 常见问题

- **Cron 监控标红**：dispatch 非 204，看 Logs 里的错误信息（401 / 403 → PAT 问题；422 → 多传 inputs 或 `remind.yml` 不在 `ref` 分支，见 [[触发器模式]] 总纲）；
- **时间错位 8 小时**：忘记 cron 按 UTC 配置；
- **日志看不到**：Real-time Logs 需要先打开监听，再等触发发生；
- **没触发也没报错**：查重跳过属正常——窗口内已有成功或进行中的 run。

平台选型与共有注意事项见 [[触发器模式]]。
