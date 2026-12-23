# Feature Specification: 分流资源自动生成与依赖版本巡检工作流

**Feature Branch**: `009-repository-automation-workflows`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐 `.github/workflows/update-assets.yml`、`assets/*.py` 生成脚本与 `.github/workflows/check-versions.yml` + `.github/scripts/check-versions.py` 的行为规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 每日自动生成并提交三份分流资源 (Priority: P1)

GitHub Actions 每天 04:00 UTC 运行 Update Assets：Python 脚本从多个开源上游拉取数据、清洗、去重、排序，写出 `assets/*.txt`，经质量闸门校验后压缩为 `.xz`，有变化则自动提交回 `master`。

**Why this priority**: 分流表质量与新鲜度直接决定解析正确性；同时该工作流成功后会触发 Docker Build 重建镜像。

**Independent Test**: 在 Actions 手动 dispatch `Update Assets`，检查日志中行数、提交内容与随后触发的 Docker Build。

**Acceptance Scenarios**:

1. **Given** GitHub Actions 定时到 04:00 UTC 或手动 dispatch，**When** 工作流运行，**Then** 使用 Python 3.13 + `netaddr` 在 `assets/` 目录依次执行 `./gfwlist.py`、`./china-ip.py`、`./chinalist.py`。
2. **Given** 生成完成，**When** 进入 Validate 步骤，**Then** 打印三文件行数并检查 `gfwlist.txt ≥ 5000`、`china-ip.txt ≥ 500`、`chinalist.txt ≥ 5000`，任一不满足则任务失败且不提交。
3. **Given** 生成结果与仓库现有文件一致，**When** 执行提交，**Then** 输出 `No changes to commit` 且不产生空提交；有差异则用 `github-actions[bot]` 身份提交 `build: update assets YYYY-MM-DD` 并 push。
4. **Given** 工作流成功完成，**When** 触发 `workflow_run`，**Then** `Docker Build` 自动运行（见 008 规格）。

---

### User Story 2 - 任一上游失败时的容错与空数据保护 (Priority: P1)

上游站点经常抖动或改格式。脚本应跳过失败的来源并继续合并其余来源；但如果全部来源都失败（没有任何有效数据），必须非零退出，拒绝写入空文件。

**Why this priority**: 写入空资产会导致下一次镜像构建与更新破坏分流；单源失败则不应阻断每日更新。

**Independent Test**: 模拟部分 `curl` 失败与全部失败，检查 stderr 警告、输出内容与退出码。

**Acceptance Scenarios**:

1. **Given** 某个来源 `curl -sfL` 或管道失败（返回码非 0），**When** 运行脚本，**Then** 该来源被跳过，stderr 输出 `[warn] source failed: ...`，最后输出 `[warn] N/M sources failed`，其余来源结果正常写出，退出码 0。
2. **Given** 所有来源都失败，**When** 运行脚本，**Then** stderr 输出 `ERROR: all M sources failed, refuse to write empty <file>`，以非零退出码结束，且不写出目标文件。
3. **Given** `gfwlist.py` 或 `chinalist.py` 的合并结果，**When** 过滤，**Then** 仅保留符合域名正则 `^(?=^.{3,255}$)[a-zA-Z0-9][a-zA-Z0-9\-]{0,62}(\.[a-zA-Z0-9][a-zA-Z0-9\-]{0,62})+$` 且不是裸 IPv4 的条目，按字典序排序、每行一个、末尾换行。
4. **Given** `china-ip.py` 的输入包含 CIDR、单 IP、非法条目与 IPv6，**When** 合并，**Then** 非法条目仅告警跳过；合法项按协议归入 IPv4/IPv6 `IPSet`，输出先 IPv4 聚合后的 CIDR 列表、后 IPv6 聚合后的 CIDR 列表。

---

### User Story 3 - 每周巡检依赖版本并创建提醒 issue (Priority: P2)

每周一 00:00 UTC，Check Versions 解析 Dockerfile 版本矩阵，查询各组件官方最新版本，输出对照表到日志与 job summary；发现更新时自动创建（去重）issue 并标注大版本需用户决策。

**Why this priority**: 辅助维护节奏，不直接参与运行时；但能避免错过安全/功能更新。

**Independent Test**: 手动 dispatch `Check Versions`，检查 job summary 表格与是否生成 `[版本更新]` issue。

**Acceptance Scenarios**:

