# Tasks: AdGuardHome 定制补丁与归属地（as-built 验收 backlog）

**Input**: `specs/006-adguardhome-customization/`（plan.md、spec.md、research.md、data-model.md、contracts/querylog-geo-api.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `Dockerfile` `adguard-src` 阶段 overlay 拷贝目标与 `git apply` 命令顺序与 `contracts/querylog-geo-api.md` 第 3 节一致
- [ ] T002 核对 `patches/adguardhome/overlay/internal/ipgeo/` 文件清单与 `plan.md` 结构树一致（含 `xdb/LICENSE.md`）

## Phase 2: Foundational

- [ ] T003 按 `quickstart.md` 第 1 节在 WSL 对 v1.0.0-b.2 执行 `git apply --check`，确认三份补丁可干净应用
- [ ] T004 在具备 Go 环境的机器上对 `overlay/internal/ipgeo` 跑 `go test ./internal/ipgeo/...`（接入 AGH 源码树后），核对 `format_test.go` 通过

## Phase 3: User Story 1 - 构建期无侵入应用上游补丁 (P1)

- [ ] T005 [US1] 触发一次 Docker Build，核对 `adguard-src`/`adguard-web`/`adguard` 阶段成功且日志无 patch 冲突
- [ ] T006 [US1] 人工在临时分支制造冲突补丁验证「apply 失败即构建失败」，验证后丢弃分支（不合并）
- [ ] T007 [US1] 进入镜像确认 `AdGuardHome` 二进制与前端静态产物包含定制（grep 文案/GeoCell 文案），侧栏无 Setup Guide

## Phase 4: User Story 2 - 查询日志应答 IP 返回归属地 (P1)

- [ ] T008 [US2] 按 `quickstart.md` 第 2 节触发公网 A/AAAA 查询，核对 `/control/querylog` 的 `answer[].geo` 非空且格式符合 `data-model.md` 短标签规则
- [ ] T009 [US2] 查询私有/回环/CGNAT/非 A-AAAA 记录，核对 JSON 中均不出现 `geo` 键（FR-003、FR-007）
- [ ] T010 [US2] 按 `quickstart.md` 第 3 节核对 UI 表格归属地列、详情响应区归属地与中英文文案
- [ ] T011 [US2] 补测国外 IP、IPv4-mapped IPv6、空/非法字符串输入，核对返回符合 `data-model.md`

## Phase 5: User Story 3 - 离线 xdb 加载与缺失降级 (P2)

- [ ] T012 [US3] 按 `quickstart.md` 第 2 节核对构建层日志与 `ipgeo: loaded <path>` 加载记录（FR-006、FR-010）
- [ ] T013 [US3] 按 `quickstart.md` 第 4 节移走 xdb 目录并重启容器，核对 AGH 正常监听 `:53`、日志出现 skip、`geo` 消失（FR-006）
- [ ] T014 [US3] 设置运行环境变量 `IP2REGION_V4`/`IP2REGION_V6` 指向自定义路径，核对优先加载该路径
- [ ] T015 [US3] 连续两次查询同一 IP，通过日志/基准确认命中 `sync.Map` 缓存不重复读 xdb（FR-007）
- [ ] T016 [US3] 按 `quickstart.md` 第 5 节核对 `IP2REGION_CACHE` 作为层失效键（FR-010）

## Phase 6: Polish & Cross-Cutting

- [ ] T017 [P] 更新 `patches/adguardhome/README.md` 顶部版本号与刷新步骤到 `1.0.0-b.2`（修文档漂移，不改代码）
- [ ] T018 [P] 评估 `sync.Map` 无界缓存的长期内存风险，在 `HANDOVER.md` 记录结论（暂不修改）
- [ ] T019 [P] 核对 SC-001~SC-004 全部有对应断言；补全 `format.go` 映射表覆盖检查

## Dependencies & Execution Order

- Setup（T001–T002 可并行）→ Foundational（T003→T004）→ US1（T005）→ US2（T008–T011）与 US3（T012–T016）可并行 → Polish
- T006 为负向验证，可独立于 T008 进行

## Parallel Example: 补丁验证与降级

```text
T003 [基础] git apply --check
T017 [Polish] README 版本同步
```

## Implementation Strategy

- MVP = US1（能构建）+ US2（API/UI 出现 geo）；
- US3 保证离线与降级不影响 DNS 主服务；
- 所有改动仅允许落在 `patches/adguardhome/`；AGH 升级需重制补丁并重跑本 backlog。