# Feature Specification: 编排器启动与进程监督

**Feature Branch**: `001-orchestrator-and-process-supervision`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐主程序 `cleardns`（PID 1 编排器）的启动、命令行、子进程拉起与守护行为规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 启动编排并拉起全部子服务 (Priority: P1)

运维以容器入口 `/usr/bin/cleardns` 启动进程。它读取配置、生成子组件配置、启动受管进程（Domestic、Foreign、Overture，以及可选 Crontab、AdGuardHome），然后进入守护循环。

**Why this priority**: 没有这一启动链路，DNS 服务完全不可用；所有其他规格都建立在此进程之上。

**Independent Test**: 在配置齐全的容器中启动 `cleardns`，检查启动日志、生成文件与子进程存活。

**Acceptance Scenarios**:

1. **Given** 首次启动且 `/cleardns/cleardns.yml` 不存在，**When** 运行 `cleardns`，**Then** 自动写入默认配置，依次创建目录、解析配置、生成 `domestic.json`/`foreign.json`/`overture.json`，并拉起对应子进程。
2. **Given** 配置未禁用 assets，**When** 启动完成，**Then** 进程表按顺序包含 Domestic、Foreign、Overture、Crontab、AdGuardHome（若启用），每个进程启动日志带名称与 PID。
3. **Given** `adguard.enable=false`，**When** 启动完成，**Then** AdGuardHome 不启动，Overture 监听端口等于主 `port`，Crontab 仍按 assets 开关决定是否启动。
4. **Given** `assets.disable=true`，**When** 启动完成，**Then** 不启动 Crontab，也不执行启动后的首次资源更新。

---

### User Story 2 - 子进程退出后自动重启 (Priority: P1)

任一受管子进程异常退出（崩溃、被杀）后，编排器应在一个守护周期内检测并重新拉起它，同时保持自身不退出。

**Why this priority**: 子组件（尤其 AdGuardHome 与 dnsproxy）异常时若无自愈，DNS 会永久中断。

**Independent Test**: 杀掉任一子进程 PID，观察日志与新的 PID 出现，且编排器 PID 不变。

**Acceptance Scenarios**:

1. **Given** Domestic 正在运行，**When** 向该进程发送 `SIGKILL`，**Then** 主循环记录退出原因（Exit code 或 Killed by signal）、重新拉起 Domestic、日志打印新 PID，且同批重启后等待 1 秒节流。
2. **Given** 两个子进程同时退出，**When** `SIGCHLD` 到达，**Then** 一次回收循环扫描全部进程并重启所有已退出者，节流 sleep 只执行一次。
3. **Given** 某受管进程的 `waitpid(pid, WNOHANG)` 返回 `-1/ECHILD`（槽位已被回收），**When** 主循环处理退出事件，**Then** 不触发整服务退出，而是记录警告并重新拉起该进程。
4. **Given** `waitpid` 返回非 `ECHILD` 的错误，**When** 主循环处理退出事件，**Then** 编排器以退出码 3 结束全部子进程并退出。

---

### User Story 3 - 优雅退出与退出码 (Priority: P2)

容器停止时发来 `SIGTERM`（或终端 `SIGINT`/`SIGQUIT`）。编排器先向所有子进程发送 `SIGTERM` 并等待它们退出，再以 0 退出；启动期致命错误使用非 0 退出码。

**Why this priority**: 容器编排依赖正确的信号处理与退出码判断生命周期；但正常运行时不会频繁触发。

**Independent Test**: 向编排器发送 `SIGTERM`，检查子进程全部结束、日志含退出记录、进程退出码为 0。

**Acceptance Scenarios**:

1. **Given** 编排器与子进程在运行，**When** 收到 `SIGINT`/`SIGQUIT`/`SIGTERM`，**Then** 日志记录信号编号，向全部已登记子进程发送 `SIGTERM`，逐个阻塞 `waitpid`，最后输出 `ClearDNS exit` 并以 0 退出。
2. **Given** 退出流程已开始，**When** 又收到退出信号，**Then** 不会重复执行退出流程或重复杀进程。
3. **Given** 子进程 `fork` 失败，**When** 启动阶段检测到，**Then** 以退出码 1 结束；`execvpe` 失败时子进程以退出码 2 退出并由守护循环重启。

