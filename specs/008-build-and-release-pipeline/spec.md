# Feature Specification: 容器镜像构建与发布流水线

**Feature Branch**: `008-build-and-release-pipeline`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐 `Dockerfile` 多阶段构建、版本注入、镜像布局与 `.github/workflows/docker-build.yml` 发布流水线的规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - push 或定时触发后由 Actions 产出完整镜像 (Priority: P1)

维护者 push 到 `master`，或每日 Update Assets 成功完成后，或手动在 Actions 页面填 tag 触发，Docker Build 工作流在 `ubuntu-26.04` 上完成全部组件编译并把镜像推送到 Docker Hub `xiaoran05032/cleardns`。

**Why this priority**: 这是唯一合法的构建与交付通道（宪法原则 IV）；本地不编译。

**Independent Test**: 触发 workflow，检查各阶段成功、镜像 `latest` 与可选 tag 被推送、镜像内四二进制与资源/xdb 齐备。

**Acceptance Scenarios**:

1. **Given** push 到 `master` 且变更只涉及 `assets/**`、`CHANGELOG.md`、`README.md` 或 `.github/workflows/update-assets.yml`，**When** 触发 push 事件，**Then** Docker Build 不运行（paths-ignore）。
2. **Given** Update Assets 工作流在 `master` 上完成且结论为 success，**When** `workflow_run` 事件到达，**Then** Docker Build 自动运行；若结论为 failure/cancelled，**Then** 构建 job 被跳过。
3. **Given** 手动 `workflow_dispatch` 填写 tag `v2.2.0`，**Then** 镜像同时推送 `latest` 与 `v2.2.0`；不填 tag 时只推 `latest`。
4. **Given** 同一时刻已有一次构建在运行，**When** 新构建触发，**Then** `concurrency.group=docker-build` 且 `cancel-in-progress=true`，旧构建被取消。

---

### User Story 2 - 多阶段构建产出固定版本矩阵的运行时 (Priority: P1)

Dockerfile 使用 Debian 13.7-slim 作为构建与运行基础，固定 Go/Node/Rust/dnsproxy/overture/AdGuardHome 版本，动态链接 glibc 的 `cleardns` 与三组件一起经 UPX 压缩后放入最终镜像。

**Why this priority**: 版本矩阵与链接方式决定镜像可用性、体积与可复现性。

**Independent Test**: 构建后进入镜像执行 `cleardns --version`、`dnsproxy --version`、`overture -v`、`AdGuardHome --version`（或等价版本检查），并核对 `/usr/bin` 与资源路径。

**Acceptance Scenarios**:

1. **Given** 当前 Dockerfile，**Then** 版本矩阵为：Debian `13.7-slim`、Go `1.27.4-trixie`、Node `26.13.0-trixie`、Rust `1.99.1-trixie`、dnsproxy `0.86.0`、overture fork `2.6.2`、AdGuardHome `1.0.0-b.2`、cmake 约束 `>=4.2,<5`。
2. **Given** 构建完成，**Then** 最终镜像包含 `/usr/bin/cleardns`、`/usr/bin/dnsproxy`、`/usr/bin/overture`、`/usr/bin/AdGuardHome`、`/assets.tar.xz`、`/usr/share/ip2region/ip2region_v4.xdb`、`/usr/share/ip2region/ip2region_v6.xdb`，工作目录 `/cleardns`，入口 `cleardns`。
3. **Given** 构建完成，**Then** `cleardns --version` 显示 `git describe --tags` 得到的版本号；当构建上下文无 git 元数据时回退为 `unknown` 并记录警告。
4. **Given** UPX 对某二进制压缩失败，**When** release 阶段执行，**Then** 打印 `skip upx: <file>` 并继续，不阻断构建。
5. **Given** 镜像元数据，**Then** OCI 标签包含 `title=ClearDNS`、`revision=<github.sha>`、`source=https://github.com/xiaoran0503/ClearDNS`。

---

### User Story 3 - 构建期远程数据与层缓存可控 (Priority: P2)

ip2region xdb 在构建期下载，分流资源从仓库文件打包。每日重建必须真正刷新 xdb 与分流表，而不是复用旧层。

**Why this priority**: 曾出现「每日重建但数据陈旧」的真实故障，必须有明确的缓存失效机制。

**Independent Test**: 对比连续两日构建的镜像内 xdb 与 assets 哈希是否与仓库/上游一致；修改 `IP2REGION_CACHE` 观察 ip2region 阶段是否重新执行。

**Acceptance Scenarios**:

