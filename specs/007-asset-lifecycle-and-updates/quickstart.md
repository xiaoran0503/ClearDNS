# Quickstart: 验证资源加载、更新与 crontab

> 用已发布镜像做容器冒烟；不本地构建镜像。Rust 单测仅在具备构建环境时运行（部分用例依赖公网）。

## 1. 首启解压与合并

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
rm -rf /tmp/cds07 && mkdir -p /tmp/cds07
cat > /tmp/cds07/cleardns.yml <<'EOF'
port: 15353
diverter:
  chinalist: ["custom.local"]
adguard: { enable: false }
domestic: { primary: ["https://dns.alidns.com/dns-query"] }
foreign: { primary: ["https://doh.18bit.cn/dns-query"] }
assets:
  cron: "0 5 * * *"
  update:
    chinalist.txt: ["/cleardns/assets/chinalist.txt"]
EOF
docker run -d --name cds07 -v /tmp/cds07:/cleardns --cap-add=NET_BIND_SERVICE -p 15353:53/udp $IMG
sleep 12
docker exec cds07 sh -c 'wc -l /cleardns/assets/*.txt /etc/cleardns/*.txt'
docker exec cds07 head -1 /etc/cleardns/chinalist.txt   # 期望 custom.local
docker exec cds07 cat /var/spool/cron/crontabs/root; docker exec cds07 stat -c '%a %U:%G' /var/spool/cron/crontabs/root
```

期望：`/cleardns/assets/` 三文件存在；`/etc/cleardns/chinalist.txt` 首行自定义、行数 = 1 + 资源行数；crontab 权限 `600 root:root`，内容以 `0 5 * * *` 开头。

## 2. 更新成功/失败（本地来源最稳）

```bash
# 成功：准备一个本地源文件，触发 SIGALRM 手动更新
docker exec cds07 sh -c 'printf "  a.example \n\n b.example \n a.example\n" > /cleardns/assets/src.txt'
# 在 cleardns.yml 的 assets.update 增加 gfwlist.txt: ["/cleardns/assets/src.txt"] 后重启容器
docker restart cds07 && sleep 12
docker exec cds07 sh -c 'cat /cleardns/assets/gfwlist.txt; echo ---; grep -n "a.example" /etc/cleardns/gfwlist.txt | head -3'
```

期望 `gfwlist.txt` 含 `a.example`、`b.example` 各一行（保序去重）；`/etc/cleardns/gfwlist.txt` 尾部含相同内容。

```bash
# 失败：新增一个不存在的来源，旧文件保持不变
# gfwlist.txt: ["/cleardns/assets/src.txt", "/cleardns/assets/no-such-file.txt"]
docker restart cds07 && sleep 12
docker exec cds07 cat /cleardns/assets/gfwlist.txt    # 仍为上次内容；日志含 update failed
docker logs cds07 2>&1 | grep -iE 'update|sources' | tail -20
```

## 3. cron 定时触发

把 `assets.cron` 改为下一分钟（如 `* * * * *`），重启后在整分钟边界等待 1–2 分钟，观察：

```bash
docker logs cds07 --tail 50 | grep -iE 'Start updating|Assets update|restart'
docker exec cds07 pgrep -x overture   # PID 应发生变化（被 kill 后由 001 重启）
```

## 4. 非法 cron 与 disable

- `assets.cron: "0 4 * *"` 或 `"0 4 * * * ; id"` → 启动退出码 1，日志提示 cron 表达式非法，crontab 文件不生成。
- `assets: {disable: true}` → 无 crond 进程、`/cleardns/assets` 若原不存在则不创建、无 `Start updating` 日志。

## 5. rust 单测（可选）

```bash
cd /mnt/e/缓存/ClearDNS/ClearDNS/src/assets && cargo test   # 需构建环境与公网；跳过不影响冒烟结论
```

## 通过判定

对应 `spec.md` SC-001~SC-006；若首启更新因默认 GitHub URL 不可达而失败，用本地来源（第 2 节）验证更新器本身，并记录网络前提。