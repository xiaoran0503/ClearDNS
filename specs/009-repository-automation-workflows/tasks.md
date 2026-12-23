# Tasks: 分流资源自动生成与依赖版本巡检（as-built 验收 backlog）

**Input**: `specs/009-repository-automation-workflows/`（plan.md、spec.md、research.md、data-model.md、contracts/workflows-and-outputs.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `assets/gfwlist.py`、`assets/china-ip.py`、`assets/chinalist.py` 的来源数量与过滤/排序/退出码与 `contracts/workflows-and-outputs.md` 第 2 节一致
- [ ] T002 核对 `.github/scripts/check-versions.py` 的解析模式、状态枚举、issue 去重/降级与 `data-model.md`、第 4 节契约一致

## Phase 2: Foundational

- [ ] T003 在 WSL 确认 `python3 --version`（3.13）与 `python3 -c "import netaddr"`；缺失则仅记录不安装系统外依赖
- [ ] T004 将 `quickstart.md` 第 3 节全源失败保护做成一次性本地用例，确认不写文件且退出码非 0

## Phase 3: User Story 1 - 每日生成并提交资源 (P1)

- [ ] T005 [US1] 手动 dispatch `Update Assets`，核对 Generate 三脚本成功、Validate 打印行数且达标（FR-001~FR-003）
- [ ] T006 [US1] 核对 Compress 后 `assets/*.txt.xz` 更新，与 `.txt` 同提交（FR-004）
- [ ] T007 [US1] 核对 Commit 步骤 bot 身份、信息格式 `build: update assets YYYY-MM-DD`、无变化时 `No changes to commit`（FR-005）
- [ ] T008 [US1] 核对 Update Assets 成功后触发一次 Docker Build（workflow_run），失败场景跳过（FR-001 与 008 联动）

## Phase 4: User Story 2 - 容错与空数据保护 (P1)

- [ ] T009 [US2] 按 `quickstart.md` 第 3 节隔离验证全源失败时三脚本均退出非 0 且不写目标文件（FR-006）
- [ ] T010 [US2] 构造单源失败的等价场景（脚本级 mock 或用不可达代理仅阻断单个来源），核对 stderr `[warn] source failed` 与继续输出有效条目
- [ ] T011 [US2] 核对域名脚本正则过滤与排除裸 IPv4、排序去重、末尾换行（FR-007）
- [ ] T012 [US2] 用包含 IPv4、IPv6、CIDR、非法条目的样例验证 `china-ip.py` 输出顺序与聚合结果（FR-007）

## Phase 5: User Story 3 - 版本巡检与 issue (P2)

- [ ] T013 [US3] 手动 dispatch `Check Versions`，核对解析 8 项组件（含 cmake 区间）并正确标注 `✅/⚠️/🔔/❓/🔴`（FR-009、010）
- [ ] T014 [US3] 核对 job summary 出现 8 行表格；移除 `GITHUB_STEP_SUMMARY` 时仅 stdout 输出
- [ ] T015 [US3] 存在待更新项时核对创建 issue 标题/标签/正文；同日重复 dispatch 不重复创建（FR-011）
- [ ] T016 [US3] 模拟 `GH_TOKEN` 无 issue 权限或 API 失败，核对脚本打印警告并退出 0（FR-011 降级）
- [ ] T017 [US3] 核对缺 `--repo`/Dockerfile 不存在时退出码 1（FR-012）

## Phase 6: Polish & Cross-Cutting

- [ ] T018 [P] 在 `HANDOVER.md` 复核巡检误报（AGH beta 线）与网络异常行为记录；在脚本注释/文档中说明未捕获网络异常的影响
- [ ] T019 [P] 评估 `check-versions.py` 对网络/解析异常是否需要包裹为「该组件解析失败」而不是整体 job 失败，结论写回 `research.md`（待用户确认是否改脚本）
- [ ] T020 [P] 核对 SC-001~SC-005 均有任务覆盖；确认 `assets/README.md` 的来源说明与脚本一致

## Dependencies & Execution Order

- Setup（T001–T002 可并行）→ Foundational（T003→T004）→ US1（T005）→ US2 与 US3 可并行 → Polish

## Parallel Example: 失败保护与巡检表格

```text
T009 [US2] 全源失败退出码与不写文件
T013 [US3] 版本对照表
T017 [US3] 缺参数退出码
```

## Implementation Strategy

- MVP = US1 + US2（每日资源可用且不写空）；
- US3 辅助维护，不直接影响 DNS 运行时；
- 所有脚本改动必须保持「全源失败非零退出」与「issue 失败不阻断」两条契约。