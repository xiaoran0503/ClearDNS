# Quickstart: 验证 Overture 配置与分流

> 拉取已发布镜像做冒烟，不在本地编译 overture/ClearDNS。

## 前置

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
```

## 1. 生成配置字段检查

准备 `/tmp/cds03/cleardns.yml`：

```yaml
port: 15353
diverter:
  port: 15354
  route_cache: { size: 8192, ttl: 300 }
  chinalist: ["custom.cn"]
hosts: ["1.1.1.1 example.com"]
ttl: ["600 custom.cn"]
reject: [255, 65]
domestic: { port: 14053, primary: ["https://dns.alidns.com/dns-query"], bootstrap: ["223.5.5.5"] }
foreign:  { port: 16053, primary: ["https://doh.18bit.cn/dns-query"], bootstrap: ["8.8.8.8"] }
```

```bash
mkdir -p /tmp/cds03 && (上述 YAML 写入 /tmp/cds03/cleardns.yml)
docker run -d --name cds03 -v /tmp/cds03:/cleardns --cap-add=NET_BIND_SERVICE -p 15353:53/udp -p 15354:15354/udp $IMG
sleep 6
docker exec cds03 cat /etc/cleardns/overture.json | python3 -m json.tool >/dev/null && echo JSON_OK
docker exec cds03 grep -E 'bindAddress|routeCache|rejectQType|hostsFile|domainTTLFile|14053|16053' /etc/cleardns/overture.json
docker exec cds03 head -2 /etc/cleardns/chinalist.txt   # 期望: custom.cn 在第一行
docker exec cds03 cat /etc/cleardns/hosts.txt /etc/cleardns/ttl.txt
```

期望：`bindAddress ":15354"`、`routeCache {size:8192,ttl:300}`、`Domestic` 指向 `127.0.0.1:14053`、`Foreign` 指向 `127.0.0.1:16053`、`hostsFile.hostsFile "hosts.txt"`、`domainTTLFile "ttl.txt"`、`rejectQType [255,65]`。

## 2. 可选键省略检查

用只含 `port` 与必需 primary 的配置启动另一容器，`grep -c 'hostsFile.hostsFile\|domainTTLFile\|rejectQType'` 期望为 `0`，同时 `hostsFile` 仍含 `finder`。

## 3. 分流实测（宿主机有 dig 时）

```bash
dig @127.0.0.1 -p 15354 baidu.com +short +time=5   # 期望返回国内可达 IP（走 Domestic）
dig @127.0.0.1 -p 15354 example.com +short +time=5 # 期望返回国外/双查结果
dig @127.0.0.1 -p 15354 google.com  +short +time=5
docker logs cds03 2>&1 | tail -50                   # 观察 overture 是否有匹配/上游错误
```

（容器内测试可用 `nsenter`/`busybox nslookup` 或从另一容器 `dig`；若镜像内无 dig，从宿主机对映射端口查询。）

## 4. AGH 关闭时直通主端口

配置 `adguard: { enable: false }`、`port: 15353`、`diverter.port: 15354`，启动后核对 `overture.json` 的 `bindAddress` 为 `":15353"`，向宿主机映射的 `15353/udp` 发 `dig` 应直接得到应答。

## 通过判定

对应 `spec.md` SC-001~SC-005；注意 `dig` 超时可能源于容器无法访问外部 DoH 上游，需先确认容器出网正常（`docker exec cds03 ...` 无 curl，可从日志与 `:4053` 本地测试判断）。