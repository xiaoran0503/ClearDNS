# Quickstart: 验证 AGH 补丁与归属地

> 构建必须由 GitHub Actions 完成；本地只做拉取镜像冒烟。若仅验证补丁能否 apply，可在 WSL 零散克隆 AGH 源码执行 `git apply --check`（不编译）。

## 1. 补丁 apply 检查（可选，不编译）

```bash
cd /tmp
rm -rf agh-check && git clone --depth 1 -b v1.0.0-b.2 https://github.com/AdguardTeam/AdGuardHome.git agh-check
cp -r /mnt/e/缓存/ClearDNS/ClearDNS/patches/adguardhome/overlay/. agh-check/
git -C agh-check apply --check /mnt/e/缓存/ClearDNS/ClearDNS/patches/adguardhome/git/*.patch
echo "apply_check=$?"   # 期望 0
```

## 2. 镜像冒烟：xdb 加载与 geo 字段

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
docker run --rm --entrypoint sh $IMG -c 'ls -l /usr/share/ip2region/ && sha256sum /usr/share/ip2region/*.xdb'
rm -rf /tmp/cds06 && mkdir -p /tmp/cds06
docker run -d --name cds06 -v /tmp/cds06:/cleardns --cap-add=NET_BIND_SERVICE -p 18081:80 -p 15353:53/udp $IMG
sleep 8
docker logs cds06 2>&1 | grep -i ipgeo | head
# 登录并触发一次公网查询
curl -s -c /tmp/cds06.cookie -X POST -H 'Content-Type: application/json' \
  -d '{"name":"admin","password":"cleardns"}' http://127.0.0.1:18081/control/login
docker run --rm --network host busybox nslookup baidu.com 127.0.0.1 2>/dev/null || \
  dig @127.0.0.1 -p 15353 baidu.com +short
curl -s -b /tmp/cds06.cookie 'http://127.0.0.1:18081/control/querylog?search=baidu.com&limit=20' \
  | python3 -c "import sys,json;d=json.load(sys.stdin)['data'];print([(a.get('type'),a.get('value'),a.get('geo')) for q in d for a in q.get('answer',[])][:10])"
```

期望：日志出现 xdb 加载记录；`A` 应答带中文 `geo`，非 A/AAAA 无 `geo`；内网地址应答无 `geo`。

## 3. 前端展示

打开 `http://<host>:18081` 登录 → 查询日志 → 应看到归属地列与详情「响应」区归属地；左侧菜单无 Setup Guide 入口。

## 4. 降级测试

```bash
docker exec cds06 sh -c 'mv /usr/share/ip2region /usr/share/ip2region.bak && kill 1'
sleep 6
docker logs cds06 2>&1 | grep -i ipgeo | tail
# 再次查询，/control/querylog 应答中不再出现 geo 键；DNS 解析仍正常
docker exec cds06 mv /usr/share/ip2region.bak /usr/share/ip2region
```

## 5. 缓存失效检查

对比连续两天的 Docker Build 日志中 `IP2REGION_CACHE=` 与 xdb sha256；不同日期应触发 `ip2region` 阶段重建并显示新的 sha256（若上游无变化哈希可相同，但层应重建）。

## 通过判定

对应 `spec.md` SC-001~SC-004；UI 断言以页面可见为准，API 断言以 JSON 键为准。