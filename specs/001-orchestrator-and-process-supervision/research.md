# Research: 编排器启动与进程监督（as-built）

## Decision 1: 统一静态进程表 + 按名登记

- **Decision**: 定义 `Process` 数组（`process_init` 按固定名称/二进制/工作目录追加表项），各 `*_load` 只填充 argv 与环境而不直接 `fork`；`process_list_run` 统一启动。
- **Rationale**: 启动顺序与重启逻辑集中在一处；新增组件只需加一个 `*_load`。
- **Alternatives considered**: 每组件各自 fork 并自行守护（重复代码、全局信号难以归口）；systemd/s6 管理（容器只带一个入口，引入额外运行时）。

## Decision 2: `sigsuspend` + 标志位主循环

- **Decision**: `SIGCHLD`/`SIGALRM` 处理器只写 `volatile sig_atomic_t`；主循环先阻塞 `SIGCHLD`，处理已置位事件后再 `sigsuspend` 原子解阻等待。
- **Rationale**: 彻底避免「检查标志后、休眠前」丢信号，也避免在信号处理器里做 `waitpid`/`malloc`。
- **Alternatives considered**: `signalfd`/`epoll`（更现代但引入 Linux 专有 API 且改动面大）；信号处理器直接回收（历史方案，曾出现饿死与重入问题）。

## Decision 3: 退出事件逐槽 `waitpid(pid, WNOHANG)`，`ECHILD` 视为可重启

- **Decision**: 对每个槽位 `waitpid`；返回该 pid 时记录退出原因并重启；返回 `-1/ECHILD` 时记录 `ghost element` 警告并同样重启；其他错误以退出码 3 终止。
- **Rationale**: 历史上出现「槽位已被其他路径回收 → ECHILD → 整服务退出」，重启语义让守护更健壮。
- **Alternatives considered**: `ECHILD` 时仅清零 PID 不重启（服务会缺组件）；直接退出容器（不可接受）。

## Decision 4: 同批重启 1 秒节流

- **Decision**: 一轮扫描中只要触发过重启，整轮结束后 `sleep(RESTART_DELAY=1)` 一次；之后额外 `waitpid(-1, WNOHANG)` 清理非受管子进程（失败退出码 3）。
- **Rationale**: 防止崩溃循环刷屏与 CPU 打满；同时覆盖 `custom` 脚本留下的僵尸进程。
- **Alternatives considered**: 每个进程独立退避计时器（复杂度高，对本规模过度设计）。

## Decision 5: 子进程隔离：`setsid` + `PR_SET_PDEATHSIG=SIGKILL` + 最小环境

- **Decision**: `fork` 后子进程 `setsid()`（失败仅警告）、`prctl(PR_SET_PDEATHSIG, SIGKILL)`、`chdir(WORK_DIR)`、`execvpe` 且环境只含 `PATH/HOME/TZ/LANG`。
- **Rationale**: 容器内编排器被杀时孤儿进程立即被内核清理；避免宿主机/容器环境变量意外注入子组件。
- **Alternatives considered**: 透传全部环境（简单但不可控）；不设 PDEATHSIG（孤儿 dnsproxy 占用端口导致重启失败）。

## Decision 6: 优雅退出直接向子进程发 `SIGTERM`

- **Decision**: `SIGINT/SIGQUIT/SIGTERM` 处理器调用 `server_exit()`：若 `EXITING` 则返回；否则置位、逐个 `kill(SIGTERM)` + 阻塞 `waitpid`、置 `EXITED`、打印 `ClearDNS exit`、`exit(0)`。
- **Rationale**: 退出路径极短（系统调用为主），容器停止在秒级完成；历史实机验证稳定。
- **Alternatives considered**: 处理器只置 `EXIT_PENDING` 由主循环收尾（理论上更安全，但 `sigsuspend` 之外还有其他阻塞点，改动需完整重测，暂不纳入基线）。

## Decision 7: 退出信号与日志级别

- **Decision**: 默认 `LOG_INFO`；`--verbose`/`VERBOSE=TRUE` 升 `LOG_DEBUG` 并给部分组件加 verbose；`--debug`/`DEBUG=TRUE` 再加子组件调试参数并让 Rust 日志为 trace。命令行优先于环境变量。
- **Rationale**: 生产默认安静、排障可分级放大；与 `HANDOVER.md` 运维说明一致。
- **Alternatives considered**: 仅环境变量（命令行体验差）；统一一个 verbose 级别（无法区分 C 与 Rust/Go 细节）。

## 未决/已知技术债（不阻塞基线）

- 退出信号处理器内直接做多步操作，非严格 async-signal-safe。
- 每次启动子进程 `usleep(8000)` 串行延迟，总计约 40ms。
- 无 C 侧单元测试，信号/回收逻辑仅靠容器冒烟覆盖。