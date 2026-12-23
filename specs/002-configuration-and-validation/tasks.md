# Tasks: 配置加载、默认值与校验（as-built 验收 backlog）

**Input**: `specs/002-configuration-and-validation/`（plan.md、spec.md、research.md、data-model.md、contracts/config-schema.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `src/loader/default.c` 默认 YAML 与 `data-model.md` 各字段默认值/范围一致
- [ ] T002 核对 `src/loader/config.c`、`parser.c` 的校验范围与 `contracts/config-schema.md` 一致并记录任何漂移

## Phase 2: Foundational

- [ ] T003 在 WSL 对 `src/loader/*.c` 与 `src/common/json.c` 执行 `gcc -std=gnu99 -Wall -Wextra -Werror -fsyntax-only` 并留存输出
- [ ] T004 [P] 在具备构建环境的机器上执行 `cd src/to-json && cargo test`，记录结果
- [ ] T005 将 `quickstart.md` 第 3 节边界用例固化为一个参数化脚本（仓库外运维目录或 `specs/002-*/scripts/`），输出每例退出码与关键日志行

## Phase 3: User Story 1 - 首次生成默认配置 (P1)

- [ ] T006 [US1] 按 `quickstart.md` 第 1 节在空目录启动，核对 `cleardns.yml` 生成内容与 FR-007 完全一致
- [ ] T007 [US1] 修改已生成配置的 `port` 后重启，核对文件未被覆盖且服务按修改后的端口监听（FR-002 场景 2）
- [ ] T008 [US1] 以 `--config foo.json` 在空目录启动，核对生成的是合法 JSON 且可被 `cJSON`/`python -m json.tool` 解析

## Phase 4: User Story 2 - 三种配置格式统一解析 (P1)

- [ ] T009 [US2] 按 `quickstart.md` 第 2 节用等价 YAML/TOML/JSON 启动，核对三份 `domestic.json` 字段一致
- [ ] T010 [US2] 挂载 JSON 语法错误文件与未知后缀 YAML 语法错误文件，核对均 `exit 1` 且日志含解析失败原因
- [ ] T011 [US2] 用 `[1,2]` 数组根节点与纯标量根节点启动，核对不崩溃并 `exit 1`
- [ ] T012 [US2] 增加一个含未知字段的配置启动，核对忽略未知字段且正常拉起服务

## Phase 5: User Story 3 - 字段语义与严格校验 (P1)

- [ ] T013 [US3] 运行 `quickstart.md` 第 3 节全部 6 个边界/错型用例，逐项核对 FR-004、FR-005、FR-008、FR-009 的拒绝行为
- [ ] T014 [US3] 补充 `timeout: 0`、`route_cache.size: 0`、`route_cache.ttl: 86400`、`cache.size: 1073741824` 等合法边界，核对启动成功
- [ ] T015 [US3] 核对 `reject` 单数字形式（`reject: 255`）、`hosts`/`ttl`/`custom` 为 `null`、字符串、数组三种形式均按 FR-010 解析
- [ ] T016 [US3] 按 `quickstart.md` 第 4 节验证 `adguard.enable: false` 时 `diverter.port` 改写与警告（FR-011）
- [ ] T017 [US3] 核对 `assets.update` 单字符串/数组/null 三种值形态与顺序保持（FR-012）

## Phase 6: User Story 4 - 配置调试输出脱敏 (P2)

- [ ] T018 [US4] 按 `quickstart.md` 第 5 节核对 `S3cret-XYZ` 在 `--debug` 日志中出现次数为 0 且存在 `*** (len=10)`
- [ ] T019 [US4] 核对 debug dump 覆盖 `data-model.md` 列出的各段（port/cache/domestic/foreign/diverter/adguard/assets/reject/hosts/ttl/custom）

## Phase 7: Polish & Cross-Cutting

- [ ] T020 [P] 修正 `README.md` 中 `assets.cron` 旧样例（0 4）与 `hosts` 旧写法，或在样例旁标注「以代码默认 0 5 为准」
- [ ] T021 [P] 在 `HANDOVER.md` 记录「内存 cache.size=0 vs 默认文件 4194304」差异（若尚未记录）
- [ ] T022 [P] 将 `quickstart.md` 的边界脚本接入发版前检查清单，核对 SC-001~SC-005 全覆盖

## Dependencies & Execution Order

- Setup → Foundational（T003 与 T004 可并行）→ US1/US2/US3/US4 可基本并行 → Polish
- T005 依赖 T003/T004 的环境结论；T013 依赖 T005

## Parallel Example: 边界与格式

```text
T009 [US2] YAML/TOML/JSON 等价
T015 [US3] 列表字段三形态
T018 [US4] 密码脱敏
```

## Implementation Strategy

- MVP = US1 + US3（能首次启动且非法配置被挡住）；
- US2 保证格式兼容，US4 保证排障安全；
- 本 backlog 不改变现有解析行为，仅补验证与文档漂移。