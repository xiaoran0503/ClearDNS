# Tasks: 国内外上游 DNS 组（as-built 验收 backlog）

**Input**: `specs/004-upstream-dns-groups/`（plan.md、spec.md、research.md、data-model.md、contracts/dnsproxy-json.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `src/applet/dnsproxy.c` 与 `contracts/dnsproxy-json.md` 的键出现规则完全一致，记录偏差
- [ ] T002 核对 `src/loader/loader.c` `load_domestic`/`load_foreign` 的字段复制与 `data-model.md` 一致

## Phase 2: Foundational

- [ ] T003 在 WSL 对 `src/applet/dnsproxy.c`、`src/loader/loader.c`、`src/loader/parser.c` 执行 `gcc -std=gnu99 -Wall -Wextra -Werror -fsyntax-only`
- [ ] T004 为 `domestic.json`/`foreign.json` 写一个 JSON 断言脚本（至少检查 listen-ports、无/有可选键）

## Phase 3: User Story 1 - 生成两组独立 dnsproxy 配置 (P1)

- [ ] T005 [US1] 按 `quickstart.md` 第 1 节默认启动，核对两份 JSON 存在、`listen-ports` 分别为 `[4053]`/`[6053]`
- [ ] T006 [US1] 核对 `ps` 中两个 dnsproxy 进程命令行分别含 `--config-path=domestic.json` 与 `foreign.json`
- [ ] T007 [US1] 改 `foreign.port: 6054` 启动，核对 `foreign.json` 与 `overture.json` 的 Foreign 地址同步为 6054
- [ ] T008 [US1] 以空 `domestic.primary: []` 启动，核对致命退出且日志含 `Domestic without primary dns server`

## Phase 4: User Story 2 - 并发、超时与协议开关 (P1)

- [ ] T009 [US2] 运行 `quickstart.md` 第 2 节开关矩阵，逐项核对 all-servers/insecure/ipv6-disabled/timeout 的出现与省略
- [ ] T010 [US2] 补充 `timeout: 60`、`timeout: 10.5`、`timeout: 61` 三个用例，核对合法写出/越界致命
- [ ] T011 [US2] 用 `--debug` 启动核对 dnsproxy argv 含 `--verbose`，默认启动不含（FR-009）

## Phase 5: User Story 3 - 可选缓存配置 (P2)

- [ ] T012 [US3] 用 `cache.enable=true,size=4194304,optimistic=true` 核对两组均出现 `cache`/`cache-size`/`cache-optimistic`
- [ ] T013 [US3] 用 `cache.enable=false` 核对两份均无任何缓存键（FR-007）
- [ ] T014 [US3] 用 `cache: {enable: true}`（不写 size）验证现有行为「不输出缓存键」，并评估是否需要在 parser 增加告警（结论记入 `spec.md` 或提出新规格）

## Phase 6: Polish & Cross-Cutting

- [ ] T015 按 `quickstart.md` 第 3 节从 `:4053`/`:6053` 直接 UDP 测试，记录结果与上游可达性前提
- [ ] T016 [P] 复核 004 与 003 的端口耦合说明一致；在 `HANDOVER.md` 的 dnsproxy 行为小节确认无过期描述
- [ ] T017 [P] 核对 SC-001~SC-004 均有验证任务覆盖

## Dependencies & Execution Order

- Setup → Foundational → US1 → US2 与 US3 可并行 → Polish（T015 依赖 T005 容器）

## Parallel Example: 开关矩阵与缓存

```text
T009 [US2] 开关键出现/省略
T012 [US3] 缓存开启三键
T013 [US3] 缓存关闭无键
```

## Implementation Strategy

- MVP = US1（两组能生成并启动）；
- US2 是用户最常调的策略开关，US3 默认关闭、属可选能力；
- 不修改 dnsproxy 二进制或上游协议处理。