# Tasks: 容器镜像构建与发布流水线（as-built 验收 backlog）

**Input**: `specs/008-build-and-release-pipeline/`（plan.md、spec.md、research.md、data-model.md、contracts/image-and-build.md、quickstart.md）

## Phase 1: Setup

- [ ] T001 核对 `Dockerfile` 的 ARG/ENV 与 `data-model.md` 版本矩阵一致；核对 `ENTRYPOINT`/`WORKDIR`/Labels/包清单与 `contracts/image-and-build.md` 第 3 节一致
- [ ] T002 核对 `.github/workflows/docker-build.yml` 的触发、并发、超时、权限、build-args、tags 与第 4 节契约一致

## Phase 2: Foundational

- [ ] T003 在 WSL 跑通 `quickstart.md` 第 3 节镜像内版本与内容清单检查，保存输出为发版证据
- [ ] T004 准备一份可复用的「构建后检查清单」：`IP2REGION_CACHE` 日志、xdb sha256、`/assets.tar.xz` 成员与哈希、OCI Labels

## Phase 3: User Story 1 - 触发与发布流水线 (P1)

- [ ] T005 [US1] 用 `workflow_dispatch` 带 tag 触发一次构建，核对 `latest` 与输入 tag 均推送成功
- [ ] T006 [US1] 不带 tag 触发一次（或不提供输入模拟），核对只推 `latest`
- [ ] T007 [US1] 验证 `workflow_run` 分支：在 Update Assets 成功运行后确认 Docker Build 自动启动；失败/取消时跳过
- [ ] T008 [US1] 验证 push 忽略路径（`assets/**`、`CHANGELOG.md`、`README.md`、`.github/workflows/update-assets.yml`）不触发构建
- [ ] T009 [US1] 连续触发两次构建确认并发组取消旧运行（`cancel-in-progress`）

## Phase 4: User Story 2 - 多阶段产物与版本矩阵 (P1)

- [ ] T010 [US2] 按 `quickstart.md` 第 3 节核对四二进制版本输出与 `data-model.md` 版本矩阵一致
- [ ] T011 [US2] 核对 `cleardns` 动态链接（`ldd /usr/bin/cleardns` 含 libc）且 `cleardns --version` 与 `git describe --tags` 一致
- [ ] T012 [US2] 核对 `.dockerignore` 排除 `bin`、`src/target`；`release` 阶段 UPX 跳过场景不阻断（可通过历史日志或临时改动验证）
- [ ] T013 [US2] 核对最终镜像运行时包 `ca-certificates/cron/procps/findutils/xz-utils` 与 `/usr/sbin/crond` 软链存在，crond 可由 cleardns 启动

## Phase 5: User Story 3 - 构建期远程数据与缓存失效 (P2)

- [ ] T014 [US3] 按 `quickstart.md` 第 2/4 节核对当天 `IP2REGION_CACHE` 值变化引发 ip2region 阶段重建且 xdb sha256 与上游一致
- [ ] T015 [US3] 核对 `assets/*.txt.xz` 更新后 assets 阶段重建，镜像内 `/assets.tar.xz` 解压哈希与仓库 `assets/*.txt` 相同（SC-003）
- [ ] T016 [US3] 用 `--build-arg IP2REGION_V4=<自定义URL>` 触发一次 dispatch 构建验证覆盖生效（可选，避免影响 latest 可仅观察日志）
- [ ] T017 [US3] 核对 `GH_MIRROR` 为空时下载直连官方源；在 Dockerfile 注释中确认其用法说明清晰

## Phase 6: Polish & Cross-Cutting

- [ ] T018 [P] 在 `HANDOVER.md` 复核发版顺序（先推 tag 再推提交）与版本滞后坑记录
- [ ] T019 [P] 处理 `ARG APT_MIRROR` 遗留：要么在 Dockerfile 中实际应用 apt 源替换，要么删除声明并记录决定（需用户确认后改）
- [ ] T020 [P] 核对 SC-001~SC-005 全部有对应断言；将 quickstart 的第 3/4 节命令并入发版 checklist

## Dependencies & Execution Order

- Setup（T001–T002 可并行）→ Foundational（T003→T004）→ US1（T005）→ US2/US3 可并行（需已构建镜像）→ Polish
- T007 依赖 Update Assets 当天运行，可与 T016 并行

## Parallel Example: 镜像内容核对

```text
T010 [US2] 版本输出
T013 [US2] 运行时包与 crond
T015 [US3] assets 哈希
```

## Implementation Strategy

- MVP = US1 + US2（能自动构建、镜像可跑）；
- US3 保证数据新鲜、缓存不陈旧；
- 任何改动构建链的变更先更新 `contracts/image-and-build.md` 再改 Dockerfile/工作流。