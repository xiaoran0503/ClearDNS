# Feature Specification: 分流资源加载、定时更新与合并

**Feature Branch**: `007-asset-lifecycle-and-updates`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐内置 `/assets.tar.xz` 解压、自定义规则合并、运行期按 cron 拉取更新（Rust assets 库）、原子写盘与 overture 重载的规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 启动时解压内置资源并与自定义规则合并 (Priority: P1)

镜像自带 `/assets.tar.xz`（包含 `gfwlist.txt`、`china-ip.txt`、`chinalist.txt`）。启动时若 `/cleardns/assets/<file>` 不存在则解压，然后把 `/cleardns/assets/<file>` 追加到 `/etc/cleardns/<file>`（该文件先写入用户在 `diverter` 段配置的自定义规则）。

**Why this priority**: 没有规则文件的 overture 无法分流；合并顺序决定自定义规则是否保留。

**Independent Test**: 挂载只含内置资源的镜像并附加自定义 `diverter.chinalist`，启动后检查 `/etc/cleardns/chinalist.txt` 首行是自定义规则、后续是内置资源且行数等于两者之和。

**Acceptance Scenarios**:

1. **Given** `/cleardns/assets/gfwlist.txt` 不存在，**When** 启动加载分流器，**Then** 执行 `tar xf /assets.tar.xz -C /cleardns/assets/ gfwlist.txt` 并校验文件存在；三个资源文件同理。
2. **Given** `/cleardns/assets/gfwlist.txt` 已存在，**When** 重启，**Then** 跳过解压、保留已有文件（可能是上次运行期更新的结果）。
3. **Given** `diverter.chinalist: ["example.local"]` 且内置 chinalist 有 N 行，**When** 启动完成，**Then** `/etc/cleardns/chinalist.txt` 第 1 行为 `example.local`，其后为内置资源 N 行；`gfwlist.txt`、`china-ip.txt` 无自定义项时仅含内置资源。
4. **Given** `assets.disable=true`，**When** 启动，**Then** 不解压 `/assets.tar.xz`、不追加内置资源，`/etc/cleardns/*.txt` 只包含自定义规则（可为空文件）。

---

### User Story 2 - 按 cron 定时拉取更新并热重载分流规则 (Priority: P1)

默认每天按 `assets.cron`（默认 `0 5 * * *`）触发更新。更新器按 `assets.update` 为每个资产拉取全部来源、合并去重，成功则原子替换 `/cleardns/assets/<file>`，再重建合并文件并重启 overture 使新规则生效。

**Why this priority**: 分流数据持续变化；能自动刷新是 ClearDNS 维护线的核心能力。

**Independent Test**: 配置一个本地 HTTP 服务提供新列表，设置 `assets.cron` 为下一分钟，观察 `/cleardns/assets/` 与 `/etc/cleardns/` 文件更新、overture 重启与日志。

**Acceptance Scenarios**:

1. **Given** `assets.disable=false`，**When** crontab 触发，**Then** root crontab 执行 `kill -14 <cleardns_pid>`；`SIGALRM` 处理器仅置 `ASSETS_PENDING`，主循环在信号上下文外执行更新。
2. **Given** `assets.disable=false`，**When** 编排器完成子进程启动，**Then** 立即向自身发送一次 `SIGALRM` 触发启动期更新，不等第一个 cron 周期。
3. **Given** 资产 `gfwlist.txt` 配置两个远程来源，**When** 更新，**Then** 两个来源都成功才写出结果；任一失败则该资产保持旧文件并记录 `Asset \`gfwlist.txt\` update failed`。
4. **Given** 更新成功，**When** 资产写盘后，**Then** `/etc/cleardns/{gfwlist,china-ip,chinalist}.txt` 被重置为「自定义规则 + 最新 `/cleardns/assets/` 内容」并追加；随后执行 `pgrep overture | xargs -r kill`，由编排器在约 1 秒后重启 overture。
5. **Given** `assets.update` 为空列表，**When** 更新触发，**Then** 记录 `Skip update assets` 并直接返回。

---

### User Story 3 - 多来源抓取、校验与原子写盘 (Priority: P1)

Rust `assets` 静态库负责实际下载：支持 HTTP(S) 远程与本地文件来源，逐行清洗去重，HTTP 状态码非 2xx 视为失败，写盘先写 `.tmp` 再改名，避免半截文件被 overture 读到。

**Why this priority**: 资源文件是安全关键输入；一个错误页或半截写入会破坏分流。

**Independent Test**: 用本地 HTTP 返回 404、超时、正常文本与本地相对路径，分别验证失败保持旧文件、成功合并去重并原子替换。

