# 触发器模式：腾讯云 CNB

用 [CNB](https://cnb.cool)（cnb.cool）当定时触发器：仓库只需要一个 `.cnb.yml` 文件，**不运行 moocflow 代码**，任务只花几秒调用 GitHub API。执行与通知都在 GitHub Actions 上完成。

- 额度消耗：每次仅数秒，160 核时/月的免费额度里可忽略；
- 定时时区：CNB 固定 **Asia/Shanghai**，cron 直接写北京时间；
- 前置：先完成 [[触发器模式]] 总纲页的 GitHub 仓库准备（fine-grained PAT + 删除 `remind.yml` 的 schedule 段）。

## 1. 建密钥仓库存放 PAT

1. 新建一个 **密钥仓库**（只能网页编辑，不能 clone），在其中新建 `trigger.yml`：

   ```yaml
   GH_DISPATCH_PAT: "github_pat_xxxx..."
   ```

2. 如果定时流水线提示无权读取密钥，按 CNB 文档在密钥文件里配置 `allow_slugs` / `allow_events` / `allow_branches`（同 [[快速开始-CNB]] 的说明）。

## 2. 放置 `.cnb.yml`

推荐**新建一个极简仓库，只放这一个文件**（不必导入 moocflow 代码）；也可以在已导入的仓库里替换现有 `.cnb.yml`（替换后该仓库不再跑全流程）。

```yaml
# 触发器模式：北京时间 07:54 / 17:54 调 workflow_dispatch API 触发 GitHub Actions
# 前置步骤见 wiki「触发器模式」总纲页；查后触发脚本与总纲页逐字一致
main:                                # 顶层键 = 分支名，默认分支不是 main 时要改
  "crontab: 54 7,17 * * *":          # 北京 07:54 / 17:54，一条 cron 覆盖两个时段
    - name: dispatch github actions
      docker:
        image: node:22
      imports:                       # 从密钥仓库注入 GH_DISPATCH_PAT
        - https://cnb.cool/<密钥仓库路径>/-/blob/main/trigger.yml
      env:
        GH_REPO: "<owner>/moocflow"  # GitHub 仓库坐标
      stages:
        - name: check then dispatch
          script: |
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
      timeout: 2m
```

要点：

- `crontab` 由本文件声明，推送后到 **云原生构建 → 定时任务** 页面确认同步成功；
- 执行身份是「最后添加或修改该 crontab 并推送的用户」；该用户被移出仓库后任务会失败，需要重新推送一次配置；
- 单触发器部署不需要查重，可把整个 `stages:` 换成下面的极简变体（其余不变）：

  ```yaml
  stages:
    - name: dispatch
      script: |
        curl -fsS -o /dev/null -X POST \
          "https://api.github.com/repos/${GH_REPO}/actions/workflows/remind.yml/dispatches" \
          -H "Authorization: Bearer ${GH_DISPATCH_PAT}" \
          -H "Accept: application/vnd.github+json" \
          -d '{"ref":"main"}'
  ```

## 3. 验证

1. 流水线页面**手动运行一次**：GitHub 仓库的 Actions 应出现一条 `workflow_dispatch` 触发的 run，随后正常收到通知；
2. 5 小时窗口内**再手动运行一次**：日志应显示「窗口内已有 run，跳过触发」，且 GitHub 侧没有新 run——查重生效；
3. 观察一次**真实定时触发**，确认 CNB 定时任务可靠（首次接入建议实测）。

## 4. 常见问题

- **HTTP 422**：请求体带了未声明的 inputs（模板只带 `ref`），或 `remind.yml` 不在 `ref` 指向的分支 / 不含 `workflow_dispatch`；
- **HTTP 401 / 403**：PAT 过期、不是 fine-grained 令牌、没勾 `Actions: Read and write`，或 Repository access 没包含目标仓库；
- **没触发也没报错**：查重跳过属正常——窗口内已有成功或进行中的 run；
- **定时没跑**：见 [[快速开始-CNB]] 常见问题（定时任务页同步、分支键名、执行身份）；
- **heredoc 报错**：`EOF` 必须在 YAML 解析后的行首，不要缩进。

平台选型与共有注意事项见 [[触发器模式]]。
