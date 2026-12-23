# Research: 资源生成与版本巡检（as-built）

## Decision 1: 三个独立 Python 脚本，来源硬编码在脚本顶部

- **Decision**: `gfwlist.py`（4 个来源）、`chinalist.py`（3 个来源）、`china-ip.py`（3 个基础来源 + 18 个运营商 IP 文件）各自维护来源列表，通过 shell 管道 `curl -sfL ... | sed/grep/base64` 获取文本。
- **Rationale**: 每个资源独立演进与排障；来源变更只需改对应脚本；shell 管道过滤在本地易复现。
- **Alternatives considered**: 单一聚合脚本（失败定位难、职责耦合）；把来源做成配置文件（多一层解析与文档，当前规模收益低）。

## Decision 2: 单源失败告警继续，全源失败/空结果拒绝写文件

- **Decision**: 非零返回码或空结果计为失败源；若有效来源为 0，报 `ERROR: all N sources failed, refuse to write empty <file>` 并非零退出；部分失败输出 `[warn]` 并继续。
- **Rationale**: 上游站点经常个别故障，全部阻断会降低更新频率；但空表会破坏分流，必须硬拒绝。
- **Alternatives considered**: 任一源失败即失败（更新成功率太低）；忽略失败写空（灾难性）。

## Decision 3: 域名/ CIDR 清洗规则固定

- **Decision**: 域名脚本使用固定正则 `^(?=^.{3,255}$)[a-zA-Z0-9][a-zA-Z0-9\-]{0,62}(\.[a-zA-Z0-9][a-zA-Z0-9\-]{0,62})+$`、排除裸 IPv4、`sorted(set(...))` 每行一个；`china-ip.py` 用 `netaddr.IPSet` 分别聚合 v4/v6 并按 `iter_cidrs()` 顺序输出 v4 后 v6。
- **Rationale**: 与 overture suffix-tree 与 ipNetworkFile 解析要求兼容；排序保证 diff 稳定、提交可读。
- **Alternatives considered**: 不排序（每日 diff 噪声大）；用 ipaddress 汇总（netaddr 先到、已满足需求）。

## Decision 4: 质量闸门与压缩在 workflow 中而非脚本内

- **Decision**: `update-assets.yml` 的 Validate 步骤用 `wc -l` 检查 `gfwlist≥5000`、`china-ip≥500`、`chinalist≥5000`，不通过既非零退出；Compress 步骤 `xz -f -9 -k`；Commit 只添加 `.txt` 与 `.txt.xz`，无变化不提交。
- **Rationale**: 脚本可单独在本地调试不必依赖阈值；工作流强制闸门保证仓库数据底线；`.xz` 供 008 构建打包。
- **Alternatives considered**: 闸门写死在脚本（本地调试不便，阈值调整要改代码）；不存 `.xz` 让构建期现压（需要镜像外工具链与更多构建时间）。

## Decision 5: 巡检脚本自包含（无第三方 Python 依赖）

- **Decision**: `check-versions.py` 仅用标准库（`urllib.request`、`json`、`re`），用正则解析 Dockerfile，版本比较将字符串按非数字切为整数元组；通过 `GITHUB_STEP_SUMMARY` 输出表格。
- **Rationale**: 无需 pip；不依赖 Dockerfile 内部结构变化（只抓 ARG/ENV 行）；比较逻辑对常见 `x.y.z`/`x.y` 足够。
- **Alternatives considered**: 调第三方版本 API 库（增加依赖、部分源无 API）；用 Python 打包版本解析（对 npm/crates 等格式支持也不完全）。

## Decision 6: issue 去重 + 创建失败降级

- **Decision**: 仅当存在待更新项且有 `GH_TOKEN`/`GITHUB_REPOSITORY` 时，`GET /repos/{repo}/issues?state=open&per_page=100` 查找完全相同标题（含当日日期），不存在则 `POST` 创建并打 `dependencies` 标签；HTTP 异常只打印警告，脚本仍以 0 返回。
- **Rationale**: 标题带日期天然实现「同日不重复、跨日可提醒」；巡检不因 issue 权限/API 抖动而失败。
- **Alternatives considered**: 只有一条永久置顶 issue（需要 API 更新正文、状态管理复杂）；不带日期（去重后永远不再提醒）。

## Decision 7: 巡检查询源固定按官方渠道

- **Decision**: dnsproxy/AdGuardHome/cmake → GitHub `releases/latest`；overture → fork `tags[0]`；Go → `go.dev/dl/?mode=json` 首个；Node → `nodejs.org/dist/index.json` 最新 LTS；Rust → `static.rust-lang.org/dist/channel-rust-stable.toml` 的 `[pkg.rust] version`；Debian → trixie 页面最大 13.x。
- **Rationale**: 覆盖所有组件且无需令牌（GitHub API 避免限流时由 `GH_TOKEN` 提升配额）。
- **Alternatives considered**: 解析依赖仓库的 lock 文件（AGH 无统一 lock、Go/Node/Rust 混合难度大）；只用 GitHub Releases（Go/Node/Rust/Debian 不在其列）。

## 未决/已知事项

- AdGuardHome 当前为 `1.0.0-b.2` beta 线，`releases/latest` 不返回预发布，巡检可能报告「当前高于官方最新，请核对」误报（`HANDOVER.md` 已记录，暂不改）。
- `latest_versions()` 网络异常不捕获，任一查询失败会使巡检 job 失败；`fetch_issues`/`create_issue` 异常已降级。
- `ver_tuple` 对带预发布后缀版本按数字组比较，可能产生不符合语义化版本的结果（也滋养 AGH 误报）。
- `china-ip.py` 来源多达 21 个，任一站点结构变化会产生告警与部分缺漏，由行数闸门兜底。