1. **Given** 工作流构建参数，**Then** `IP2REGION_CACHE=<UTC yyyymmdd>` 每次构建按日期变化，使 ip2region 层失效并重新下载 v4/v6 xdb 并打印哈希；`IP2REGION_V4`/`IP2REGION_V6` 可通过 `--build-arg` 覆盖下载 URL。
2. **Given** 仓库内 `assets/*.txt.xz` 更新提交，**When** 构建，**Then** assets 阶段通过 `COPY assets/*.xz` 获取新内容，层键随文件内容变化；`xz -d` 后重新打包为 `/tmp/assets.tar.xz`（成员 `gfwlist.txt`、`china-ip.txt`、`chinalist.txt`）。
3. **Given** 构建参数 `GH_MIRROR` 为空、`GOPROXY=https://proxy.golang.org,direct`（CI 默认），**Then** 所有 GitHub 下载直连官方源；如需镜像加速可覆盖 `GH_MIRROR` 前缀。
4. **Given** `IP2REGION_CACHE` 保持相同值，**When** 重复构建，**Then** ip2region 阶段可能命中缓存复用旧 xdb（已知层缓存语义，属预期行为）。

### Edge Cases

- CMake `git describe --tags` 在没有 git 元数据或浅克隆无 tag 时输出为空，回退 `unknown` 并 WARNING；CI 必须 `fetch-depth: 0`。
- 版本号取自 checkout 时可达的 tags；若新 tag 在 CI checkout 之后才推送，该次构建仍显示旧版本，发版流程要求「先推 tag，再推触发构建的提交」。
- `ARG APT_MIRROR` 在 Dockerfile 头部声明，但当前各阶段 apt 仍使用 Debian 默认源，未实际应用该参数（as-built 遗留，不要求修复）。
- `dnsproxy` 构建通过 `golibs/version.version` 注入版本号；`overture` 通过 `main.version` 注入 `v<OVERTURE>`；AdGuardHome 以 `make CHANNEL=release VERBOSE=1 GOTOOLCHAIN=local` 编译，前端由 Node 阶段 `make js-deps`/`js-build` 产出后拷入 Go 阶段。
- `cleardns` 阶段安装 `libc6-dev` 以支持 glibc 动态链接，不使用静态 musl；链接参数为 `assets to_json pthread dl m`，编译选项 `-Wall -Wextra -Werror`。
- `.dockerignore` 排除 `bin` 与 `src/target`，避免本地 CMakeCache 与未跟踪 Rust 产物进入构建上下文；Rust 静态库只从 `rust-mods` 阶段拷贝。
- 最终镜像安装 `cron` 并创建 `/usr/sbin/crond -> /usr/sbin/cron` 软链，另含 `procps`（pgrep）与 `findutils`（xargs）供资源更新后重启 overture。
- 私有凭证（`DOCKERHUB_USERNAME`/`DOCKERHUB_TOKEN`）只存于 GitHub Secrets，不写入仓库。
- 本地冒烟只允许拉取已发布镜像（经 `docker.1ms.run` 镜像加速），不在本地执行 `docker build`。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: 构建必须在 GitHub Actions `ubuntu-26.04` runner 上执行；工作流名为 `Docker Build`，产物推送到 `xiaoran05032/cleardns`，默认 tag `latest`，手动输入 tag 时附加同名 tag。
- **FR-002**: 触发条件必须为：push `master`（忽略 `assets/**`、`CHANGELOG.md`、`README.md`、`.github/workflows/update-assets.yml`）；`workflow_run`（`Update Assets` completed、分支 `master`、仅上游成功时执行）；`workflow_dispatch`（可选 tag 输入）。
- **FR-003**: 工作流必须设置 `permissions.contents: read`、`timeout-minutes: 90`、并发组 `docker-build` 且取消进行中的旧构建，checkout 必须 `fetch-depth: 0`。
- **FR-004**: 构建参数必须传入 `GH_MIRROR=`（空）、`GOPROXY=https://proxy.golang.org,direct`、`IP2REGION_CACHE=<date -u +%Y%m%d>`、`BUILD_REVISION=<github.sha>`，并使用 `cache-from/cache-to: type=gha`（`mode=max`）。
- **FR-005**: 最终镜像与构建阶段的基础镜像必须全部基于 Debian（默认 `debian:13.7-slim`、`golang:1.27.4-trixie`、`node:26.13.0-trixie`、`rust:1.99.1-trixie`），不得出现 Alpine 运行时。
- **FR-006**: dnsproxy 必须从 `AdguardTeam/dnsproxy` `v0.86.0` 源码以 `CGO_ENABLED=0` 编译并注入版本号 `0.86.0`；overture 必须从 `xiaoran0503/overture` `v2.6.2` 源码以 `./main` 编译并注入 `v2.6.2`。
- **FR-007**: AdGuardHome 必须克隆 `AdguardTeam/AdGuardHome` `v1.0.0-b.2`（depth=1），叠加 `patches/adguardhome/overlay/` 后 `git apply` 全部 `patches/adguardhome/git/*.patch`；前端由 Node 阶段构建，后端由 Go 阶段编译。
- **FR-008**: Rust workspace 必须在 `rust-mods` 阶段 `cargo fetch` + `cargo build --release`，产出 `libassets.a` 与 `libto_json.a` 供 cleardns 阶段链接。
- **FR-009**: `cleardns` 必须在 Debian 阶段用 pip 安装 `cmake>=4.2,<5` 后 `cmake .. && make && strip cleardns`；版本号来自 `git describe --tags`，为空回退 `unknown`。
- **FR-010**: ip2region 阶段必须把 v4/v6 xdb 下载到 `/usr/share/ip2region/`，`IP2REGION_CACHE` 作为层失效键，`IP2REGION_V4`/`IP2REGION_V6` 可覆盖 URL，并输出 sha256；最终镜像必须拷贝该目录。
- **FR-011**: assets 阶段必须从构建上下文的 `assets/gfwlist.txt.xz`、`china-ip.txt.xz`、`chinalist.txt.xz` 解压并重新打包为 `/tmp/assets.tar.xz`，经 release 阶段放到最终镜像 `/assets.tar.xz`。
- **FR-012**: release 阶段必须把四个二进制放入 `/release/usr/bin/`，对每个执行 `upx -9 <file>`，失败则打印 `skip upx` 并继续；最终镜像必须拷贝 `/release/` 到根、安装 `ca-certificates cron procps findutils xz-utils`、建立 `crond` 软链、设置 `WORKDIR /cleardns/` 与 `ENTRYPOINT ["cleardns"]`。
- **FR-013**: 镜像必须声明 OCI 标签 `title`、`revision`（来自 `BUILD_REVISION`，默认 `unknown`）、`source=https://github.com/xiaoran0503/ClearDNS`。
- **FR-014**: 任何新增的「构建期从网络抓取远程内容」的阶段必须提供可失效的构建参数或改为进入构建上下文，否则不得合入（防旧层复用）。

