# Tasks: 分流资源加载、定时更新与合并（as-built 验收 backlog）

**Input**: `specs/007-asset-lifecycle-and-updates/`（plan.md、spec.md、research.md、data-model.md、contracts/asset-update-ffi.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `src/utils/assets.c`、`src/assets/src/ffi.rs` 的函数签名/返回语义与 `contracts/asset-update-ffi.md` 第 1–2 节一致
- [ ] T002 核对 `src/applet/crontab.c` 校验规则与 crontab 内容/权限格式与 `data-model.md` 一致

## Phase 2: Foundational

- [ ] T003 在 WSL 对 `src/utils/assets.c`、`src/applet/crontab.c`、`src/loader/loader.c` 执行 `gcc -std=gnu99 -Wall -Wextra -Werror -fsyntax-only`
- [ ] T004 [P] 在具备构建环境的机器上运行 `cd src/assets && cargo test`，记录网络依赖用例结果
- [ ] T005 把 `quickstart.md` 第 1–4 节整理成可重复脚本，输出每步断言

## Phase 3: User Story 1 - 启动解压与合并 (P1)

- [ ] T006 [US1] 按 `quickstart.md` 第 1 节空目录首启，核对 `/cleardns/assets/` 三文件解压成功且 `/etc/cleardns/` 行数相等（无自定义时）
- [ ] T007 [US1] 配置 `diverter.chinalist: ["custom.local"]` 重启，核对合并文件首行为自定义规则且行数 = 1 + 内置行数（FR-002、003）
- [ ] T008 [US1] 修改 `/cleardns/assets/gfwlist.txt`（追加标记行）后重启容器，核对启动解压不覆盖已有文件（FR-001 场景 2）
- [ ] T009 [US1] `assets.disable=true` 启动，核对不解压、不追加内置、规则文件仅含自定义（可为空）且无 crond 进程（FR-004）
- [ ] T010 [US1] 以缺失 `/assets.tar.xz` 的场景（entrypoint 覆盖/临时镜像不可行时用代码走查代替）确认解压失败只告警不阻断启动

## Phase 4: User Story 2 - 定时更新与热重载 (P1)

- [ ] T011 [US2] 按 `quickstart.md` 第 3 节把 `assets.cron` 改 `* * * * *` 并重启，核对整分钟触发 `Start updating assets` 与 `Assets update complete`
- [ ] T012 [US2] 核对触发后 overture PID 变化（kill 后由 001 在 ~1s 重启）且合并文件同步最新资源（FR-013）
- [ ] T013 [US2] 核对启动完成后立即出现一次启动期更新日志（`cleardns.c` 自触发 SIGALRM，FR-007）
- [ ] T014 [US2] `assets.update: {}` 或空列表启动，核对日志 `Skip update assets` 且不重启 overture（FR-008）
- [ ] T015 [US2] 检查 root crontab 内容 `<cron>\tkill -14 <pid>\n`、权限 0600 root:root、crond argv 含 `-f`（debug 时 `-l 0`）（FR-005）

## Phase 5: User Story 3 - 多来源抓取、校验与原子写盘 (P1)

- [ ] T016 [US3] 按 `quickstart.md` 第 2 节用本地来源验证清洗/去重/保序与末尾换行（FR-011）
- [ ] T017 [US3] 配置「有效本地源 + 不存在本地源」，核对 `asset_update` 失败、目标文件 mtime/内容不变、日志含失败来源与资产更新失败（FR-009、010）
- [ ] T018 [US3] 核对无残留 `.tmp` 文件，且在写入期间 kill 场景下旧文件仍完整（原子写验证）
- [ ] T019 [US3] 用带路径穿越或空字符串的 file/source 做边界测试，记录现有行为；若空来源写空文件的风险被确认，在 `HANDOVER.md` 标注或另立规格决定是否加防呆
- [ ] T020 [US3] 验证非法 cron 表达式 5 类非法输入（4 字段、含分号、含制表符、超 256 字符、空串）均 fatal 且不写 crontab（FR-006）
- [ ] T021 [US3] 验证远程来源 404（可用不可达/本地不可用模拟）不会把错误页写成分流表（FR-010）

## Phase 6: Polish & Cross-Cutting

- [ ] T022 [P] 核对 SC-001~SC-006 均有对应任务；更新 `specs/README.md` 验证索引指向 `quickstart.md`
- [ ] T023 [P] 在 `HANDOVER.md` 复核资源更新流程与已知坑（空来源、运行期无行数闸门）记录完整
- [ ] T024 [P] 评估是否需要在运行期加入「最小行数/格式闸门」，结论写回 `research.md`（不在本 backlog 直接改行为）

## Dependencies & Execution Order

- Setup（T001–T002 可并行）→ Foundational（T003/T004 可并行，T005 依赖二者）→ US1（T006）→ US2（T011–T015）与 US3（T016–T021）可并行 → Polish
- T006 为后续 US2/US3 提供容器环境

## Parallel Example: 本地更新成功与失败

```text
T016 [US3] 有效本地源合并去重
T017 [US3] 混合失败源保持旧文件
T020 [US3] 非法 cron 五例
```

## Implementation Strategy

- MVP = US1（资源可用）+ US2（能刷新规则）；
- US3 是数据正确性关键（原子写/失败保持/状态码）；
- 不改变现有触发方式（SIGALRM + cron）；若增加运行期闸门需新规格评审。