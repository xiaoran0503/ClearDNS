# Contract: domestic.json / foreign.json

## 生成路径

- `/etc/cleardns/domestic.json`
- `/etc/cleardns/foreign.json`

## 示例（默认文件生成配置 → 当前输出）

```json
{
  "listen-ports": [4053],
  "upstream": ["https://dns.alidns.com/dns-query"],
  "bootstrap": ["223.5.5.5"],
  "fallback": ["223.5.5.5", "223.6.6.6"],
  "timeout": "5s",
  "all-servers": true
}
```

foreign 仅端口 6053、上游列表不同。当配置启用 dnsproxy 缓存时追加：

```json
{ "cache": true, "cache-size": 4194304, "cache-optimistic": true }
```

## 键出现规则

| 配置 | JSON 键 |
| --- | --- |
| `parallel: true` | 写 `"all-servers": true`；`false` 不写 |
| `verify: false` | 写 `"insecure": true`；`true` 不写 |
| `ipv6: false` | 写 `"ipv6-disabled": true`；`true` 不写 |
| `timeout: 0` | 不写 `timeout`；`>0` 写 `"<N>s"` |
| `cache.enable: false` | 不写 `cache`/`cache-size`/`cache-optimistic` |
| `cache.enable: true` 且 `cache.size>0` | 写 `cache:true` 与 `cache-size`；`optimistic:true` 再写 `cache-optimistic:true` |
| `cache.enable: true` 且未配置 `cache.size`（size=0） | 三项均不写（现有行为） |
| `primary` 空数组 | 启动致命退出：`<Domestic|Foreign> without primary dns server` |
| `port` 越界 | 启动致命退出 |

## 进程命令行契约

```text
工作目录: /etc/cleardns/
argv:     dnsproxy --config-path=domestic.json [--verbose]
          dnsproxy --config-path=foreign.json  [--verbose]
环境:     PATH/HOME/TZ/LANG
```

## 上游字符串格式（透传）

- 明文：`223.5.5.5`
- DoH：`https://dns.alidns.com/dns-query`
- DoT：`tls://dns.alidns.com`
- DoQ：`quic://dns.adguard-dns.com`
- DNSCrypt：`sdns://...`

ClearDNS 不校验协议字符串，由 dnsproxy 启动时报错（进入 001 的重启循环）。