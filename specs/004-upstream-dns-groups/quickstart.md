# Quickstart: 验证 dnsproxy 两组配置

> 使用已发布镜像在 WSL 中拉取冒烟。

## 1. 默认配置字段

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
rm -rf /tmp/cds04 && mkdir -p /tmp/cds04
docker run -d --name cds04 -v /tmp/cds04:/cleardns --cap-add=NET_BIND_SERVICE -p 14053:4053/udp -p 16053:6053/udp $IMG
sleep 6
docker exec cds04 sh -c 'cat /etc/cleardns/domestic.json; echo; cat /etc/cleardns/foreign.json'
docker exec cds04 sh -c 'cat /etc/cleardns/overture.json' | grep -E '127\.0\.0\.1:(4053|6053)'
```

期望：`listen-ports` 为 `[4053]`/`[6053]`；`timeout:"5s"`；`all-servers:true`；无 `cache*` 键；overture 双组地址与之一致。

## 2. 开关矩阵

写 `/tmp/cds04/cleardns.yml` 覆盖（每次改完 `docker restart cds04` 并再 `exec cat`）：

```yaml
port: 15353
adguard: { enable: false }
domestic:
  port: 4053
  timeout: 0
  parallel: false
  verify: false
  ipv6: false
  primary: ["https://dns.alidns.com/dns-query"]
  bootstrap: ["223.5.5.5"]
  fallback: ["223.5.5.5", "223.6.6.6"]
foreign:
  port: 6053
  timeout: 10
  primary: ["https://doh.18bit.cn/dns-query"]
cache:
  enable: true
  size: 4194304
  optimistic: true
```

期望：
- domestic.json：无 `timeout`、无 `all-servers`、有 `"insecure": true` 与 `"ipv6-disabled": true`、有 `"cache": true`, `"cache-size": 4194304`, `"cache-optimistic": true`
- foreign.json：`"timeout": "10s"`、`"all-servers": true`、同样缓存三键

再测 `cache: {enable: false}` 时期望两份均无缓存键。

## 3. 端口直测

```bash
# 宿主机有 dig 时
dig @127.0.0.1 -p 14053 baidu.com +short +time=5   # domestic proxy 直连
dig @127.0.0.1 -p 16053 example.com +short +time=5  # foreign proxy 直连
```

## 4. 非法配置

- `domestic.primary: []` → 启动日志 `Domestic without primary dns server`，退出码非 0；
- `domestic.port: 70000` → 配置校验阶段致命退出。

## 通过判定

对应 `spec.md` SC-001~SC-004；若 `dig` 超时先确认容器出网与上游可达（可换 `primary: ["223.5.5.5"]` 排除 DoH 因素）。