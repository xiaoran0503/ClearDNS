# Implementation Plan: 配置加载、默认值与校验

**Branch**: `002-configuration-and-validation` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

配置链路由两部分组成：Rust `to_json` 将 YAML/TOML/JSON 统一转为 JSON 字符串，C 侧 cJSON 解析为 `cleardns_config` 结构；缺失文件时 `load_default_config` 用内置默认 YAML（必要时转 JSON）创建；各字段经 `parser.c` 的范围与类型校验后由 `loader.c` 映射到 domestic/foreign/diverter/adguard/assets 子结构，`config_dump` 在调试级别脱敏输出。

## Technical Context

**Language/Version**: C（`gnu99`）+ Rust 2021（`src/to-json` 静态库）

**Primary Dependencies**: cJSON（仓库内 `src/cjson`）、serde/serde_json/toml/serde_yaml（`to-json` crate）、glibc

**Storage**: `EXPOSE_DIR/cleardns.yml`（可被 `--config` 覆盖），首次启动自动创建

**Testing**: `cargo test`（`src/to-json`，需构建环境）；容器冒烟挂载边界配置检查退出码与日志

**Target Platform**: Linux Debian 13 容器（与 008 一致）

**Project Type**: 配置解析库（C + Rust FFI）

**Performance Goals**: 启动时一次解析；配置规模百行级，耗时可忽略

**Constraints**: 不新增配置字段；保持向后兼容（未知字段忽略、缺省用内存默认值）；密码不得出现在日志

**Scale/Scope**: 顶层 9 个配置段 + 4 个子结构；约 700 行 C 解析/装载/默认 + 200 行 Rust

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | PASS | 配置文件只读（缺失时仅创建默认），不向用户配置回写 |
| II 固定链路 | PASS | `adguard.enable=false` 时端口改写由 `loader.c` 保证链路 |
| III 进程监督 | N/A | 解析失败在启动阶段 `exit(1)`，不进入守护循环 |
| IV Actions/Debian | PASS | 构建方式不变 |
| V 可追溯 | PASS | 版本与配置 dump 关联 |
| VI 资源完整性 | PASS | `assets.update` 空列表语义已在 007 规格记录 |
| VII 安全边界 | PASS | 显式范围校验；dump 与日志脱敏密码；配置视为信任边界 |

**Post-Design Re-check**: PASS。文档漂移（README 样例 `assets.cron 0 4`、`hosts` 引号）已记录在 spec Assumptions，不在代码修复。

## Project Structure

```text
specs/002-configuration-and-validation/
├── plan.md
├── research.md
├── data-model.md
├── contracts/config-schema.md
├── quickstart.md
├── tasks.md
└── spec.md

src/
├── loader/
│   ├── config.c      # 内存默认值、dump（脱敏）、释放
│   ├── parser.c      # 字段解析与范围校验（json_* 助手）
│   ├── default.c     # 首次启动默认 YAML 生成、JSON 后缀转换
│   └── loader.c      # 装配 domestic/foreign/diverter/adguard/assets
├── to-json/          # Rust: YAML/TOML/JSON → JSON
│   ├── src/parser.rs
│   └── src/ffi.rs
└── common/
    └── json.c        # cJSON 类型检查、数字/字符串/列表读取、范围检查
include/loader/config.h
```

**Structure Decision**: 保持现有单 crate + 单 C 模块划分；不拆分新库、不引入新格式解析器。