**Acceptance Scenarios**:

1. **Given** 来源以 `http://` 或 `https://` 开头，**When** 抓取，**Then** 使用 HTTP 客户端请求，超时 120 秒，瞬时错误按指数退避（底数 2，重试间隔 5s–60s）最多重试 2 次（总请求最多 3 次）；响应状态码不是 2xx 直接失败，不把错误页当作内容。
2. **Given** 来源为相对路径（不以 `/` 开头），**When** 抓取，**Then** 相对于 `/cleardns/assets/` 解析；绝对路径原样读取；普通文件读取失败视为失败。
3. **Given** 两个来源分别含 `"  abc  \n\n123"` 与 `"123\n456\r\n"`，**When** 合并，**Then** 结果按首次出现顺序去重为 `abc`、`123`、`456`，每行去除首尾空白并丢弃空行，输出每个元素后跟 `\n`。
4. **Given** 抓取成功，**When** 写盘，**Then** 先写 `<file>.tmp` 再 `rename` 覆盖 `<file>`；写/改名失败只记录警告。
5. **Given** 配置的来源列表为空或 null，**When** 更新，**Then** 视为抓取 0 条成功并写出空文件（现有行为，配置方应避免空列表覆盖内置资产）。

### Edge Cases

- 资产项顺序与 `assets.update` 在配置文件中的顺序一致；`assets.update` 可包含三个已知文件之外的名称，它们也会更新到 `/cleardns/assets/`，但不会被合并进 `WORK_DIR`，overture 也不读取。
- 只有 `gfwlist.txt`、`china-ip.txt`、`chinalist.txt` 三个文件参与「自定义 + 内置」合并与 overture 加载。
- 更新期间任一资产失败不影响其他资产继续更新；所有资产处理完后仍会重建合并文件并重启 overture（即使三者全部失败，重启也无害）。
- 解压失败只记录 `Extract asset ... failed` 警告，不阻断启动；后续 `overture` 可能因缺少规则文件而分流退化。
- crontab 加载时 `check_cron_expression` 要求：非空、长度 ≤256、不含制表符、恰好 5 个以空格分隔的字段、字符集仅 `0-9 * , / -`；不合法则 `log_fatal` 退出，不写入 root crontab。
- root crontab 文件内容为 `<cron>\tkill -14 <pid>\n`（末尾必须有换行），权限强制 `0600`、属主 `root:root`，否则 vixie-cron 会忽略。
- `SIGALRM` 与 `SIGCHLD` 处理均为「只置标志，主循环处理」，更新过程不会被信号处理函数重入；更新运行在主循环中，期间子进程退出会延后到本次更新结束再处理。
- assets 禁用时 crontab 不启动、不写 crontab 文件、不安装更新用途的 SIGALRM 触发（信号处理器仍安装但不会触发）。
- 远程内容更新不受 GHA 构建期缓存影响，但若用户配置多个来源，任一来源返回 200 的空文本会使合并结果可能为空；当前无最低行数闸门（闸门只在 CI 的 Update Assets 工作流，见 009 规格）。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: 启动加载分流器时，必须在 `assets.disable=false` 条件下创建 `/cleardns/assets/`，并对三个内置文件逐个执行：目标已存在则跳过；否则 `tar xf /assets.tar.xz -C /cleardns/assets/ <file>` 并校验存在。
- **FR-002**: `WORK_DIR` 下三个规则文件必须先由 `cleardns` 写入对应用户自定义列表（`diverter.gfwlist`、`diverter.china-ip`、`diverter.chinalist`，每项一行），再在 assets 启用时追加 `/cleardns/assets/<file>` 的内容。
- **FR-003**: 自定义列表指针必须被保存，供每次更新后重新生成「自定义在前 + 内置资源在后」的合并文件。
- **FR-004**: `assets.disable=true` 时必须跳过解压、资源追加、Crontab 进程与启动期/定时更新，仅保留自定义规则写入。
- **FR-005**: `assets.disable=false` 时，`cleardns` 必须在 `WORK_DIR` 生成 root crontab（`/var/spool/cron/crontabs/root`），内容为 `<assets.cron>\tkill -14 <cleardns_pid>\n`，并设置为 `0600 root:root`，随后以 `crond -f`（debug 时 `-l 0`）启动 Crontab 进程。
- **FR-006**: crontab 表达式写入前必须校验：非空、长度 1–256、不含 `\t`、恰好 5 个空格分隔字段、仅允许字符 `0-9 * , / -`；非法则致命退出。
- **FR-007**: `SIGALRM` 必须只置 `ASSETS_PENDING` 标志；主守护循环检测到后调用更新流程；assets 未禁用时，编排器在子进程启动完成后必须立即向自身发送一次 `SIGALRM`。
- **FR-008**: 更新流程必须遍历 `assets.update` 的每个资产，调用 Rust `asset_update(file, sources, ASSETS_DIR)`；空列表记录 `Skip update assets` 并返回。
- **FR-009**: Rust 抓取器必须支持 `http://`/`https://` 远程与本地路径（相对路径相对于 `assets_dir`，绝对路径原样）；单个资产任意来源失败时返回失败且不修改目标文件，目标文件保持旧内容。
- **FR-010**: 远程请求必须使用 120 秒超时、瞬时错误最多重试 2 次（指数退避，底数 2，间隔下限 5 秒、上限 60 秒），并拒绝非 2xx 状态码。
- **FR-011**: 文本处理必须按行 trim、过滤空行、按首次出现顺序去重；成功时每行以 `\n` 结尾写出。
- **FR-012**: 写盘必须采用 `<target>.tmp` 写入后 `rename` 原子替换；失败记录警告。
- **FR-013**: 更新流程结束后必须重新写入自定义规则并追加当前 `/cleardns/assets/` 的三个资源文件到 `WORK_DIR`，然后执行 `pgrep overture | xargs -r kill` 触发 overture 重启（`-r` 保证没有匹配时不执行裸 `kill`）。
- **FR-014**: Rust 日志必须桥接到 C 日志输出到 stderr，前缀与时间格式保持一致，级别随 `--verbose`/`--debug` 变化（见 001 规格）。

