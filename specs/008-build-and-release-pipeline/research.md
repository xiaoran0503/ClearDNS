# Research: 镜像构建与发布（as-built）

## Decision 1: Debian 全阶段 + glibc 动态链接

- **Decision**: 构建与运行统一 Debian（13.7-slim / trixie），`cleardns` 安装 `libc6-dev` 后默认动态链接 glibc；Go 工具用 `CGO_ENABLED=0` 静态编译并 strip。
- **Rationale**: 用户硬约束不使用 Alpine；Debian 的 cron 行为、glibc 与运行时 cron 路径可预期，避免 musl 兼容问题。
- **Alternatives considered**: Alpine 运行时（体积小但用户明确禁止、且 Debian 下的 cron/pgrep 依赖不同）；`cleardns` 全静态 musl（与 RPM/glibc 兼容性差，当前不需要）。

## Decision 2: 版本矩阵集中 Dockerfile ARG/ENV

- **Decision**: `ARG DEBIAN/NODE/RUST/GOLANG` 与 `ENV DNSPROXY/OVERTURE/ADGUARD` 作为唯一版本来源；`.github/scripts/check-versions.py` 负责解析巡检。
- **Rationale**: 版本变更一处修改；巡检脚本可自动发现上游更新。
- **Alternatives considered**: 单独 versions.yml（需要改检查脚本与构建参数传递，收益低）；不固定 tag（不可复现）。

## Decision 3: `IP2REGION_CACHE` 作为远程下载层失效键

- **Decision**: ip2region 阶段使用 `ARG IP2REGION_CACHE=unset`，Dockerfile 在 `RUN` 中打印该值并执行下载；CI 传入 `date -u +%Y%m%d`。
- **Rationale**: GHA BuildKit 层缓存不感知 `RUN` 内网络内容变化；不改变 ARG 会永久复用旧层（v2.1.1 前实际踩坑）。
- **Alternatives considered**: 每次 `--no-cache`（全阶段重建太慢）；把 xdb 提交进仓库（二进制 + 体积增长，且更新脚本复杂）。

## Decision 4: assets 通过构建上下文 `.xz` 重打包

- **Decision**: `COPY assets/*.xz /tmp/assets/` → `xz -d` → `tar cJf /tmp/assets.tar.xz gfwlist.txt china-ip.txt chinalist.txt`；release 阶段放入 `/release/assets.tar.xz`。
- **Rationale**: 层键随文件内容变化；仓库已有 `.xz` 由 009 维护，构建不需要网络。
- **Alternatives considered**: 在 `RUN` 中 curl 下载 txt 再打包（又落入缓存键问题）；直接把 xz 放进镜像运行期解压（运行期工具依赖与 tar 成员差异）。

## Decision 5: 四个二进制在 release 阶段尽力 UPX

- **Decision**: `upx -9 --best` 对 `dnsproxy/overture/AdGuardHome/cleardns` 逐个压缩，失败打印 `skip upx: <file>` 并继续。
- **Rationale**: 显著缩小镜像；不同架构/版本对 UPX 兼容性有差异，因此失败不阻断。
- **Alternatives considered**: 强制 UPX（新版本二进制不兼容会直接构建失败）；不压缩（镜像更大，拉取更慢）。

## Decision 6: `git describe` 版本注入 + tag 先推

- **Decision**: `cleardns` 阶段 `git describe --tags` 取版本（空则 `unknown` 并 WARNING），通过 CMake `constant.h` 注入；CI checkout `fetch-depth: 0`。发版要求先推送 tag，再触发构建。
- **Rationale**: 版本与 git 历史强绑定；浅克隆会拿不到 tag 需完整 fetch；若 tag 在 checkout 之后才推，本次构建版本号滞后。
- **Alternatives considered**: 由工作流输入版本号（手动、易忘）；用 `github.ref_name`（分支构建得 `master` 无意义）。

## Decision 7: 工作流触发与去抖

- **Decision**: push `master`（忽略资源/文档/update-assets 路径）、`workflow_run`（Update Assets completed 且 success、branch master）、`workflow_dispatch`（可选 tag）；`concurrency: docker-build, cancel-in-progress: true`；`timeout-minutes: 90`。
- **Rationale**: 资源更新由 `workflow_run` 带动构建（因为 assets 路径被忽略），避免资源提交直接抢跑；同一时刻只保留最新构建。
- **Alternatives considered**: 在 update-assets 里直接调用 docker-build（耦合工作流、难复用）；不限制并发（重复消耗 runner 与覆盖 tag）。

## 未决/已知事项

- `ARG APT_MIRROR` 声明但未实际替换 apt 源，属遗留；是否启用待用户决定。
- `GH_MIRROR` 默认空；国内如果 Actions runner 访问 GitHub 慢可覆盖前缀。
- `push` 忽略 `assets/**` 意味着人工仅修改 assets 并 push 时不会自动构建镜像，需等次日 Update Assets 或手动 dispatch；这是设计而非缺陷。
- 当前所有构建产出为单架构；多架构不在规格范围。