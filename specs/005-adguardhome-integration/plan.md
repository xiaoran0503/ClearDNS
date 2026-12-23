# Implementation Plan: AdGuardHome 集成与配置托管

**Branch**: `005-adguardhome-integration` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Note**: as-built 回填；`tasks.md` 为验收与加固 backlog。

## Summary

`adguard_init` 给出默认值（DNS 端口 53、网页 80、admin/cleardns、上游 `127.0.0.1:5353`）；`load_filter` 在 `enable=true` 时从 `cleardns.yml` 取端口/凭据并令上游等于 `127.0.0.1:<diverter.port>`。`adguard_load` 校验端口与凭据、创建 `/cleardns/adguard/`，首次用内置 JSON 模板生成 `AdGuardHome.yaml`（bcrypt 密码、schema 27），已有则转 JSON 仅替换 `dns.upstream_dns`，最后以 `--no-check-update --work-dir ... --port <web>` 启动受管进程。`enable=false` 时由 002 把 diverter.port 改为主 port 直通。

## Technical Context

**Language/Version**: C（`gnu99`）+ 仓库内 bcrypt 实现 + Rust `to_json`（解析已有 YAML）+ cJSON

**Primary Dependencies**: AdGuardHome `1.0.0-b.2`（容器内 `/usr/bin/AdGuardHome`）、bcrypt、cJSON

**Storage**: `/cleardns/adguard/AdGuardHome.yaml`（用户网页端修改持久化）；`/cleardns/adguard/data/` 等由 AGH 自管

**Testing**: 容器冒烟：首启生成 YAML 字段、默认账号登录 `:80`、改网页端设置重启保留、关闭直通

**Target Platform**: Linux Debian 13 容器

**Project Type**: 配置托管器 + 外部 Web 服务进程

**Performance Goals**: 启动时一次 YAML 读写；bcrypt 仅在首次生成配置时计算一次

**Constraints**: 不改 AdGuardHome 源码（补丁见 006）；不改 AGH 其他配置字段；密码不入日志

**Scale/Scope**: 约 250 行 C；单实例；单管理员用户

## Constitution Check

| 原则 | 结论 | 说明 |
| --- | --- | --- |
| I 配置单向派生 | PASS | 首次生成后以网页端为准，仅强制 `upstream_dns`；生成物不手改原则已在 spec 说明该唯一例外 |
| II 固定链路 | PASS | `upstream_dns` 恒为 `["127.0.0.1:<diverter.port>"]`；关闭时直通主端口 |
| III 进程监督 | PASS | AdGuardHome 最后登记受管；崩溃自动重启 |
| IV Actions/Debian | PASS | AGH 由 008 的 Dockerfile 从源码编译（含 006 补丁） |
| V 可追溯 | PASS | Dockerfile 固定 `ADGUARD=1.0.0-b.2` |
| VI 资源完整性 | N/A | 不涉及分流资源更新 |
| VII 安全边界 | PASS | 默认弱口令告警；bcrypt 随机盐；dump 脱敏 |

**Post-Design Re-check**: PASS。已知限制：已有 YAML 损坏会启动失败（不自动回退）；网页端 `dns.port` 与配置不一致时以网页端为准。

## Project Structure

```text
specs/005-adguardhome-integration/
├── plan.md
├── research.md
├── data-model.md
├── contracts/adguardhome-yaml.md
├── quickstart.md
├── tasks.md
└── spec.md

src/
├── applet/adguard.c     # adguard_init / adguard_config / adguard_load
├── bcrypt/              # 内置 bcrypt 哈希与校验
├── common/json.c        # JSON 字段读取/创建/替换
├── loader/loader.c      # load_filter
└── loader/parser.c      # adguard_parser
include/applet/adguard.h
include/constant.h.in    # ADGUARD_PORT / 默认用户名密码 / ADGUARD_DIR
```

**Structure Decision**: 单文件配置托管；不封装 AGH HTTP API，网页端写入直接落 YAML，`cleardns` 只在启动时读取合并。