1. **Given** Dockerfile 当前内容，**When** 脚本解析，**Then** 提取 debian、node、rust、golang、dnsproxy、overture、adguard 版本与 cmake 约束 `cmake>=<lo>,<hi>`；任一解析失败标注 `解析失败` 并进入待更新列表。
2. **Given** 查询到的最新版与当前版本相同，**Then** 状态为 `✅ 最新`；当前低于最新且主版本不变为 `⚠️ 有新版本`，主版本变大（如 0.x→1.x 或 1.x→2.x）为 `🔔 大版本升级，需用户决策`；当前高于官方最新为 `❓ 当前高于官方最新，请核对`。
3. **Given** cmake，**When** 比较，**Then** 判断最新版是否落在 Dockerfile 声明的 `[lo, hi)` 区间：在区间内 `✅ 约束内`，否则 `🔴 约束失效，需修改 Dockerfile` 并进入待更新列表。
4. **Given** 存在待更新项、配置了 `GH_TOKEN` 与 `GITHUB_REPOSITORY`，**When** 检查 open issues，**Then** 标题 `[版本更新] ClearDNS 依赖有新版本 (YYYY-MM-DD)` 不存在时创建带 `dependencies` 标签的 issue，正文含组件/当前/最新/类型表格与「大版本需用户决策；overture 为 fork」提示；已存在同标题则跳过。
5. **Given** 创建 issue 返回 HTTP 错误或其他异常，**When** 执行，**Then** stderr 输出跳过提示并以退出码 0 结束（不阻断巡检）；版本表格已写入 stdout 与 `GITHUB_STEP_SUMMARY`。

### Edge Cases

- `update-assets.yml` 的 push 仅添加 `assets/*.txt` 与 `assets/*.txt.xz`；脚本目录下的 `__pycache__` 即使产生也不入库（未加入 add 列表）。
- 三个脚本依赖 `curl`、shell 管道（sed/grep/base64）与 Python 3.13；`china-ip.py` 额外依赖 `netaddr`。
- `china-ip.py` 的来源除 `misakaio/chnroutes2`、`metowolf/iplist`、`17mon/china_ip_list` 外，还包含 `gaoyifan.github.io/china-operator-ip` 的 18 个运营商文件（`china/cmcc/chinanet/unicom/tietong/cernet/cstnet/drpeng/googlecn` 及其 `6` 后缀）；域名脚本来源见 `assets/README.md` 与各脚本顶部列表。
- `check-versions.py` 的版本比较把版本号按非数字字符切分为整数元组（`1.0.3` → `(1,0,3)`），因此预发布后缀可能产生非预期比较结果。
- 备注：AdGuardHome 走 `releases/latest`（跳过预发布）；当前跟踪 1.0.3 稳定线，与 latest 一致。若日后回退到 `1.0.0-b.x` 或跟踪 `1.1.0-b.x` 预发布，巡检会因 latest 不含预发布而报不匹配，属已知误报，暂不改脚本。
- `latest_versions()` 的网络请求异常不在脚本内捕获，查询失败会使该次 job 失败；仅创建 issue 的失败被降级为警告。
- job summary 仅在 `GITHUB_STEP_SUMMARY` 环境变量存在时写入；本地运行只打印 stdout 表格。
- 工作流 `check-versions.yml` 只授予 `contents: read` 与 `issues: write`，不修改仓库文件。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `update-assets.yml` 必须由每日 `cron: '0 4 * * *'` 与 `workflow_dispatch` 触发，运行于 `ubuntu-26.04`，权限 `contents: write`。
- **FR-002**: 工作流必须使用 `actions/checkout@v5`、`actions/setup-python@v6`（Python `3.13`），安装 `netaddr`，在 `assets` 目录依次执行三个生成脚本。
- **FR-003**: Validate 步骤必须检查 `gfwlist.txt ≥ 5000` 行、`china-ip.txt ≥ 500` 行、`chinalist.txt ≥ 5000` 行，不满足必须使 job 失败。
- **FR-004**: Compress 步骤必须对三个 `.txt` 执行 `xz -f -9 -k`，保留原文本并生成 `.xz`。
- **FR-005**: Commit 步骤必须以 `github-actions[bot]`（邮箱 `41898282+github-actions[bot]@users.noreply.github.com`）提交 `assets/*.txt` 与 `assets/*.txt.xz`，无差异时不提交，有则提交信息 `build: update assets <UTC YYYY-MM-DD>` 并 push。
- **FR-006**: `gfwlist.py`、`chinalist.py`、`china-ip.py` 必须各自汇总多来源（通过 `curl -sfL` 管道），单源失败告警并继续，全部来源失败或无有效条目必须非零退出且不写文件。
- **FR-007**: 域名脚本必须按内置域名正则过滤、排除裸 IPv4、去重、排序并每行输出一个；`china-ip.py` 必须按 IPv4/IPv6 分别用 `netaddr.IPSet.iter_cidrs()` 聚合输出。
- **FR-008**: `check-versions.yml` 必须由每周一 `cron: '0 0 * * 1'` 与 `workflow_dispatch` 触发，运行于 `ubuntu-26.04`，权限 `contents: read` + `issues: write`，执行 `python3 .github/scripts/check-versions.py --repo "$PWD"` 并注入 `GH_TOKEN=${{ secrets.GITHUB_TOKEN }}`。
- **FR-009**: 版本核对脚本必须从 Dockerfile 解析 `ARG DEBIAN`、`ARG NODE`、`ARG RUST`、`ARG GOLANG`、`ENV DNSPROXY`、`ENV OVERTURE`、`ENV ADGUARD`、cmake 约束；按 009 用户故事 3 的规则查询官方最新版本（overture 取 fork tags 首个、node 取最新 LTS、debian 取 trixie 页面最大 13.x、cmake 取最新 release、rust 取 stable channel 版本）。
- **FR-010**: 脚本必须输出 Markdown 对照表到 stdout 与 `GITHUB_STEP_SUMMARY`（若设置），列出当前版本、最新稳定版与状态；有更新时打印更新项清单并标注大版本/小版本。
- **FR-011**: 仅当存在待更新项且 `GH_TOKEN` 与 `GITHUB_REPOSITORY` 均存在时尝试创建 issue；标题为 `[版本更新] ClearDNS 依赖有新版本 (<本地日期 YYYY-MM-DD>)`，创建前用 open issues 列表按完全相同标题去重；HTTP/其他异常降级为 stderr 警告。
- **FR-012**: 脚本在缺少 `--repo` 目标 Dockerfile 时返回退出码 1，其余正常路径返回 0。