### Key Entities

- **Asset**：目标文件名 + 来源列表（远程 URL / 本地路径，字符串或数组）。
- **内置资源包**：`/assets.tar.xz`，成员固定为 `gfwlist.txt`、`china-ip.txt`、`chinalist.txt`。
- **合并规则文件**：`/etc/cleardns/{gfwlist.txt,china-ip.txt,chinalist.txt}`，由自定义规则与 `/cleardns/assets/` 同名文件拼接而成。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 默认镜像首次启动后 `/etc/cleardns/` 三个规则文件均存在且非空，行数与 `/cleardns/assets/` 对应文件一致（无自定义规则时）。
- **SC-002**: 配置自定义规则后重启，合并文件首行恒为自定义规则，且行数 = 自定义条数 + 内置资源行数。
- **SC-003**: 将 `assets.cron` 设为下一分钟，等待触发后日志出现 `Start updating assets` 与 `Assets update complete`，overture 出现新 PID。
- **SC-004**: 让某个资产的一个来源返回 404，另一个返回有效内容：该资产文件内容与 mtime 保持不变，日志包含失败来源与资产更新失败警告。
- **SC-005**: 正常更新后 `/cleardns/assets/<file>` 不含重复行与空行，且文件末尾有换行；不存在残留的 `.tmp` 文件。
- **SC-006**: 非法 cron 表达式（如 4 字段、含分号或制表符、超长）启动时以退出码 1 失败，且不写出 crontab 文件。

## Assumptions

- 资源来源的可用性由用户配置的 URL 决定；默认指向 `raw.githubusercontent.com/xiaoran0503/ClearDNS/master/assets/`（生产可自行加 `ghfast.top` 前缀，属用户选择）。
- `/assets.tar.xz` 由镜像构建阶段从仓库内已跟踪的 `assets/*.txt.xz` 重新打包生成（见 008 规格），三成员必然存在。
- 当前更新流程没有「最低行数/内容形态」闸门，防止空资产依赖上游脚本与 CI validate；若未来要在运行期加闸门需另立规格。
- 超过三个已知文件之外的资产更新只写 `/cleardns/assets/`，不参与合并与加载，属预留扩展点。

## Source Anchors (as-built)

- `src/utils/assets.c` — `assets_load`、`assets_extract`、`extract`、`assets_update_run`、SIGALRM 标志
- `src/loader/loader.c` — `load_diverter` 中自定义规则写入与 `load_diverter_assets` 追加
- `src/applet/crontab.c` — `check_cron_expression`、root crontab 生成与权限、crond 进程
- `src/assets/src/fetch.rs` — `http_fetch`、`local_fetch`、`asset_tidy`、`remove_dup`、`asset_fetch`
- `src/assets/src/ffi.rs` — `asset_update`、`assets_log_init`、原子写盘与相对路径解析
- `src/cleardns.c` — 启动期 SIGALRM 触发
- `include/utils/assets.h`、`include/constant.h.in` — 资产结构、`ASSETS_PKG`、`UPDATE_CRON`