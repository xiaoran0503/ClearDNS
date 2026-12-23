# Data Model: AdGuardHome 配置托管

## Entity: adguard_config（输入，来自 002）

| 字段 | 类型 | 内存/默认文件 | 约束 |
| --- | --- | --- | --- |
| enable | bool | true | false 时跳过 AGH，diverter.port=主 port |
| port | uint16 | 80 | `(0,65535]`，传给 `--port` 作为网页端口 |
| username | string | `admin` | 非空 |
| password | string | `cleardns` | 非空；明文只用于首次生成 bcrypt；默认值触发告警 |

## Entity: adguard_filter（内部运行结构）

| 字段 | 来源 | 说明 |
| --- | --- | --- |
| dns_port | 主 `port` | 仅用于首次生成 YAML 的 `dns.port` |
| web_port | `adguard.port` | 进程 `--port` |
| username/password | `adguard.*` | 首次生成 + 一致性校验 |
| upstream | `127.0.0.1:<diverter.port>` | 每次强制写入 `dns.upstream_dns` |

## Entity: AdGuardHome.yaml（生成/合并产物）

| 路径 | 首启值 | 已有文件时 |
| --- | --- | --- |
| schema_version | 27 | 保留原值 |
| users[0].name | `adguard.username` | 保留原值，不一致告警 |
| users[0].password | bcrypt(明文) | 保留原值，不匹配告警 |
| dns.port | 主 `port` | 保留原值 |
| dns.bind_hosts | `["0.0.0.0"]` | 保留原值 |
| dns.upstream_dns | `["127.0.0.1:<diverter.port>"]` | **强制替换** |
| dns.upstream_dns_file | `""` | 保留原值 |
| dns.bootstrap_dns | `["223.5.5.5","119.29.29.29"]` | 保留原值 |
| dns.fallback_dns | `["223.5.5.5","119.29.29.29"]` | 保留原值 |
| dns.edns_client_subnet.enabled | true | 保留原值 |
| dns.cache_size | 4194304 | 保留原值 |
| dns.cache_ttl_min / max | 30 / 300 | 保留原值 |
| dns.cache_optimistic | true | 保留原值 |
| filtering/querylog/data 等 | 未显式写，由 AGH 迁移/补全并落盘 | 保留原值 |

文件路径：`/cleardns/adguard/AdGuardHome.yaml`（目录不存在自动创建）。

## 进程实体

| 名称 | 二进制 | argv | 工作目录 |
| --- | --- | --- | --- |
| AdGuardHome | `AdGuardHome` | `--no-check-update --work-dir /cleardns/adguard/ --port <web_port> [--verbose]` | `/etc/cleardns/` |

## 状态转换

```text
[enable=false] → 不创建目录/不读写 YAML/不登记进程；diverter.port := 主 port
[enable=true]
  ├─ 无 AdGuardHome.yaml → 生成默认 YAML（schema 27 + bcrypt）→ 写回
  └─ 有 AdGuardHome.yaml → YAML→JSON → 校验 users（只告警）→ upstream_dns 强制替换 → 写回
  → 校验端口/凭据 → fork AdGuardHome → 运行中（崩溃由 001 重启；每次重启重新执行上述加载）
```