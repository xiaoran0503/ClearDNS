# Implementation Plan: 分流资源自动生成与依赖版本巡检工作流

**Branch**: `009-repository-automation-workflows` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

仓库含两条自动化 GitHub Actions：① `Update Assets` 每日 04:00 UTC（及手动）用 Python 3.13 + netaddr 运行 `assets/gfwlist.py`、`china-ip.py`、`chinalist.py`，从多个开源上游拉取并清洗域名/IP 列表，经 5000/500/5000 行数闸门后 `xz -9 -k` 并自动提交回 `master`；成功后以 `workflow_run` 带动 `Docker Build`。② `Check Versions` 每周一 00:00 UTC（及手动）解析 Dockerfile 版本矩阵，与各官方最新版本对比，输出 Markdown 表到日志/job summary，存在更新时创建去重（按当日标题）的 `[版本更新]` issue（带 `dependencies` 标签），创建失败降级为警告。

## Technical Context

**Language/Version**: Python 3.13（`urllib.request`、正则、`subprocess`/shell 管道）；GitHub Actions YAML；Bash（`curl -sfL`、`sed`、`grep`、`base64`、`xz`）

**Primary Dependencies**: `netaddr`（仅 `china-ip.py`）、`curl`（P1 上游数据源）、`actions/checkout@v5`、`actions/setup-python@v6`

**Storage**: 仓库内 `assets/gfwlist.txt`、`china-ip.txt`、`chinalist.txt` 及 `.xz`；GitHub Issues（巡检提醒）

**Testing**: 手动 `workflow_dispatch` 运行并检查日志/行数/summary/issue；脚本可在本地运行（需网络与 netaddr，不写仓库）

**Target Platform**: GitHub Actions `ubuntu-26.04`（海外 runner 直连官方源）

**Project Type**: CI 工作流 + Python/Bash 数据脚本

**Performance Goals**: Update Assets 需下载 4+3+21 个来源，受上游响应速度影响，无严格 SLO；Check Versions 约 8 个 HTTP 查询秒级完成

**Constraints**: 任意脚本全部来源失败必须非零退出且不写空文件；不引入私有依赖；issue 创建需 `issues: write`；工作流不执行依赖升级

**Scale/Scope**: 3 个资产脚本（合计约 250 行 Python）+ 1 个版本巡检脚本（约 350 行）+ 2 个工作流

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | N/A | 本特性不触碰运行时配置 |
| II 固定链路 | N/A | 不触碰 DNS 链路 |
| III 进程监督 | N/A | Actions job 级 |
| IV Actions/Debian | PASS | 资源与版本巡检均在 Actions 完成；运行时仍 Debian（008） |
| V 可追溯 | PASS | 提交信息带日期；issue 标题带日期；巡检表展示当前/最新版本与决策提示 |
| VI 资源完整性 | PASS | 行数闸门 + 全源失败拒绝写文件 + 单源失败告警继续；xz 与 txt 同步提交 |
| VII 安全边界 | PASS | 最小权限（update: contents write；check: contents read + issues write）；不引入第三方 Action 风险（仅官方） |

**Post-Design Re-check**: PASS。已知：AdGuardHome 若跟踪预发布线，`releases/latest` 不含预发布会产生条件性误报、`check-versions.py` 网络异常未捕获、`china-ip.py` 依赖多来源可用性。

## Project Structure

```text
specs/009-repository-automation-workflows/
├── plan.md
├── research.md
├── data-model.md
├── contracts/workflows-and-outputs.md
├── quickstart.md
├── tasks.md
└── spec.md

.github/
├── workflows/
│   ├── update-assets.yml
│   └── check-versions.yml
└── scripts/
    └── check-versions.py
assets/
├── gfwlist.py
├── china-ip.py
├── chinalist.py
├── README.md
├── gfwlist.txt / .txt.xz
├── china-ip.txt / .txt.xz
└── chinalist.txt / .txt.xz
```

**Structure Decision**: 生成脚本与其产物同置 `assets/`（工作流 `cd assets` 执行）；巡检脚本独立放 `.github/scripts/`；不改动运行时 C/Rust 代码。