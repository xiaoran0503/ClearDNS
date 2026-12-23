# Implementation Plan: DNS 分流器（Overture）配置与路由语义

**Branch**: `003-dns-diversion-routing` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

`cleardns` 不实现 DNS 路由，而是把 `cleardns.yml` 的 diverter/domestic/foreign/reject/hosts/ttl 选项翻译为 `/etc/cleardns/overture.json`，把自定义规则写成 `/etc/cleardns/{gfwlist,china-ip,chinalist}.txt`（并在 assets 启用时追加内置资源），再以 `overture -c overture.json` 启动 fork 版 overture。路由算法（suffix-tree 匹配、双组并发、china-ip 归属判定）由 overture fork（v2.6.2）实现。

## Technical Context

**Language/Version**: C（`gnu99`）生成配置；路由执行方为 Go 编译的 overture fork `v2.6.2`

**Primary Dependencies**: cJSON、`src/utils/assets.c`（合并规则）、overture fork 配置字段契约

**Storage**: `/etc/cleardns/overture.json`、`hosts.txt`、`ttl.txt`、三份规则表；`/cleardns/assets/` 为内置资源落点

**Testing**: 容器内 JSON 结构断言 + 从 `:5353`（或关闭 AGH 时主端口）发 UDP 查询验证分流结果；路由算法单测在 overture fork 仓库

**Target Platform**: Linux Debian 13 容器

**Project Type**: 配置生成器 + 外部 DNS 代理进程

**Performance Goals**: routeCache 默认 4096/600；查询延迟由 overture/dnsproxy 决定（不设 SLO）

**Constraints**: `timeout` 固定 6 秒、`ednsClientSubnet` 固定禁用、overture 只读 `WORK_DIR` 相对文件名；不修改 overture 源码

**Scale/Scope**: 约 200 行配置生成代码；生成 JSON 约 40 行；并发查询量由 overture/dnsproxy 决定

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | PASS | `overture.json` 与规则文件每次启动重写，不手改 |
| II 固定链路 | PASS | 上游组地址固定取 004 的端口；AGH 关闭时 bind 主端口 |
| III 进程监督 | PASS | overture 登记为受管进程；资源更新后经 kill 触发 001 重启 |
| IV Actions/Debian | PASS | 不改变构建链；overture fork 仅在另一个仓库维护 |
| V 可追溯 | PASS | 生成配置可 dump；规则数据由 009 产出 |
| VI 资源完整性 | PASS | 自定义在前、内置在后；空资源风险由 007/009 保护 |
| VII 上游最小化 | PASS | 只依赖 overture fork 的配置契约，不把其源码拉入仓库 |

**Post-Design Re-check**: PASS。

## Project Structure

```text
specs/003-dns-diversion-routing/
├── plan.md
├── research.md
├── data-model.md
├── contracts/overture-json.md
├── quickstart.md
├── tasks.md
└── spec.md

src/
├── applet/overture.c       # overture_init / overture_config / overture_load / overture_dump
├── loader/
│   ├── loader.c            # load_diverter：自定义规则写入 + 内置合并；load_host/ttl/reject
│   └── parser.c            # diverter_parser：port / route_cache 校验
include/
├── applet/overture.h
└── constant.h.in           # DIVERTER_PORT/TIMEOUT、ROUTE_CACHE_SIZE/TTL、规则文件名
```

**Structure Decision**: 单文件配置生成器；路由行为不在本仓库实现，`contracts/overture-json.md` 固定双方接口。