### Key Entities

- **镜像**：`xiaoran05032/cleardns:{latest,<tag>}`，包含四二进制、`/assets.tar.xz`、`/usr/share/ip2region/*.xdb` 与运行时工具。
- **版本矩阵**：Dockerfile 中 `ARG DEBIAN/NODE/RUST/GOLANG`、`ENV DNSPROXY/OVERTURE/ADGUARD` 与 cmake pip 约束。
- **构建缓存**：GHA `type=gha,mode=max`，加上 `IP2REGION_CACHE` 失效键与 assets 内容层键。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 一次 `push master` 或手动 dispatch 构建全流程 success，Docker Hub 出现对应 `latest`/`<tag>` 标签。
- **SC-002**: 镜像内执行四个组件版本检查，输出分别匹配当前版本矩阵（如 `ClearDNS version v2.1.1-...`、`dnsproxy 0.86.0`、`Overture v2.6.2`、`AdGuard Home v1.0.0-b.2`）。
- **SC-003**: 镜像内 `/usr/share/ip2region/` 两个 xdb 文件大小与上游对应提交一致；`/assets.tar.xz` 解压后三文件哈希等于仓库 `assets/*.txt`。
- **SC-004**: 连续两日触发构建时，`IP2REGION_CACHE` 不同导致 ip2region 阶段重建，镜像 digest 变化；仅修改 `assets/**` 的提交不触发 Docker Build（由 Update Assets 自动重建带动）。
- **SC-005**: 仅包含忽略路径的 push 不产生新的镜像构建；手动带 tag 构建同时产出 `latest` 与该 tag。

## Assumptions

- Docker Hub 推送凭证由仓库 Secrets 提供，属部署配置，不入库。
- 镜像 tag 发布节奏由用户决定；版本号自动取 `git describe --tags`，发版需先推 tag 再推提交。
- 本地开发机不编译、不构建镜像（用户强约束）；本规格的所有验证由 GitHub Actions 与拉取产物冒烟完成。
- `patches/adguardhome/README.md` 的刷新步骤仍引用旧版本号，升级 AdGuardHome 时需按实际版本重制补丁（见 006 规格）。

## Source Anchors (as-built)

- `Dockerfile` — 全部构建阶段、版本矩阵、缓存失效键、最终镜像布局
- `.dockerignore` — 排除本地 `bin` 与 `src/target`
- `CMakeLists.txt`、`src/CMakeLists.txt`、`include/constant.h.in` — CMake 版本、编译选项、链接库、`VERSION` 注入
- `src/loader/default.c` — 默认配置中的资产 URL（与构建期打包的 assets 对应）
- `.github/workflows/docker-build.yml` — 触发、权限、构建参数、标签与缓存
- `HANDOVER.md` — §五 版本矩阵与构建期资源陈旧坑、发版 tag 顺序