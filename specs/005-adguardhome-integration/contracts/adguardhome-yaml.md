# Contract: AdGuardHome 配置与启动契约

## 文件位置

```text
/cleardns/adguard/AdGuardHome.yaml
```

## 首启生成的最小字段（schema 27）

```yaml
schema_version: 27
users:
  - name: admin
    password: "$2a$10$<bcrypt-hash-with-random-salt>"
dns:
  port: 53
  bind_hosts:
    - 0.0.0.0
  upstream_dns_file: ""
  upstream_dns:
    - 127.0.0.1:5353
  bootstrap_dns: [223.5.5.5, 119.29.29.29]
  fallback_dns: [223.5.5.5, 119.29.29.29]
  edns_client_subnet:
    enabled: true
  cache_size: 4194304
  cache_ttl_min: 30
  cache_ttl_max: 300
  cache_optimistic: true
```

（实际以 `adguard_config()` 生成并序列化后的 YAML 为准；键顺序/流式写法可能不同。）

## 已有文件的合并规则

| 字段 | 行为 |
| --- | --- |
| `dns.upstream_dns` | 每次强制覆盖为 `["127.0.0.1:<diverter.port>"]` |
| 其他所有字段 | 保持 YAML 现值（网页端配置优先） |
| `dns` 段缺失 | 自动补建对象后写入 `upstream_dns` |
| `users` 缺失 | 不告警 |
| `users[0].name` 与配置不一致 | LOG_WARN：网页端配置优先，删除 AdGuardHome.yaml 可应用 cleardns.yml 凭据 |
| `users[0].password` bcrypt 校验不通过 | 同上告警 |
| YAML 语法损坏 | `log_fatal` → 启动失败 |

## 启动命令行契约

```text
argv: AdGuardHome --no-check-update --work-dir /cleardns/adguard/ --port <adguard.port> [--verbose]
cwd:  /etc/cleardns/
env:  PATH/HOME/TZ/LANG
```

## 对外服务契约

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| 主 `port`（默认 53） | UDP/TCP | DNS（由 AGH 监听；首次配置的 `dns.port`；网页端可改） |
| `adguard.port`（默认 80） | HTTP | 管理界面与 API（`/control/querylog` 等，见 006） |

## 关闭模式契约

`adguard.enable=false`：无 `AdGuardHome` 进程、不读不写 `/cleardns/adguard/`、`overture.json` 的 `bindAddress` 为 `:<主 port>`。