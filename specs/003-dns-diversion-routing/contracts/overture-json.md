# Contract: overture.json 与规则文件

## 生成文件路径

- `/etc/cleardns/overture.json`
- `/etc/cleardns/chinalist.txt`、`gfwlist.txt`、`china-ip.txt`（必有，可能为空）
- `/etc/cleardns/hosts.txt`、`ttl.txt`（仅对应列表非空）

## overture.json 完整字段契约（默认配置示例）

```json
{
  "bindAddress": ":5353",
  "onlyPrimaryDNS": false,
  "ipv6UseAlternativeDNS": false,
  "alternativeDNSConcurrent": true,
  "whenPrimaryDNSAnswerNoneUse": "alternativeDNS",
  "primaryDNS": [
    {
      "name": "Domestic",
      "address": "127.0.0.1:4053",
      "protocol": "udp",
      "timeout": 6,
      "ednsClientSubnet": { "policy": "disable" }
    }
  ],
  "alternativeDNS": [
    {
      "name": "Foreign",
      "address": "127.0.0.1:6053",
      "protocol": "udp",
      "timeout": 6,
      "ednsClientSubnet": { "policy": "disable" }
    }
  ],
  "ipNetworkFile": { "primary": "china-ip.txt", "alternative": "/dev/null" },
  "domainFile": {
    "primary": "chinalist.txt",
    "alternative": "gfwlist.txt",
    "matcher": "suffix-tree"
  },
  "routeCache": { "size": 4096, "ttl": 600 },
  "hostsFile": { "finder": "regex-list" }
}
```

可选键（仅非空时出现）：

```json
{ "hostsFile": { "finder": "regex-list", "hostsFile": "hosts.txt" },
  "domainTTLFile": "ttl.txt",
  "rejectQType": [255, 254] }
```

## 字段来源

| JSON 路径 | 输入 | 备注 |
| --- | --- | --- |
| `bindAddress` | `diverter.port` | `adguard.enable=false` 时该值等于主 `port` |
| `primaryDNS[0].address` | `domestic.port` | 必须与 004 生成的 domestic.json `listen-ports[0]` 相同 |
| `alternativeDNS[0].address` | `foreign.port` | 必须与 004 生成的 foreign.json `listen-ports[0]` 相同 |
| `routeCache` | `diverter.route_cache` | 0 也原样写出 |
| `rejectQType` | `reject` | 数字数组 |
| `hostsFile.hostsFile` | `hosts` 非空 | 同时写 `hosts.txt` |
| `domainTTLFile` | `ttl` 非空 | 同时写 `ttl.txt` |

## 进程命令行契约

```text
工作目录: /etc/cleardns/
argv:     overture -c overture.json [-v]
环境:     PATH/HOME/TZ/LANG（最小集）
```

## 变更规则

- 新增/重命名字段必须同时更新本契约、`spec.md`、`src/applet/overture.c` 与 overture fork 兼容性说明；
- 不允许在镜像/运行时手改 `overture.json`，它每次启动都被重写。