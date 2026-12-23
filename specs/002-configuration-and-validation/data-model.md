# Data Model: 配置加载、默认值与校验

## Entity: cleardns_config（顶层）

| 字段 | 类型 | 内存默认 | 生成默认文件值 | 约束 |
| --- | --- | --- | --- | --- |
| port | uint16 | 53 | 53 | `(0, 65535]` |
| cache | cache_config | 见下 | 见下 | object |
| domestic | upstream_config | 见下 | 见下 | object |
| foreign | upstream_config | 见下 | 见下 | object |
| diverter | diverter_config | 见下 | 见下 | object |
| adguard | adguard_config | 见下 | 见下 | object |
| assets | assets_config | 见下 | 见下 | object |
| reject | uint16[] | 空 | 空 | 每项 JSON number；也接受单数字 |
| hosts | string[] | 空 | 空 | string 或 string[] 或 null |
| ttl | string[] | 空 | 空 | 同上 |
| custom | string[] | 空 | 空 | 同上，按顺序在子进程启动前执行 |

## Entity: cache_config

| 字段 | 类型 | 内存默认 | 默认文件 | 约束 |
| --- | --- | --- | --- | --- |
| enable | bool | false | false | 必须 bool |
| size | uint32 | 0 | 4194304 | 出现时 `(0, 1073741824]` |
| optimistic | bool | false | true | 必须 bool |

## Entity: upstream_config（domestic / foreign 各一份）

| 字段 | 类型 | 内存默认 | 默认文件（domestic / foreign） | 约束 |
| --- | --- | --- | --- | --- |
| port | uint16 | 4053 / 6053 | 同 | `(0, 65535]` |
| timeout | uint8 | 5 | 5 | `[0, 60]` |
| ipv6 | bool | true | true | bool |
| verify | bool | true | true | bool |
| parallel | bool | true | true | bool |
| bootstrap | string[] | 空 | `[223.5.5.5]` / `[8.8.8.8]` | string/array/null |
| primary | string[] | 空 | `[https://dns.alidns.com/dns-query]` / `[https://doh.18bit.cn/dns-query]` | 非空（004 校验） |
| fallback | string[] | 空 | `[223.5.5.5,223.6.6.6]` / `[8.8.8.8,1.1.1.1]` | string/array/null |

## Entity: diverter_config

| 字段 | 类型 | 内存默认 | 默认文件 | 约束 |
| --- | --- | --- | --- | --- |
| port | uint16 | 5353 | 5353 | `(0, 65535]`；AGH 关闭时被覆盖为主 port |
| route_cache.size | uint32 | 4096 | 4096 | `[0, 1048576]` |
| route_cache.ttl | uint32 | 600 | 600 | `[0, 86400]` |
| gfwlist | string[] | 空 | 空 | string/array/null |
| china-ip | string[] | 空 | 空 | string/array/null |
| chinalist | string[] | 空 | 空 | string/array/null |

## Entity: adguard_config

| 字段 | 类型 | 内存/默认文件 | 约束 |
| --- | --- | --- | --- |
| enable | bool | true | bool；false 触发 diverter.port 覆盖并警告 |
| port | uint16 | 80 | `(0, 65535]` |
| username | string | `admin` | 非空（005 校验） |
| password | string | `cleardns` | 非空；dump 脱敏为 `*** (len=N)` |

## Entity: assets_config

| 字段 | 类型 | 默认 | 约束 |
| --- | --- | --- | --- |
| disable | bool | false | bool |
| cron | string | `0 5 * * *` | 加载本段时不做校验；007 写 crontab 前校验 5 字段白名单 |
| update | map<string, string[]> | 默认文件含三条 URL | 每个 value 接受 string / string[] / null；保持配置顺序 |

## 状态转换（加载流程）

```text
config_init(默认)
  → 文件不存在? load_default_config(写 YAML 或转 JSON)
  → 解析为 JSON（.json 直接 cJSON；否则 to_json）
  → config_parser(cJSON) 覆盖字段/校验类型与范围
  → config_dump(脱敏)
  → load_domestic / load_foreign / load_diverter / load_filter / load_assets
  → (若 !adguard.enable) diverter.port = port 且 warn
```

## 校验错误规则

- 所有错误路径最终 `log_fatal("...", field...)` → `exit(1)`。
- 数字字符串必须完整匹配十进制整数（`json_int_value`），溢出或非法字符报错。
- 列表 `null` 归一为空数组，不报错；标量/对象 mix 报错。
- 未知键不报错。