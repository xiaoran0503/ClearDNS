# Data Model: 资源生成与版本巡检

## Entity: 分流资源产物（仓库 `assets/`）

| 文件 | 来源数 | 过滤/处理 | 质量闸门 | 行数规模（参考） |
| --- | --- | --- | --- | --- |
| `gfwlist.txt` / `.xz` | 4 | 域名正则 + 排除裸 IPv4 + 排序去重 | `≥ 5000` | 约 7800 |
| `china-ip.txt` / `.xz` | 21（3 通用 + 18 运营商） | IPNetwork/IPAddress 容错 → IPv4/IPv6 IPSet → CIDR 聚合 | `≥ 500` | 约 1 万 |
| `chinalist.txt` / `.xz` | 3 | 域名正则 + 排除裸 IPv4 + 排序去重 | `≥ 5000` | 约 13.5 万 |

## Entity: 版本矩阵解析结果（`check-versions.py`）

| 组件 key | Dockerfile 解析模式 | 最新版本来源 | 判定类型 |
| --- | --- | --- | --- |
| debian | `ARG DEBIAN=...` | `debian.org/releases/trixie/` 页面最大 13.x | minor（13.x 序列） |
| node | `ARG NODE=...` | `nodejs.org/dist/index.json` 最新 LTS 的 `version` | minor |
| rust | `ARG RUST=...` | `static.rust-lang.org/dist/channel-rust-stable.toml` `[pkg.rust] version` | minor |
| golang | `ARG GOLANG=...` | `go.dev/dl/?mode=json` 首项 `version` | minor |
| dnsproxy | `ENV DNSPROXY=...` | `api.github.com/repos/AdguardTeam/dnsproxy/releases/latest` | minor |
| overture | `ENV OVERTURE=...` | `api.github.com/repos/xiaoran0503/overture/tags` 首个 | minor |
| adguard | `ENV ADGUARD=...` | `api.github.com/repos/AdguardTeam/AdGuardHome/releases/latest` | minor（跟踪稳定线；预发布不在 latest，条件性误报） |
| cmake | `cmake>=<lo>,<hi>`（pip install 行） | `api.github.com/Kitware/CMake/releases/latest` | 约束区间 `[lo, hi)` |

## Entity: 版本状态枚举

| 状态 | 条件 | 计入待更新 |
| --- | --- | --- |
| `解析失败` | Dockerfile 未匹配到 | 是 |
| `✅ 最新` | 当前 == 最新 | 否 |
| `⚠️ 有新版本` | 当前 < 最新 且主版本相同 | 是 |
| `🔔 大版本升级，需用户决策` | 当前 < 最新 且主版本不同 | 是（标记大版本） |
| `❓ 当前高于官方最新，请核对` | 当前 > 最新 | 否 |
| `✅ 约束内` / `🔴 约束失效，需修改 Dockerfile` | 仅 cmake：最新是否在区间 | 前者否，后者是 |

版本元组化：`ver_tuple(s) = 取 s 中连续数字段转 int`（如 `1.0.3 → (1,0,3)`，`26.15.1-trixie → (26,15,1)`）。

## Entity: 巡检 issue

| 字段 | 值 |
| --- | --- |
| 标题 | `[版本更新] ClearDNS 依赖有新版本 (YYYY-MM-DD)`（本地日期） |
| 标签 | `dependencies` |
| 正文 | Markdown 表：组件 \| 当前 \| 最新 \| 类型；大版本项追加决策提示；注明 overture 为 fork、升级流程参考 `HANDOVER.md` |
| 去重键 | open issues 中完全相同标题 |

## 状态转换（Update Assets 一次运行）

```text
schedule/dispatch
 → 生成三份 txt（单源失败告警继续；全源失败→非零退出，不写文件）
 → Validate 行数闸门（不过→job 失败，不提交）
 → xz -f -9 -k
 → Commit：有差异？ 有→bot 提交并 push；无→No changes to commit
 → success → workflow_run 触发 Docker Build
```

## 状态转换（Check Versions 一次运行）

```text
schedule/dispatch
 → 解析 Dockerfile（缺 --repo/Dockerfile → exit 1）
 → 查询各组件最新版本（异常未捕获→job 失败）
 → 打印 stdout 表 + GITHUB_STEP_SUMMARY
 → 有待更新项 且 TOKEN/REPO 存在？
     → 查 open issues 同标题？ 存在→skip；不存在→POST issue（失败→stderr 警告）
 → exit 0
```