# Data Model: 上游 DNS 组配置

## Entity: upstream_config（输入，domestic / foreign 各一份）

| 字段 | 类型 | 默认（domestic / foreign） | 约束（来源 002） |
| --- | --- | --- | --- |
| port | uint16 | 4053 / 6053 | `(0, 65535]` |
| timeout | uint8 | 5 | `[0, 60]` 秒 |
| ipv6 | bool | true | bool |
| verify | bool | true | bool |
| parallel | bool | true | bool |
| bootstrap | string[] | 空（默认文件：223.5.5.5 / 8.8.8.8） | string/array/null |
| primary | string[] | 空（默认文件：AliDNS DoH / doh.18bit.cn） | 非空，否则 dnsproxy_load 致命退出 |
| fallback | string[] | 空（默认文件：223.5.5.5,223.6.6.6 / 8.8.8.8,1.1.1.1） | string/array/null |

共享缓存段：

| 字段 | 类型 | 内存默认 | 默认文件 | 约束 |
| --- | --- | --- | --- | --- |
| cache.enable | bool | false | false | bool |
| cache.size | uint32 | 0 | 4194304 | 出现时 `(0, 1073741824]` |
| cache.optimistic | bool | false | true | bool |

## Entity: dnsproxy_config（输出结构，对应一份生成 JSON）

| 字段 | 类型 | 默认 | 生成规则 |
| --- | --- | --- | --- |
| port | uint16 | 4053 / 6053 | → `listen-ports:[port]`；再次校验 `(0,65535]` |
| timeout | uint8 | 5 | `>0` → `timeout:"<N>s"`；`0` 省略 |
| ipv6 | bool | true | `false` → `ipv6-disabled:true` |
| verify | bool | true | `false` → `insecure:true` |
| parallel | bool | true | `true` → `all-servers:true`；`false` 省略 |
| cache | uint32 | 0 | `>0` → `cache:true` + `cache-size:<n>` |
| optimistic | bool | false | `true` → `cache-optimistic:true` |
| bootstrap[] | string[] | 空 | → `bootstrap:[...]` |
| fallback[] | string[] | 空 | → `fallback:[...]` |
| primary[] | string[] | 空 | → `upstream:[...]`；空则 fatal |

## 进程实体

| 名称 | 二进制 | argv | 工作目录 |
| --- | --- | --- | --- |
| Domestic | `dnsproxy` | `--config-path=domestic.json` `[--verbose]` | `/etc/cleardns/` |
| Foreign | `dnsproxy` | `--config-path=foreign.json` `[--verbose]` | `/etc/cleardns/` |

## 耦合关系

- `dnsproxy.port` ↔ `overture.json` 的 `primaryDNS[0].address` / `alternativeDNS[0].address`（见 003 契约）。
- `cache.enable` 与 AdGuardHome 的 `dns.cache_size=4194304` 相互独立；同时开启会产生两级缓存（用户选择，不阻拦）。