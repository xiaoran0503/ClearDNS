# Tasks: DNS 分流器（Overture）配置与路由语义（as-built 验收 backlog）

**Input**: `specs/003-dns-diversion-routing/`（plan.md、spec.md、research.md、data-model.md、contracts/overture-json.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `src/applet/overture.c` 生成字段与 `contracts/overture-json.md` 完全一致，记录偏差
- [ ] T002 核对 `src/loader/loader.c` 中 `load_diverter` 的规则写入/追加顺序与 `data-model.md` 规则文件表一致

## Phase 2: Foundational

- [ ] T003 在 WSL 对 `src/applet/overture.c`、`src/loader/loader.c` 执行 `gcc -std=gnu99 -Wall -Wextra -Werror -fsyntax-only`
- [ ] T004 将 `quickstart.md` 第 1–2 节的 JSON 断言固化为可重复脚本（`jq`/`python` 校验必填键与可选键省略）

## Phase 3: User Story 1 - 按域名表选择国内组或国外组 (P1)

- [ ] T005 [US1] 用 chinalist 已知域名（如 `baidu.com`）实测，确认仅走 Domestic（结合 overture 日志与返回 IP 归属）
- [ ] T006 [US1] 用 gfwlist 已知域名（如 `google.com`）实测，确认走 Foreign
- [ ] T007 [US1] 用两表均未命中但国内 IP 的域名实测，确认双查后采纳 Domestic；用国外 IP 域名确认采纳 Foreign
- [ ] T008 [US1] 记录一次 PTR 反查 (`dig -x`) 行为到 `HANDOVER.md` 已知盲区（若尚未记录），不改规则数据

## Phase 4: User Story 2 - 生成 overture.json 契约 (P1)

- [ ] T009 [US2] 按 `quickstart.md` 第 1 节启动，逐项核对固定字段（onlyPrimaryDNS/alternativeDNSConcurrent/matcher/EDNS）与双组地址
- [ ] T010 [US2] 配置 hosts/ttl/reject 时核对三键出现且 `hosts.txt`/`ttl.txt` 内容逐项一行（FR-007~FR-009）
- [ ] T011 [US2] 按 `quickstart.md` 第 2 节核对未配置三键时对应 JSON 键完全省略且 `hostsFile.finder` 保留
- [ ] T012 [US2] 复核 `src/applet/overture.c` 的端口校验分支与 `timeout==0` 致命分支（FR-002），确认无法从合法配置触发异常

## Phase 5: User Story 3 - 路由缓存与调试启动 (Priority: P2)

- [ ] T013 [US3] 核对默认配置下 `routeCache` 为 4096/600；设置 8192/300 与 0/0 时原样写出（FR-006）
- [ ] T014 [US3] 以 `--debug` 启动核对 overture 进程 argv 含 `-v`，默认启动不含（FR-012）
- [ ] T015 [US3] 核对 overture 工作目录为 `/etc/cleardns` 且在资源更新 + kill 后由 001 重新拉起的日志链路完整

## Phase 6: Polish & Cross-Cutting

- [ ] T016 [P] 在 `quickstart.md` 补充「容器内无 dig 时如何从旁路容器测试」的一条可执行命令
- [ ] T017 [P] 交叉核对 003 与 004 的端口契约（overture 地址 = dnsproxy listen-ports）并在 `specs/README.md` 保持描述准确
- [ ] T018 [P] 复核 SC-001~SC-005 均有对应任务覆盖

## Dependencies & Execution Order

- Setup → Foundational（T003/T004 可并行）→ US1/US2 可并行（均依赖服务可启动）→ US3 → Polish

## Parallel Example: 契约断言与路由实测

```text
T009 [US2] 生成字段断言
T005 [US1] 国内域名实测
T006 [US1] 国外域名实测
```

## Implementation Strategy

- MVP = US2（配置正确生成）+ US1（实际分流正确）；
- US3 覆盖性能与排障参数；
- 路由算法缺陷归属 overture fork，本仓库只修配置生成/调用契约。