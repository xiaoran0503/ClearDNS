# Quickstart: 验证配置加载与校验

> 仅做容器冒烟与（可选）Rust 单测；不在本地编译二进制。

## 0. Rust 转换器单测（有构建环境时）

```bash
cd /mnt/e/缓存/ClearDNS/ClearDNS/src/to-json
cargo test    # 若本机不具备构建环境，跳过，以容器冒烟为准
```

## 1. 首次启动生成默认文件

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
rm -rf /tmp/cds02 && mkdir -p /tmp/cds02
docker run -d --name cds02 -v /tmp/cds02:/cleardns --cap-add=NET_BIND_SERVICE -p 15353:53/udp $IMG
sleep 6
ls -l /tmp/cds02/cleardns.yml
head -40 /tmp/cds02/cleardns.yml   # 期望: port: 53, cache 4194304/optimistic true, cron "0 5 * * *"
docker exec cds02 sh -c 'grep -E "listen-ports|upstream" /etc/cleardns/domestic.json'
```

> 默认配置的 `port: 53` 在容器内生效；端口映射 `-p 15353:53/udp` 仅用于宿主机测试访问。

## 2. 三格式等价

准备 `cfg.yml`、`cfg.toml`、`cfg.json` 表示相同最小配置（仅 `port`、`domestic.primary`、`foreign.primary`），分别挂载启动并 `docker exec` 比较 `domestic.json` 关键字段：

```bash
mkdir -p /tmp/cds02-y /tmp/cds02-t /tmp/cds02-j
cat > /tmp/cds02-y/cleardns.yml <<'EOF'
port: 15353
domestic: { primary: ["https://dns.alidns.com/dns-query"] }
foreign:  { primary: ["https://doh.18bit.cn/dns-query"] }
EOF
# TOML / JSON 同理；分别 docker run -d --name cds02y/-t/-j ... 后
for c in cds02y cds02t cds02j; do docker exec $c sh -c 'grep -E "listen-ports|upstream" /etc/cleardns/domestic.json'; done
```

## 3. 边界与错型（期望启动即退出，退出码 1）

```bash
run_bad() { # $1=描述 $2=YAML内容
  mkdir -p /tmp/cds02-bad && printf '%s\n' "$2" > /tmp/cds02-bad/cleardns.yml
  timeout 8 docker run --rm --entrypoint cleardns -v /tmp/cds02-bad:/cleardns $IMG 2>&1 | head -5
  echo "exit=$?"
}
run_bad port0      'port: 70000'
run_bad timeout61  'domestic: { primary: ["1.1.1.1"], timeout: 61 }'
run_bad cachesize  'cache: { size: 0 }'
run_bad routebig   'diverter: { route_cache: { size: 2000000 } }'
run_bad rejecttype 'reject: ["255"]'
run_bad boolstr    'adguard: { enable: "false" }'
```

每组期望日志包含字段名与范围/类型提示；`exit=1` 可能被 `head` 管道掩盖，可用 `set -o pipefail` 或 `--entrypoint cleardns` 直接运行看 `$?`。

## 4. AGH 关闭时的端口改写

`/tmp/cds02-bad/cleardns.yml` 写入：

```yaml
port: 15353
adguard: { enable: false }
domestic: { primary: ["https://dns.alidns.com/dns-query"] }
foreign: { primary: ["https://doh.18bit.cn/dns-query"] }
```

启动后 `docker exec <name> grep bindAddress /etc/cleardns/overture.json` 期望 `":15353"`，日志含 `diverter port override` 类警告，且无 AdGuardHome 进程。

## 5. 密码脱敏

```yaml
adguard: { password: "S3cret-XYZ" }
```

`--debug` 启动后 `docker logs <name> 2>&1 | grep -c 'S3cret-XYZ'` 必须为 `0`，同时能看到 `*** (len=10)`。

## 通过判定

逐项对应 `spec.md` SC-001~SC-005；发现不一致先记录 `spec` 与实际的差异再决定改文档或改代码。