# 触发器模式：极狐 GitLab

用 [极狐 GitLab](https://gitlab.cn)（jihulab.com）或自建 GitLab 当定时触发器：项目只需要一个 `.gitlab-ci.yml`，**不运行 moocflow 代码**，任务只花几秒调用 GitHub API。执行与通知都在 GitHub Actions 上完成。

- 额度消耗：job 仅数秒，按秒计费，400 计算分钟/月里可忽略；
- 定时时区：创建计划时指定 **Asia/Shanghai**（不指定按 UTC，会错 8 小时）；
- 平台限制：**定时计划无法写进文件**，需要在页面上创建一次；
- 前置：先完成 [[触发器模式]] 总纲页的 GitHub 仓库准备（fine-grained PAT + 删除 `remind.yml` 的 schedule 段）。

## 1. 新建项目放置 `.gitlab-ci.yml`

1. 新建一个**空白项目，只放下面这一个文件**（不必导入 moocflow 代码）；也可以在已导入的项目里替换现有 `.gitlab-ci.yml`（替换后该项目不再跑全流程）；
2. 确认默认分支为 `main`。

## 2. 配置 CI/CD Variables

在 **Settings → CI/CD → Variables** 添加：

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `GH_DISPATCH_PAT` | Variable，勾选 **Masked** | ✅ | GitHub fine-grained PAT（`github_pat_` 开头，满足 Masked 单行要求） |
| `GH_REPO` | Variable | ✅ | GitHub 仓库坐标 `owner/moocflow` |

如果勾选了 **Protected**，定时计划的目标分支必须是保护分支，否则作业读不到变量。

## 3. `.gitlab-ci.yml` 模板

```yaml
# 触发器模式：定时调 workflow_dispatch API 触发 GitHub Actions（项目只需本文件）
# 前置步骤见 wiki「触发器模式」总纲页；查后触发脚本与总纲页逐字一致
trigger-github:
  image: node:22
  timeout: 2 minutes
  rules:          # 只在定时计划与页面手动运行时建流水线，push 不触发
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
    - if: '$CI_PIPELINE_SOURCE == "web"'
  script:
    - |
      node --input-type=module <<'EOF'
      const repo = process.env.GH_REPO, pat = process.env.GH_DISPATCH_PAT;
      if (!repo || !pat) { console.error('缺少 GH_REPO / GH_DISPATCH_PAT'); process.exit(1); }
      const h = { Authorization: `Bearer ${pat}`, Accept: 'application/vnd.github+json' };
      const since = new Date(Date.now() - 5 * 3600e3).toISOString(); // 查重窗口 5 小时
      const { workflow_runs = [] } = await (await fetch(
        `https://api.github.com/repos/${repo}/actions/workflows/remind.yml/runs?per_page=20`,
        { headers: h })).json();
      const recent = workflow_runs.filter((r) => r.created_at > since &&
        (r.status === 'in_progress' || r.status === 'queued' ||
         (r.status === 'completed' && r.conclusion === 'success')));
      if (recent.length) { console.log('窗口内已有 run，跳过触发'); process.exit(0); }
      const res = await fetch(
        `https://api.github.com/repos/${repo}/actions/workflows/remind.yml/dispatches`,
        { method: 'POST', headers: h, body: JSON.stringify({ ref: 'main' }) });
      console.log(res.status === 204 ? '已触发' : `dispatch 失败: HTTP ${res.status}`);
      process.exit(res.status === 204 ? 0 : 1);
      EOF
```

单触发器部署不需要查重，可把 `script:` 里的脚本换成几行纯 curl（见 [[触发器模式-CNB]] 的极简变体，变量相同）。

## 4. 创建定时计划

**Build → Pipeline schedules → New schedule**：

1. Cron 填 `54 7,17 * * *`（5 段：分 时 日 月 周）；
2. Cron timezone 选 **Asia/Shanghai**；
3. Target branch 选 `main`；
4. 保存后确认计划状态为 Active。

也可以用 API 创建（命令同 [[快速开始-极狐GitLab]]）。

## 5. 验证

1. **Build → Pipelines → Run pipeline**（选择 `main`）手动运行一次：GitHub Actions 应出现一条 `workflow_dispatch` 触发的 run，随后正常收到通知；
2. 5 小时窗口内**再运行一次**：作业日志应显示「窗口内已有 run，跳过触发」，且 GitHub 侧没有新 run——查重生效；
3. 观察一次**真实定时触发**，确认计划按时创建流水线。

## 6. 常见问题

- **HTTP 422**：请求体带了未声明的 inputs（模板只带 `ref`），或 `remind.yml` 不在 `ref` 指向的分支 / 不含 `workflow_dispatch`；
- **HTTP 401 / 403**：PAT 过期、不是 fine-grained 令牌、没勾 `Actions: Read and write`，或 Repository access 没包含目标仓库；
- **push 后没有流水线**：正常，`rules` 只允许 schedule / web 触发；
- **定时没跑**：检查计划是否 Active、Cron timezone 是否设置、Target branch 是否正确、Protected 变量与分支保护是否匹配；
- **heredoc 报错**：`EOF` 必须在 YAML 解析后的行首，不要缩进。

平台选型与共有注意事项见 [[触发器模式]]。