### Key Entities

- **分流资源三件套**：`assets/gfwlist.txt`、`assets/china-ip.txt`、`assets/chinalist.txt` 及对应 `.xz`，由 Actions 每日回写。
- **依赖版本矩阵**：Dockerfile 解析结果（debian/golang/node/rust/dnsproxy/adguard/overture/cmake 约束）。
- **巡检 issue**：带 `dependencies` 标签的 `[版本更新]` 提醒。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 手动 dispatch `Update Assets` 一次完整成功：三文件行数满足阈值，`.txt` 与 `.txt.xz` 同步更新并被提交推送（无变化时为空提交保护）。
- **SC-002**: 在 `cron` 触发日，Update Assets 成功后自动出现对应的 Docker Build 运行记录。
- **SC-003**: 人为让某脚本全部上游不可达时，脚本退出码非 0，工作流 Validate 前即失败，仓库三文件保持原状。
- **SC-004**: 手动 dispatch `Check Versions` 后 job summary 出现 8 行组件的 Markdown 表格；存在更新时创建且仅创建一条当日标题的 issue。
- **SC-005**: 模拟 issue 创建 403/无 Issues 权限时，工作流仍成功，日志含跳过提示，版本表格仍可见。

## Assumptions

- Actions runner 可访问 GitHub 上游、`go.dev`、`nodejs.org`、`static.rust-lang.org`、`debian.org`、`raw.githubusercontent.com` 等公网地址；海外 runner 直连不做国内镜像优化。
- `assets/README.md` 与脚本顶部列表可能随上游调整而更新，规格以脚本当前来源集合为准。
- 每日资源新鲜度依赖该工作流的成功；若某日上游全挂，不提交空文件是预期保护。
- 版本升级的执行（修改 Dockerfile / 合并 PR / 重建镜像）不由本工作流完成，仍需人工/维护会话按 `HANDOVER.md` 流程拍板。

## Source Anchors (as-built)

- `.github/workflows/update-assets.yml`、`.github/workflows/check-versions.yml`
- `.github/scripts/check-versions.py`
- `assets/gfwlist.py`、`assets/china-ip.py`、`assets/chinalist.py`、`assets/README.md`
- `Dockerfile` — 被解析的版本矩阵
- `HANDOVER.md` — §五 CI 说明、§八 已知误报