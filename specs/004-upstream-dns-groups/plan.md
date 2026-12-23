# Implementation Plan: 国内外上游 DNS 组（dnsproxy）

**Branch**: `004-upstream-dns-groups` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

`load_domestic`/`load_foreign` 把配置的两个上游段与共享缓存段映射为两个 `dnsproxy_config`，`dnsproxy_load` 校验端口与 `primary` 非空后写出 `/etc/cleardns/domestic.json`、`foreign.json`，并以 `dnsproxy --config-path=<file>` 在工作目录 `/etc/cleardns` 启动两个受管进程（`Domestic`/`Foreign`）。实际解析、缓存与协议处理由 dnsproxy 0.87.1 完成。

## Technical Context

**Language/Version**: C（`gnu99`）生成配置与守护；执行方 Go 编译的 dnsproxy `0.87.1`

**Primary Dependencies**: cJSON、`src/utils/process.c`、dnsproxy 配置语法

**Storage**: `/etc/cleardns/domestic.json`、`/etc/cleardns/foreign.json`

**Testing**: 容器内 JSON 字段断言；`dig @127.0.0.1 -p 4053/6053` UDP 实测；dnsproxy 自身测试由上游仓库覆盖

**Target Platform**: Linux Debian 13 容器

**Project Type**: 配置生成器 + 外部 DNS 代理进程

**Performance Goals**: `all-servers` 默认并发查询多个上游；缓存默认关闭（由 AdGuardHome 缓存）

**Constraints**: 不修改 dnsproxy 源码；上游字符串原样透传；`timeout=0` 与 false 开关通过省略键实现

**Scale/Scope**: 两组 × 最多 5 个字段映射；约 180 行 C 代码

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | PASS | 两份 JSON 每次启动重写 |
| II 固定链路 | PASS | 分别监听 4053/6053 供 overture 调用；默认不在 dnsproxy 侧缓存 |
| III 进程监督 | PASS | Domestic/Foreign 为最早登记的两个受管进程，自愈语义同 001 |
| IV Actions/Debian | PASS | dnsproxy 在 Dockerfile 阶段从源码编译（见 008） |
| V 可追溯 | PASS | 构建注入版本号 `0.87.1` |
| VI 资源完整性 | N/A | 不涉及分流资源文件 |
| VII 上游最小化 | PASS | 无源码改动；配置仅用公开字段 |

**Post-Design Re-check**: PASS。已知 `cache.enable=true` 但省略 `cache.size` 时缓存不生效的行为记录在 spec Edge Cases，不在基线修改。

## Project Structure

```text
specs/004-upstream-dns-groups/
├── plan.md
├── research.md
├── data-model.md
├── contracts/dnsproxy-json.md
├── quickstart.md
├── tasks.md
└── spec.md

src/
├── applet/dnsproxy.c     # dnsproxy_init / dnsproxy_config / dnsproxy_load / dnsproxy_dump
├── loader/loader.c       # load_domestic / load_foreign：字段复制与缓存开关
├── loader/parser.c       # upstream_parser / cache_parser
include/applet/dnsproxy.h
include/constant.h.in     # DOMESTIC_PORT / FOREIGN_PORT
```

**Structure Decision**: `dnsproxy_config` 结构由两组共用，`dnsproxy_load` 通过名称/文件名/端口参数复用同一实现；不引入新模块。