---

### User Story 4 - 命令行参数与环境变量 (Priority: P2)

用户通过参数或环境变量指定配置文件、开启调试/详细日志、查看版本与帮助。

**Why this priority**: 运维与排障必需，但不影响默认路径主链路。

**Independent Test**: 分别执行 `cleardns --version`、`--help`、`--config missing` 与设置 `CONFIG`/`DEBUG`/`VERBOSE`。

**Acceptance Scenarios**:

1. **Given** 执行 `cleardns --version`，**Then** 输出 `ClearDNS version <VERSION>` 并以 0 退出；执行 `--help` 输出用法说明并以 0 退出。
2. **Given** 参数 `--config a.yml` 且环境变量 `CONFIG=b.yml`，**Then** 命令行优先，使用 `a.yml`；仅设 `CONFIG=b.yml` 时使用 `b.yml`；都未设时使用 `cleardns.yml`。
3. **Given** `--config` 是最后一个参数（缺值），**Then** 记录 `Option \`--config\` missing value` 并以退出码 1 退出。
4. **Given** 设置 `DEBUG=TRUE` 或 `--debug`，**Then** 调试模式开启：子组件（Overture/dnsproxy/Crontab/AdGuardHome）带 verbose/debug 参数，Rust 日志级别为 trace；仅 `--verbose`/`VERBOSE=TRUE` 时日志升为 debug 且 Rust 为 debug，但不向子组件传 verbose。

### Edge Cases

- 编排器启动后先 `chdir(EXPOSE_DIR=/cleardns/)`，因此相对路径的 `--config`/`CONFIG` 都相对于 `/cleardns/` 解析；切换目录失败视为致命错误。
- 未知命令行参数被忽略，不影响启动。
- 子进程只继承 `PATH`、`HOME`、`TZ`、`LANG` 四个环境变量，其余父进程环境不透传；子进程工作目录固定为 `WORK_DIR=/etc/cleardns/`。
- 子进程启动后立即 `setsid()` 脱离终端并设置 `PR_SET_PDEATHSIG=SIGKILL`；若 `setsid` 失败只记录警告，继续执行。
- 每个子进程启动后 `usleep(8000)`（8ms）降低日志交错，属现有串行行为。
- 编排器在 `EXITED` 标志置位前忽略子进程退出处理；退出阶段之后到达的 `SIGCHLD` 不再重启进程。
- 主循环使用 `sigsuspend` 原子解除信号阻塞等待事件；`SIGCHLD`/`SIGALRM` 标志均为 `volatile sig_atomic_t`。
- 端口、配置等致命错误在启动阶段由 `log_fatal` 直接 `exit(1)`，不会进入守护循环。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `cleardns` 必须支持命令行 `--config <file>`、`--debug`、`--verbose`、`--version`、`--help`；环境变量 `CONFIG`、`DEBUG=TRUE`、`VERBOSE=TRUE` 作为默认值，命令行参数优先级更高。
- **FR-002**: 默认配置文件为 `cleardns.yml`；`--version` 必须输出 `ClearDNS version <VERSION>` 并立即成功退出；`--help` 输出帮助并成功退出；`--config` 缺值必须以退出码 1 失败。
- **FR-003**: 启动时必须初始化 Rust assets 日志桥接（默认 info；verbose/debug 为 debug；debug 为 trace）、创建 `EXPOSE_DIR` 与 `WORK_DIR`、切换到 `EXPOSE_DIR`、加载并解析配置。
- **FR-004**: 启动时必须在日志中打印 `ClearDNS server start (<VERSION>)`，并按固定顺序生成与登记受管进程：Domestic、Foreign、Overture，随后在未禁用时登记 Crontab 与 AdGuardHome。
- **FR-005**: 若存在 `custom` 脚本列表，必须在全部子进程启动之前按配置顺序逐个通过 shell 执行；脚本失败只记录警告，不阻止后续启动。
- **FR-006**: 所有受管子进程必须由统一进程表登记，表项包含名称、PID、命令参数、最小环境变量与工作目录；启动时对每个进程 `fork` 后 `setsid`、设置父死亡信号并 `execvpe`。
- **FR-007**: 子进程环境变量只允许透传 `PATH`、`HOME`、`TZ`、`LANG`；子进程工作目录固定为 `WORK_DIR`。
- **FR-008**: `SIGCHLD` 处理器只允许设置 `CHILD_EXIT` 标志；`SIGALRM` 处理器只允许设置 `ASSETS_PENDING` 标志；实际处理必须在主循环且解除 `SIGCHLD` 阻塞后进行。
- **FR-009**: 主循环检测到子进程退出后必须遍历进程表，用 `waitpid(pid, WNOHANG)` 回收；正常退出/信号杀死时记录原因并重启；`ECHILD` 时记录警告并重启；其他 `waitpid` 错误必须以退出码 3 结束。
- **FR-010**: 一轮回收中只要重启了任意进程，必须整批执行一次 `RESTART_DELAY=1s` 的休眠节流；之后必须额外执行一次 `waitpid(-1, WNOHANG)` 清理非受管子进程，错误时以 3 退出。
- **FR-011**: `SIGINT`、`SIGQUIT`、`SIGTERM` 必须触发优雅退出：向每个已登记子进程发送 `SIGTERM`，逐个阻塞 `waitpid`，置 `EXITED`，打印 `ClearDNS exit` 并以退出码 0 退出。
- **FR-012**: 退出流程必须用 `EXITING` 标志保证只执行一次。
- **FR-013**: 未禁用 assets 时，启动完成后必须向自身发送 `SIGALRM` 触发一次资源更新（详见 007 规格）。
- **FR-014**: 启动期 `fork` 失败使用退出码 1，子进程 `execvpe` 失败使用退出码 2，`waitpid` 异常使用退出码 3，正常退出使用 0。

