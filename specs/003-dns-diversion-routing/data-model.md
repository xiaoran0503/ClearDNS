# Data Model: 分流器配置

## Entity: diverter_config（输入，来自 002）

| 字段 | 类型 | 默认 | 约束 |
| --- | --- | --- | --- |
| port | uint16 | 5353（AGH 关闭时=主 port） | `(0, 65535]` |
| route_cache.size | uint32 | 4096 | `[0, 1048576]` |
| route_cache.ttl | uint32 | 600 | `[0, 86400]` |
| gfwlist[] | string[] | 空 | 自定义被墙域名/规则 |
| china-ip[] | string[] | 空 | 自定义国内 IP/CIDR |
| chinalist[] | string[] | 空 | 自定义国内域名 |

## Entity: overture_config（输出结构，写入 overture.json）

| 字段 | 类型 | 值/来源 | 校验 |
| --- | --- | --- | --- |
| bindAddress | string | `:<diverter.port>` | port `(0,65535]` |
| onlyPrimaryDNS | bool | false（固定） | — |
| ipv6UseAlternativeDNS | bool | false（固定） | — |
| alternativeDNSConcurrent | bool | true（固定） | — |
| whenPrimaryDNSAnswerNoneUse | string | `"alternativeDNS"`（固定） | — |
| primaryDNS | DNSConfig[] | 唯一 `Domestic` | 地址 `127.0.0.1:<domestic.port>`、protocol=udp、timeout=6、ednsClientSubnet.policy=disable |
| alternativeDNS | DNSConfig[] | 唯一 `Foreign` | 地址 `127.0.0.1:<foreign.port>`，其余同上 |
| ipNetworkFile.primary | string | `china-ip.txt` | 固定 |
| ipNetworkFile.alternative | string | `/dev/null` | 固定 |
| domainFile.primary | string | `chinalist.txt` | 固定 |
| domainFile.alternative | string | `gfwlist.txt` | 固定 |
| domainFile.matcher | string | `suffix-tree` | 固定 |
| routeCache.size | uint32 | route_cache.size | 默认 4096 |
| routeCache.ttl | uint32 | route_cache.ttl | 默认 600 |
| hostsFile.finder | string | `regex-list` | 固定 |
| hostsFile.hostsFile | string? | `hosts.txt` | 仅 hosts 非空时写 |
| domainTTLFile | string? | `ttl.txt` | 仅 ttl 非空时写 |
| rejectQType | number[]? | reject 列表 | 仅非空时写 |

## Entity: 规则文件（WORK_DIR）

| 文件 | 内容来源 | 生成时机 |
| --- | --- | --- |
| `chinalist.txt` | `diverter.chinalist` + `/cleardns/assets/chinalist.txt` | 启动 `load_diverter`；每次资源更新后 |
| `gfwlist.txt` | `diverter.gfwlist` + `/cleardns/assets/gfwlist.txt` | 同上 |
| `china-ip.txt` | `diverter.china-ip` + `/cleardns/assets/china-ip.txt` | 同上 |
| `hosts.txt` | `hosts` 列表，每项一行 | 启动（空则不写） |
| `ttl.txt` | `ttl` 列表，每项一行 | 启动（空则不写） |

## 路由判定（外部契约，overture fork 实现）

| 输入 | 选路 |
| --- | --- |
| `qname` 后缀命中 chinalist | 只查 Domestic |
| `qname` 后缀命中 gfwlist | 只查 Foreign |
| 两表均未命中 | Domestic 与 Foreign 并发；Domestic 应答 IP ∈ `china-ip.txt` 则取 Domestic，否则取 Foreign |
| Domestic 无应答（whenPrimaryDNSAnswerNoneUse） | 回落 Foreign |

## 状态/生命周期

```text
cleardns 启动 → 写规则文件 → 生成 overture.json → fork overture (cwd=WORK_DIR)
[运行中] --资源更新(SIGALRM 流程)--> 重写规则文件 → kill overture → 001 在 ~1s 后重启 overture
[运行中] --overture 崩溃--> 001 在 1–2s 内重启（原进程表槽位）
```