# Quickstart: 验证 AdGuardHome 集成

> 用已发布镜像做容器冒烟；不本地编译。

## 1. 首启生成配置与登录

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
rm -rf /tmp/cds05 && mkdir -p /tmp/cds05
docker run -d --name cds05 -v /tmp/cds05:/cleardns --cap-add=NET_BIND_SERVICE \
  -p 15353:53/udp -p 18080:80 $IMG
sleep 8
ls -l /tmp/cds05/adguard/AdGuardHome.yaml
grep -E 'schema_version|upstream_dns|bind_hosts|cache_ttl|edns_client_subnet' /tmp/cds05/adguard/AdGuardHome.yaml
docker logs cds05 2>&1 | grep -iE 'password|weak|AdGuardHome|started' | head -20
```

期望：YAML 存在；`upstream_dns` 为 `127.0.0.1:5353`；`users` 中密码为 `$2...` 哈希；日志出现弱口令警告但不含明文 `cleardens` 密码。

登录验证（HTTP）：

```bash
curl -s -u admin:cleardns -X POST http://127.0.0.1:18080/control/login | head -c 200; echo
curl -s -c /tmp/cds05/cookie -X POST -H 'Content-Type: application/json' \
  -d '{"name":"admin","password":"cleardns"}' http://127.0.0.1:18080/control/login
```

（AGH 1.0 登录接口字段以 `name`/`password` 为准；若返回 200/OK 即成功。）

## 2. 网页端优先 + 强制 upstream

```bash
# 停容器，直接改 YAML 模拟网页端修改
docker rm -f cds05
python3 - <<'PY'
import re,io
p='/tmp/cds05/adguard/AdGuardHome.yaml'
s=open(p,encoding='utf-8').read()
s=re.sub(r'cache_ttl_max:\s*\d+','cache_ttl_max: 1234',s)
s=re.sub(r'(upstream_dns:\s*\n\s*-\s*)\S+', r'\g<1>223.5.5.5', s)
open(p,'w',encoding='utf-8').write(s)
PY
docker run -d --name cds05 -v /tmp/cds05:/cleardns --cap-add=NET_BIND_SERVICE -p 15353:53/udp -p 18080:80 $IMG
sleep 8
grep -E 'cache_ttl_max|upstream_dns' /tmp/cds05/adguard/AdGuardHome.yaml
```

期望：`cache_ttl_max: 1234` 保留；`upstream_dns` 被改回 `127.0.0.1:5353`。

## 3. 凭据不一致告警

把 `users[0].name` 改为 `boss` 后重启，日志应出现「网页端配置优先 / 删除 AdGuardHome.yaml 可重置」类警告，且 YAML 中仍为 `boss`。

## 4. 关闭直通

`/tmp/cds05/cleardns.yml`：

```yaml
port: 15353
adguard: { enable: false }
domestic: { primary: ["https://dns.alidns.com/dns-query"] }
foreign: { primary: ["https://doh.18bit.cn/dns-query"] }
```

（需先删除或备份已有配置，避免与 `adguard.enable` 冲突，无冲突亦可。）重启后：

```bash
docker exec cds05 ps -eo comm | grep -c AdGuardHome   # 期望 0
docker exec cds05 grep bindAddress /etc/cleardns/overture.json   # 期望 ":15353"
curl -s -m 3 http://127.0.0.1:18080/ >/dev/null; echo "http_exit=$?"  # 非 0（未监听）
```

## 5. 非法配置

- `adguard: {username: ""}` → 启动致命退出；
- `adguard: {port: 70000}` → 配置校验阶段致命退出。

## 通过判定

对应 `spec.md` SC-001~SC-005；curl 登录返回需结合 AGH 1.0 API 实际状态码判断，若接口字段有出入以网页可登录为准并更新契约。