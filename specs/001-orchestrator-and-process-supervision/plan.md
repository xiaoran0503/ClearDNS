# Implementation Plan: 编排器启动与进程监督

**Branch**: `001-orchestrator-and-process-supervision` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: 本计划为 **as-built 回填**：描述现有 `src/cleardns.c` 与 `src/utils/process.c` 的设计与验收方式，不是从零实现方案。`tasks.md` 因此是「核对 + 补自动化验证 + 收敛文档」的验收 backlog。

## Summary

`cleardns` 以单进程 PID 1 形态运行：解析 CLI/环境变量 → 建目录并 `chdir(/cleardns)` → 加载配置 → 生成各组件配置 → 把 Domestic/Foreign/Overture/Crontab/AdGuardHome 登记到统一进程表并 `fork/exec` → 进入 `sigsuspend` 主循环；`SIGCHLD` 回收并按批重启，`SIGALRM` 触发资源更新，`SIGINT/SIGQUIT/SIGTERM` 向全部子进程发送 `SIGTERM` 后退出 0。

## Technical Context

**Language/Version**: C（`gnu99`，`-Wall -Wextra -Werror`）；链接 Rust 2021 静态库 `libassets.a`、`libto_json.a`

**Primary Dependencies**: glibc、POSIX（`fork/execvpe/setsid/prctl/waitpid/sigsuspend`）、`pthread dl m`

**Storage**: 配置文件 `/cleardns/cleardns.yml`；运行时生成 `/etc/cleardns/*`；无数据库

**Testing**: 无 C 单测；WSL `gcc -fsyntax-only` 语法检查 + 容器冒烟（进程数、杀子进程重启、`SIGTERM` 退出码）

**Target Platform**: Linux x86_64，Debian 13（trixie）容器，root，PID 1

**Project Type**: CLI 守护进程 / 容器入口

**Performance Goals**: 子进程退出后 1–2 秒内完成重启；主循环无忙等、无丢信号

**Constraints**: 不引入新依赖；信号处理器不做非异步安全操作（退出信号除外，沿用现状）；子进程只继承四个环境变量

**Scale/Scope**: 最多 5 个受管进程；单容器实例；代码约 200 行主程序 + 300 行进程工具

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | PASS | 启动只读配置、写生成物，不反向修改用户配置 |
| II 固定请求链路 | PASS | 进程顺序 Domestic→Foreign→Overture→Crontab→AGH，端口由 002/003/005 决定 |
| III 进程监督自愈 | PASS | 标志位 + 主循环回收 + ECHILD 重启 + 1s 节流；退出信号直接收尾是已接受实现 |
| IV 全部 Actions 编译 / Debian | PASS | 本特性不改构建链 |
| V 可追溯 | PASS | 版本号来自 CMake 注入并打印在 `server start` 与 `--version` |
| VI 资源完整性 | N/A | 资源更新流程见 007；本特性只负责 `SIGALRM` 触发与直接自触发 |
| VII 上游最小化/安全边界 | PASS | 不改上游；日志脱敏由 002 负责 |

**Post-Design Re-check**: 无新增违反项。已知遗留（`SIGINT` 处理器内直接调用退出流程、启动 `usleep(8000)` 串行）作为 Assumptions 保留，不在本基线修改。

## Project Structure

### Documentation (this feature)

```text
specs/001-orchestrator-and-process-supervision/
├── plan.md
├── research.md
├── data-model.md
├── contracts/cli.md
├── quickstart.md
├── tasks.md
└── spec.md
```

### Source Code (repository root)

```text
src/
├── cleardns.c            # 入口、参数/环境变量、启动顺序、初始 SIGALRM
├── utils/
│   ├── process.c         # 进程表、信号、回收与重启、优雅退出
│   ├── logger.c          # log_info/warn/error/fatal/debug/silly
│   └── assets.c          # 资源更新（被主循环 SIGALRM 调用）
├── applet/
│   ├── dnsproxy.c        # Domestic / Foreign 进程
│   ├── overture.c        # Overture 进程
│   ├── crontab.c         # Crontab 进程
│   └── adguard.c         # AdGuardHome 进程
└── loader/
    └── loader.c          # 配置 → 各组件结构
include/
├── constant.h.in         # EXPOSE_DIR/WORK_DIR/RESTART_DELAY/EXIT_* 等
├── utils/process.h
└── common/structure.h
```

**Structure Decision**: 单仓库单 C 工程（`src/CMakeLists.txt`），守护逻辑集中在 `src/cleardns.c` 与 `src/utils/process.c`，子进程启动细节由各 `applet/*.c` 的 `*_load` 注入进程表。

## Complexity Tracking

无宪法违反项，无需豁免。已知技术债记录于 `research.md` 与 `tasks.md` 末尾（非阻塞）。