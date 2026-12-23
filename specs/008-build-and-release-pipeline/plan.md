# Implementation Plan: 容器镜像构建与发布流水线

**Branch**: `008-build-and-release-pipeline` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

`Dockerfile` 以 Debian 13.7-slim 为基底，分阶段编译 dnsproxy 0.86.0（Go）、overture fork 2.6.2（Go）、AdGuardHome 1.0.0-b.2（Go + Node 前端 + 补丁叠加）、ClearDNS（C + Rust staticlib，cmake 由 pip 安装 `>=4.2,<5`，版本号取 `git describe --tags`）、下载 ip2region xdb、把仓库 `assets/*.xz` 重打包为 `/assets.tar.xz`；release 阶段对四二进制尽力做 UPX；最终镜像安装 cron/procps/findutils/xz-utils 等并设置 `/cleardns` 为工作目录、`cleardns` 为入口。`.github/workflows/docker-build.yml` 负责 push/workflow_run/workflow_dispatch 触发、构建参数、GHA 层缓存与 Docker Hub 推送。

## Technical Context

**Language/Version**: Dockerfile（BuildKit 多阶段）、C99/CMake（pip cmake >=4.2,<5）、Rust 1.99.1、Go 1.27.4、Node 26.13.0、Python（pip 安装 cmake）

**Primary Dependencies**: `debian:13.7-slim`、`golang:1.27.4-trixie`、`node:26.13.0-trixie`、`rust:1.99.1-trixie`、上游源码 tarball/仓库、GitHub Actions（checkout@v5、setup-buildx、login/build-push、metadata）

**Storage**: 镜像内 `/usr/bin/{cleardns,dnsproxy,overture,AdGuardHome}`、`/assets.tar.xz`、`/usr/share/ip2region/*.xdb`；GHA 层缓存

**Testing**: GitHub Actions 构建日志；镜像内 `cleardns --version` / 组件版本 / 文件哈希；WSL 拉取产物冒烟

**Target Platform**: `linux/amd64`（默认），`debian:13.7-slim`（trixie）

**Project Type**: 容器镜像构建与 CI/CD

**Performance Goals**: 构建 ≤90 分钟（workflow timeout）；GHA `cache-from/to type=gha,mode=max` 复用层；`IP2REGION_CACHE` 每日失效保证 xdb 刷新

**Constraints**: 禁止 Alpine 运行时；禁止本地构建；二进制动态链接 glibc；版本矩阵固定；不升级大版本无需用户拍板

**Scale/Scope**: Dockerfile 约 200 行、10+ 阶段；1 个工作流（含 3 个触发源）

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | N/A | 镜像只携带默认二进制与资源，运行期配置由 002 生成 |
| II 固定链路 | PASS | 镜像入口唯一 `cleardns`，监听端口由运行期配置决定 |
| III 进程监督 | PASS | 容器作为 PID 1 运行 `cleardns`（ENTRYPOINT），子组件守护见 001 |
| IV Actions/Debian | PASS | 全部在 GHA `ubuntu-26.04` 构建；基础镜像 Debian；基础镜像/组件大版本升级需用户拍板 |
| V 可追溯/缓存失效 | PASS | OCI title/revision/source；`git describe` 版本；`IP2REGION_CACHE` 失效键；assets 走构建上下文 |
| VI 资源完整性 | PASS | assets 从仓库 `.xz` 重打包，不联网下载；UPX 失败不阻断 |
| VII 安全边界 | PASS | Docker Hub 凭证仅 Secrets；不改上游源码（仅 006 补丁） |

**Post-Design Re-check**: PASS。已知 `ARG APT_MIRROR` 未使用（遗留声明）；镜像 tag 在 checkout 之后推送会导致版本号滞后（发版流程约束）。

## Project Structure

```text
specs/008-build-and-release-pipeline/
├── plan.md
├── research.md
├── data-model.md
├── contracts/image-and-build.md
├── quickstart.md
├── tasks.md
└── spec.md

Dockerfile                              # 多阶段构建
.dockerignore                           # 排除 bin/ 与 src/target
.github/workflows/docker-build.yml      # 触发/构建/推送
CMakeLists.txt、src/CMakeLists.txt      # C 构建、VERSION 注入、链接
include/constant.h.in                   # @VERSION@ 模板
src/assets/Cargo.toml、src/to-json/Cargo.toml、src/Cargo.toml
patches/adguardhome/                    # 构建期叠加（见 006）
assets/*.txt.xz                         # 构建期解压重打包（见 009）
HANDOVER.md                             # 版本矩阵/发版顺序/已知坑
```

**Structure Decision**: 单 Dockerfile 多阶段构建，不在仓库维护 docker-compose/部署脚本；CI 工作流与 Dockerfile 参数一一对应。