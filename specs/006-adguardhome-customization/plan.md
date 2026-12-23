# Implementation Plan: AdGuardHome 定制补丁与查询日志归属地

**Branch**: `006-adguardhome-customization` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

仓库在 `patches/adguardhome/` 维护对上游 v1.0.0-b.2 的最小定制：`overlay/internal/ipgeo/` 自带 ip2region xdb 读取器（不污染 go.mod），`overlay/client_v2/.../GeoCell.tsx` 为前端新增归属地单元格，三份 `git/*.patch` 分别隐藏 Setup Guide 菜单、在查询日志 JSON 的 A/AAAA 应答增加 `geo` 字段、在查询日志表格/详情/中英文文案中展示。Dockerfile 在 `adguard-src` 阶段叠加 overlay 后 `git apply` 全部补丁；`ip2region` 阶段以下载 xdb 到 `/usr/share/ip2region/`，`IP2REGION_CACHE` 作为层失效键。

## Technical Context

**Language/Version**: Go（AdGuardHome 1.0.0-b.2 内置 Go 版本）+ TypeScript/React（`client_v2`）+ Bash/Dockerfile

**Primary Dependencies**: ip2region xdb 解析代码（vendored 在 `overlay/internal/ipgeo/xdb/`，带 LICENSE）、AGH 前端构建链（Node 26.13.0）

**Storage**: `/usr/share/ip2region/ip2region_v4.xdb`、`ip2region_v6.xdb`（只读）；运行期 `sync.Map` 内存缓存（不落盘）

**Testing**: 构建期 `git apply` 必须成功；AGH 构建时随包运行 `internal/ipgeo` 的 `format_test.go`；容器冒烟查 `/control/querylog` 的 `geo` 字段与 UI 显示

**Target Platform**: Linux Debian 13 容器；AGH 1.0.0-b.2

**Project Type**: 上游源码补丁集 + 前端组件 + 构建阶段

**Performance Goals**: 归属地查询内存缓存命中 O(1)；首次查 xdb 微秒级（进程内）

**Constraints**: 不修改 AGH `go.mod`；不引入新 Go 依赖；不改动 AGH 其他业务逻辑；补丁需在 AGH 升级时重制

**Scale/Scope**: overlay 约 500 行 Go + 1 个 TSX 组件；3 个 patch（合计约 400 行 diff）

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | PASS | ipgeo 只读 xdb 与查询日志展示，不改 YAML/生成物 |
| II 固定链路 | PASS | 归属地仅展示层，不参与解析选路 |
| III 进程监督 | PASS | AGH 仍由 001 守护；xdb 缺失不阻断启动 |
| IV Actions/Debian | PASS | 全部在 Dockerfile 构建；补丁于构建期 `git apply` |
| V 可追溯/缓存失效 | PASS | `IP2REGION_CACHE` 构建参数作为 xdb 层失效键；`IP2REGION_V4/V6` 可覆盖 URL |
| VI 资源完整性 | N/A | 不涉及分流资源 |
| VII 上游最小化 | PASS | 定制全部位于 `patches/adguardhome/`；overlay 新文件 + 最小 patch；LICENSE 保留 |

**Post-Design Re-check**: PASS。已知：`patches/adguardhome/README.md` 版本字样滞后（0.107.79 vs 1.0.0-b.2）；AGH beta 升级需重制 patch。

## Project Structure

```text
specs/006-adguardhome-customization/
├── plan.md
├── research.md
├── data-model.md
├── contracts/querylog-geo-api.md
├── quickstart.md
├── tasks.md
└── spec.md

patches/adguardhome/
├── README.md                            # 补丁布局与刷新步骤（版本字样滞后）
├── git/
│   ├── 0001-header-hide-nav.patch       # 隐藏 client_v2 Setup Guide 菜单
│   ├── 0002-querylog-json-geo.patch     # querylog JSON answer[].geo
│   └── 0003-querylog-ui-geo.patch       # UI 表格列/详情/文案
└── overlay/
    ├── internal/ipgeo/
    │   ├── ipgeo.go                     # 加载/私有地址跳过/缓存/Lookup
    │   ├── format.go                    # 区划→中文短标签
    │   ├── format_test.go               # 格式化单测（AGH 构建时运行）
    │   └── xdb/                         # vendored ip2region 读取器 + LICENSE.md
    └── client_v2/src/
        ├── common/helpers.tsx           # geo 格式化/显示辅助（按 patch 实际文件）
        └── components/QueryLog/
            └── blocks/LogTable/blocks/GeoCell.tsx
Dockerfile                               # adguard-src / adguard-web / adguard / ip2region 阶段
```

**Structure Decision**: 定制严格限制在 `patches/adguardhome/`；不把 AGH 源码树入库，不修改上游仓库。