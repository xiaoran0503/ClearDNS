# Implementation Plan: 分流资源加载、定时更新与合并

**Branch**: `007-asset-lifecycle-and-updates` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

资源链路分四段：① `load_diverter` 先写用户自定义规则到 `/etc/cleardns/*.txt`，assets 启用时再从 `/assets.tar.xz` 解压缺失的 `/cleardns/assets/<file>` 并追加到规则文件末尾；② `crontab_load` 校验 `assets.cron` 后写 root crontab（`<cron>\tkill -14 <pid>`，0600 root:root）并启动 crond；③ 启动完成后若有 crond，编排器向自身发 `SIGALRM` 立即触发一次更新，之后每日由 cron 触发；④ `assets_update_run` 遍历 `assets.update` 调用 Rust `asset_update` 抓取/清洗/去重/原子写盘，随后重写合并文件并 `pgrep overture | xargs -r kill` 让 001 重启 overture。

## Technical Context

**Language/Version**: C（`gnu99`）+ Rust 2021（`src/assets` staticlib，`reqwest`/`tokio`/`backoff` 等以 Cargo.toml 为准）

**Primary Dependencies**: libc、crontab/crond（镜像内 Debian `cron`）、`pgrep`（procps）、`xargs`（findutils）、`tar`/`gzip`/`xz`（构建期与运行期解压）

**Storage**: `/assets.tar.xz`（只读内置）、`/cleardns/assets/*.txt`（可更新）、`/etc/cleardns/*.txt`（每次启动/更新重建）、`/var/spool/cron/crontabs/root`

**Testing**: Rust `assets` 单测（含网络/本地抓取用例，需构建环境）；容器冒烟：文件行数/合并顺序、cron 触发、404 保持旧文件、非法 cron 拒绝

**Target Platform**: Linux Debian 13 容器

**Project Type**: C 编排 + Rust 网络抓取静态库

**Performance Goals**: 启动期更新在后台主循环内完成；HTTP 单请求 120s 超时，最多 3 次请求；对规则文件追加为顺序 IO

**Constraints**: 单个资产全有或全无；写盘必须 `.tmp`+`rename`；不校验远程内容行数下限（运行期）；cron 表达式严格 5 字段白名单

**Scale/Scope**: 3 个内置资产 + 自定义映射；Rust 抓取约 200 行、C 资源/定时约 350 行

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | PASS | 规则文件与 crontab 均每次重建，不手改 |
| II 固定链路 | PASS | 更新后重启 overture 让新表生效，不经 AGH 绕过 |
| III 进程监督 | PASS | SIGALRM/SIGCHLD 均标志位处理；overture kill 后由 001 重启；Crond 为受管进程 |
| IV Actions/Debian | PASS | 构建期打包 `/assets.tar.xz`（008）与每日产出 assets（009） |
| V 可追溯 | PASS | 默认资产源指向本仓库 master；更新日志打印失败来源 |
| VI 资源完整性 | PASS | 全有或全无、2xx 校验、去重、原子写、自定义在前、更新后重合并+重启 |
| VII 安全边界 | PASS | cron 白名单校验 + 0600 root:root；本地路径相对 `ASSETS_DIR`；URL 视为信任来源 |

**Post-Design Re-check**: PASS。已知：空来源列表会写出空文件（spec 已记录）；运行期无最低行数闸门（闸门在 009）。

## Project Structure

```text
specs/007-asset-lifecycle-and-updates/
├── plan.md
├── research.md
├── data-model.md
├── contracts/asset-update-ffi.md
├── quickstart.md
├── tasks.md
└── spec.md

src/
├── utils/assets.c          # assets_load / extract / update_run / SIGALRM 标志
├── applet/crontab.c        # check_cron_expression / crontab 生成 / crond 进程
├── loader/loader.c         # load_diverter（自定义写文件 + 追加内置）、load_diverter_assets
├── assets/                 # Rust crate（staticlib）
│   ├── src/fetch.rs        # http_fetch / local_fetch / asset_tidy / asset_fetch
│   ├── src/ffi.rs          # asset_update / assets_log_init / 原子写盘
│   └── Cargo.toml
└── cleardns.c              # 启动后 kill(self, SIGALRM)
include/utils/assets.h
include/constant.h.in       # ASSETS_DIR / ASSETS_PKG / UPDATE_CRON / 资源名
```

**Structure Decision**: 网络抓取放 Rust 独立 staticlib，C 侧通过 `ffi.h` 调用；crontab 生成复用现有 applet 约定作为受管进程。