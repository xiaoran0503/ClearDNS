# Tasks: 编排器启动与进程监督（as-built 验收 backlog）

**Input**: `specs/001-orchestrator-and-process-supervision/`（plan.md、spec.md、research.md、data-model.md、contracts/cli.md、quickstart.md）

**说明**: 功能已实现；以下任务按「核对现有行为 → 补可重复验证 → 收敛已知文档/技术债」安排，默认不改变现有可观察行为。

## Phase 1: Setup

- [ ] T001 核对 `src/cleardns.c` 启动顺序与 `plan.md`、`spec.md` FR-001~FR-004 一致，记录偏差（如有）到 `specs/001-orchestrator-and-process-supervision/plan.md`
- [ ] T002 核对 `include/constant.h.in` 的 `EXPOSE_DIR`/`WORK_DIR`/`RESTART_DELAY`/退出码与 `specs/001-orchestrator-and-process-supervision/data-model.md` 一致

## Phase 2: Foundational

- [ ] T003 在 WSL 对 `src/cleardns.c` 与 `src/utils/process.c` 执行 `gcc -std=gnu99 -Wall -Wextra -Werror -fsyntax-only` 并留存输出
- [ ] T004 编写可重复的冒烟脚本（建议放在仓库外运维脚本或 `specs/001-*/quickstart.md` 的脚本化版本）覆盖 `quickstart.md` 第 1–4 节断言

## Phase 3: User Story 1 - 启动编排并拉起全部子服务 (P1)

- [ ] T005 [US1] 按 `quickstart.md` 第 2 节启动镜像，核对 `ClearDNS server start (<VERSION>)` 与 5 个受管进程存活
- [ ] T006 [US1] 以 `adguard.enable: false` 挂载配置重启，核对无 AdGuardHome 进程且 overture 绑定主端口（对应 FR-004、005）
- [ ] T007 [US1] 以 `assets.disable: true` 挂载配置重启，核对无 crond 且日志不出现启动期资源更新（对应 FR-004、013）
- [ ] T008 [US1] 在配置 `custom` 中放一条创建 `/tmp/custom-ran` 的脚本，启动后核对在子进程拉起前已执行，且脚本失败只告警不阻断启动

## Phase 4: User Story 2 - 子进程退出后自动重启 (P1)

- [ ] T009 [US2] 按 `quickstart.md` 第 3 节 `kill -9` overture，核对 2 秒内出现新 PID、日志含退出原因与 `restart complete`
- [ ] T010 [US2] 同时 `kill -9` domestic 与 foreign 两个 dnsproxy，核对同一轮重启且该轮节流约 1 秒（对应 FR-009、010）
- [ ] T011 [US2] 在测试分支审查 `src/utils/process.c` 的 `ECHILD` 分支，为「幽灵槽位重启而非整服务退出」补一条可注入的单元/集成验证（对应 FR-009）

## Phase 5: User Story 3 - 优雅退出与退出码 (P2)

- [ ] T012 [US3] 按 `quickstart.md` 第 4 节 `docker stop`，核对退出码 0 且日志含 `Catch signal` 与 `ClearDNS exit`
- [ ] T013 [US3] 在容器内向编排器连续发送两次 `SIGTERM`，核对 `EXITING` 幂等、无重复收尾日志（对应 FR-012）

## Phase 6: User Story 4 - 命令行参数与环境变量 (P2)

- [ ] T014 [US4] 按 `quickstart.md` 第 1 节验证 `--version`、`--help`、`--config` 缺值三个退出码（对应 FR-002）
- [ ] T015 [US4] 分别用 `CONFIG` + `--config`、`DEBUG=TRUE`、`VERBOSE=TRUE` 启动，核对优先级与子组件命令行参数（对应 FR-001）
- [ ] T016 [US4] 审查 `src/cleardns.c` 中 `argv` 循环对未知参数与 `argv[0]` 的处理，补充说明到 `contracts/cli.md`（如需要）

## Phase 7: Polish & Cross-Cutting

- [ ] T017 [P] 记录已知技术债（退出信号处理器直接收尾、`usleep(8000)`）到 `HANDOVER.md` 或保持现状说明，不改变行为
- [ ] T018 [P] 将 `quickstart.md` 的冒烟步骤合并进 `specs/README.md` 的验证索引并核对 SC-001~SC-005 全部有对应断言

## Dependencies & Execution Order

- Setup（T001–T002）无依赖，可并行
- Foundational（T003–T004）依赖 Setup；T004 依赖 T003
- US1（T005–T008）依赖 T004；US2（T009–T011）、US3（T012–T013）、US4（T014–T016）可并行
- Polish（T017–T018）依赖所有故事完成

## Parallel Example: US1 与 US4

```text
T005 [US1] 正常启动五进程冒烟
T014 [US4] --version/--help/--config 缺值退出码
T015 [US4] 环境变量优先级
```

## Implementation Strategy

- MVP = US1 + US2（能拉起、能自愈），US3/US4 紧随；
- 全部任务完成后应能把 `quickstart.md` 一键化为回归脚本；当前基线不阻塞功能交付，`tasks.md` 作为后续加固清单保留未勾选状态。