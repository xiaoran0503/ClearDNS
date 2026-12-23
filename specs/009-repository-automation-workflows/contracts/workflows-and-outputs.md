# Contract: 自动化工作流与脚本输出

## 1. `Update Assets` 工作流（`.github/workflows/update-assets.yml`）

| 项 | 值 |
| --- | --- |
| 触发 | `schedule: '0 4 * * *'`（UTC）、`workflow_dispatch` |
| Runner | `ubuntu-26.04` |
| 权限 | `contents: write` |
| 步骤 | checkout@v5 → setup-python@v6（`3.13`）→ `pip install netaddr` → 在 `assets/` 执行 `./gfwlist.py`、`./china-ip.py`、`./chinalist.py` → Validate → Compress → Commit → Push |
| Validate | `gfwlist.txt ≥ 5000`、`china-ip.txt ≥ 500`、`chinalist.txt ≥ 5000` 行，打印三份 `wc -l` |
| Compress | `xz -f -9 -k gfwlist.txt china-ip.txt chinalist.txt` |
| Commit 身份 | `github-actions[bot]` / `41898282+github-actions[bot]@users.noreply.github.com` |
| Commit 范围 | `assets/*.txt`、`assets/*.txt.xz` |
| 提交信息 | `build: update assets YYYY-MM-DD`（UTC 日期） |
| 空变更 | 输出 `No changes to commit`，不提交不 push |

## 2. 生成脚本 CLI 契约

| 脚本 | 依赖 | 标准输出/错误 | 退出码 |
| --- | --- | --- | --- |
| `assets/gfwlist.py` | `curl`、shell 管道（`sed`/`grep`/`base64`） | stdout 仅域名列表（排序、去重、每行一个、末尾换行）；stderr `[warn]`/`ERROR:` | 0 成功（含部分源失败）；1 全部源失败/空结果 |
| `assets/chinalist.py` | 同上 | 同上 | 同上 |
| `assets/china-ip.py` | `curl`、管道、Python `netaddr` | stdout 先 IPv4 CIDR 后 IPv6 CIDR，每行一个；stderr 失败/非法条目告警 | 0 成功（含部分源失败/个别非法条目）；1 全部源失败/空结果 |

## 3. `Check Versions` 工作流（`.github/workflows/check-versions.yml`）

| 项 | 值 |
| --- | --- |
| 触发 | `schedule: '0 0 * * 1'`（UTC 每周一）、`workflow_dispatch` |
| Runner | `ubuntu-26.04` |
| 权限 | `contents: read`、`issues: write` |
| 命令 | `python3 .github/scripts/check-versions.py --repo "$PWD"` |
| 环境 | `GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}` |

## 4. `check-versions.py` 契约

```text
用法: python3 .github/scripts/check-versions.py --repo <仓库根>
退出码: 0 正常（含 issue 创建失败降级）；1 目标 Dockerfile 不存在/参数错误
输出: stdout Markdown 表；GITHUB_STEP_SUMMARY 追加同表（若环境变量存在）
```

表格列：`组件 | 当前版本 | 最新稳定版 | 状态`（或等价列名，以脚本实际为准）。状态文案见 `data-model.md` 版本状态枚举。

Issue 创建：

```http
POST /repos/{owner}/{repo}/issues
{
  "title": "[版本更新] ClearDNS 依赖有新版本 (YYYY-MM-DD)",
  "body": "<Markdown 表 + 决策提示>",
  "labels": ["dependencies"]
}
```

- 前置：`GH_TOKEN` 与 `GITHUB_REPOSITORY` 均存在且有待更新项；
- 去重：`GET /repos/{owner}/{repo}/issues?state=open&per_page=100` 标题完全一致则跳过；
- 失败处理：HTTP/其他异常打印警告，继续返回 0。

## 5. 与 Docker Build 的联动契约

- `Update Assets` 成功 `completed` → `Docker Build` 的 `workflow_run` 分支自动构建；
- `Docker Build` 的 `push` 触发忽略 `assets/**`，因此 Update Assets 的提交不会再次直接触发构建（避免双重构建）。