# Contract: cleardns.yml 配置 Schema

## 支持格式

| 后缀 | 解析路径 | 备注 |
| --- | --- | --- |
| `*.json` | `cJSON_Parse` | 直接 JSON，错误信息来自 cJSON |
| 其他（`.yml`/`.yaml`/`.toml`/无后缀） | Rust `to_json`（JSON → TOML → YAML 依次尝试）→ `cJSON_Parse` | 转换失败致命退出 |

## 顶层字段

```yaml
port: 53                      # int (0,65535]
cache:
  enable: false               # bool
  size: 4194304               # int (0,1073741824]，出现时校验
  optimistic: true            # bool
domestic:
  port: 4053
  timeout: 5                  # int [0,60]
  ipv6: true
  verify: true
  parallel: true
  bootstrap: ["223.5.5.5"]    # string | string[] | null
  primary: ["https://dns.alidns.com/dns-query"]
  fallback: ["223.5.5.5", "223.6.6.6"]
foreign:
  port: 6053
  timeout: 5
  ipv6: true
  verify: true
  parallel: true
  bootstrap: ["8.8.8.8"]
  primary: ["https://doh.18bit.cn/dns-query"]
  fallback: ["8.8.8.8", "1.1.1.1"]
diverter:
  port: 5353
  route_cache:
    size: 4096                # int [0,1048576]
    ttl: 600                  # int [0,86400]
  gfwlist: []                 # string | string[] | null
  china-ip: []
  chinalist: []
adguard:
  enable: true
  port: 80                    # int (0,65535]
  username: admin             # 非空
  password: cleardns          # 非空；日志脱敏
assets:
  disable: false
  cron: "0 5 * * *"           # 写 crontab 前校验 5 字段
  update:                     # 顺序保持
    gfwlist.txt:
      - "https://raw.githubusercontent.com/xiaoran0503/ClearDNS/master/assets/gfwlist.txt"
    china-ip.txt:
      - "https://raw.githubusercontent.com/xiaoran0503/ClearDNS/master/assets/china-ip.txt"
    chinalist.txt:
      - "https://raw.githubusercontent.com/xiaoran0503/ClearDNS/master/assets/chinalist.txt"
reject: [255, 254, 65]        # number | number[] | null
hosts: []                     # string | string[] | null
ttl: []                       # string | string[] | null
custom: []                    # string | string[] | null
```

## 类型与错误

| 输入 | 结果 |
| --- | --- |
| 根节点不是对象 | `fatal` 退出 1 |
| 对象字段（如 `domestic`）不是对象 | `fatal` 退出 1，日志指明期望 `object` |
| 布尔字段给 `"true"` 字符串 | `fatal` 退出 1 |
| 数字字段给小数/非数字/越界 | `fatal` 退出 1，日志含字段名/范围 |
| 列表字段给数字（非 reject） | `fatal` 退出 1 |
| 未知字段 | 忽略，继续启动 |
| `adguard.enable: false` | `diverter.port := port` 且 LOG_WARN |

## 脱敏契约

debug dump 与 AGH dump 中 `password` 只输出 `*** (len=<原长>)`；stdout/stderr 任何日志不得出现明文。

## 验证入口

`python3` 造配置 → 挂载 `/cleardns/cleardns.yml` → `docker run` 前台运行 5 秒观察退出码与首段日志（见 `quickstart.md`）。