### Key Entities

- **Process**：受管子进程，字段为名称（Domestic/Foreign/Overture/Crontab/AdGuardHome）、PID、argv 列表、最小环境变量列表、工作目录。
- **Settings**：启动设置，包含配置文件名、debug、verbose 三个字段。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 正常配置启动后 5 个受管进程（未禁用时）全部存活，日志中可逐项检索到启动成功与 PID。
- **SC-002**: 杀掉任一子进程后 1–2 秒内出现同名新 PID，编排器 PID 全程不变，日志包含退出原因与 `restart complete`。
- **SC-003**: 两个子进程同时被杀时，两者都在同一轮被重启，且该轮只出现一次 1 秒节流延迟。
- **SC-004**: 向编排器发送 `SIGTERM` 后，全部子进程在有限时间内退出，编排器退出码为 0。
- **SC-005**: `--version`、`--help` 退出码为 0；`--config` 缺值退出码为 1；`DEBUG=TRUE` 时生成的子进程命令行包含调试参数。

## Assumptions

- 本规格描述容器内 PID 1 的默认行为；进程以 root 运行，具备 `setsid`、`prctl`、`waitpid` 权限。
- `VERSION` 由构建期 CMake 注入（见 008 规格），本地未编译时以镜像内 `cleardns --version` 输出为准。
- 已知审查搁置项（如启动 `usleep(8000)` 串行、root 运行）维持现状，不在本规格要求修复。
- `SIGINT`/`SIGQUIT`/`SIGTERM` 处理器当前直接调用退出流程；本规格只约束可观察行为，不强制重构为标志位。

## Source Anchors (as-built)

- `src/cleardns.c` — 入口、参数/环境变量解析、启动顺序、初始 SIGALRM
- `src/utils/process.c` — 进程表、fork/exec、信号标志、SIGCHLD 回收与重启、优雅退出
- `include/utils/process.h`、`include/common/structure.h` — 进程与列表结构
- `include/constant.h.in` — 目录、端口、重启延迟、退出码、帮助文本
- `src/utils/logger.c` — 日志级别与 fatal 退出
- `HANDOVER.md` — §四、§九 行为与流程说明