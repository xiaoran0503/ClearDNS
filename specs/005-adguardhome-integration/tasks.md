# Tasks: AdGuardHome 集成与配置托管（as-built 验收 backlog）

**Input**: `specs/005-adguardhome-integration/`（plan.md、spec.md、research.md、data-model.md、contracts/adguardhome-yaml.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `src/applet/adguard.c` 的 `adguard_config` 字段与 `contracts/adguardhome-yaml.md` 一致，记录偏差
- [ ] T002 核对 `src/loader/loader.c` `load_filter` 对 username/password/upstream/端口的赋值与 `data-model.md` 一致

## Phase 2: Foundational

- [ ] T003 在 WSL 对 `src/applet/adguard.c`、`src/loader/loader.c`、`src/loader/parser.c` 执行 `gcc -std=gnu99 -Wall -Wextra -Werror -fsyntax-only`
- [ ] T004 把 `quickstart.md` 第 1–3 节做成可重复脚本（含 `curl` 登录断言与 YAML `grep` 断言）

## Phase 3: User Story 1 - 首次生成可用的 AdGuardHome 配置 (P1)

- [ ] T005 [US1] 按 `quickstart.md` 第 1 节空目录启动，核对 schema_version=27、users 为单个 bcrypt 管理员、dns 字段与 FR-003 完全一致
- [ ] T006 [US1] 核对 `upstream_dns` 为 `127.0.0.1:5353`，且开启 debug 时 AGH argv 含 `--no-check-update --work-dir /cleardns/adguard/ --port 80`（加 `--verbose`）
- [ ] T007 [US1] 验证默认 `admin/cleardns` 可登录 `:80` 管理页（网页或 curl），DNS 查询经 `:53` 到达 AGH
- [ ] T008 [US1] 以自定义 `adguard.username/password/port` 首启，核对 YAML 中 name/哈希/网页端口对应变化

## Phase 4: User Story 2 - 已有网页端配置优先，仅强制上游 (P1)

- [ ] T009 [US2] 按 `quickstart.md` 第 2 节模拟网页端修改 `cache_ttl_max` 与 `upstream_dns` 后重启，核对 TTL 保留、上游被拉回
- [ ] T010 [US2] 按 `quickstart.md` 第 3 节改用户名重重启，核对两条凭据类告警（name 不一致、password 不匹配）都不覆盖原值
- [ ] T011 [US2] 用语法损坏的 `AdGuardHome.yaml` 启动，核对日志致命错误且不破坏/不覆盖原文件
- [ ] T012 [US2] 删除 YAML 重启（保留配置），核对可重新按 `cleardns.yml` 凭据生成（恢复路径）

## Phase 5: User Story 3 - 关闭 AdGuardHome 直通与校验 (P2)

- [ ] T013 [US3] 按 `quickstart.md` 第 4 节 `adguard.enable:false` 启动，核对无 AGH 进程、overture 绑定主端口、`:80` 未监听
- [ ] T014 [US3] 验证 `username:""`、`password:""`、`port:0`、`port:70000` 均致命退出（FR-006）
- [ ] T015 [US3] 验证默认密码场景日志含弱口令告警且 debug dump 不含明文密码（FR-009）

## Phase 6: Polish & Cross-Cutting

- [ ] T016 [P] 在 `HANDOVER.md` 确认记录「AGH 已有 YAML 后 cleardns.yml 凭据/端口不生效」及重置方式
- [ ] T017 [P] 核对 SC-001~SC-005 均有对应验证任务
- [ ] T018 [P] 与 006 规格交叉检查 AGH 版本/登录字段（name）说明一致

## Dependencies & Execution Order

- Setup → Foundational → US1（首启）→ US2（重启/已有配置）→ US3（关闭模式可并行于 US2 后半）

## Parallel Example: 首启契约与关闭模式

```text
T005 [US1] 首启 YAML 字段断言
T014 [US3] 非法凭据/端口
```

## Implementation Strategy

- MVP = US1 + US2（首启可用 + 重启不丢网页配置且主链路不被绕过）；
- US3 面向低资源/纯分流部署；
- 本特性不触碰上游 AGH 源码（补丁在 006）。