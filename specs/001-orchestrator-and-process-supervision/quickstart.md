# Quickstart: 验证编排器与进程监督

> 约束：本地不编译、不构建镜像。以下均在 WSL 中通过 `wslc-mirror` 从 `docker.1ms.run` 拉取已发布镜像做冒烟；或由 GitHub Actions 构建后拉取。

## 前置

- WSL Ubuntu 环境已配置 `wslc` / `wslc-mirror`（见 `HANDOVER.md`）
- 镜像：`docker.1ms.run/xiaoran05032/cleardns:latest`
- 一个可写目录挂载到 `/cleardns`（首次启动会自动生成默认配置）

## 1. CLI 契约

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
docker run --rm --entrypoint cleardns $IMG --version    # 期望: ClearDNS version <ver>，退出码 0
docker run --rm --entrypoint cleardns $IMG --help       # 期望: 用法帮助，退出码 0
docker run --rm --entrypoint cleardns $IMG --config      # 期望: 缺值报错，退出码 1；echo $? 为 1
```

## 2. 正常启动与五进程

```bash
docker run -d --name cds --cap-add=NET_BIND_SERVICE -p 5353:53/udp -p 5353:53/tcp -p 8080:80 $IMG
docker logs cds | grep -E 'ClearDNS server start|started|PID'
docker exec cds ps -eo pid,comm   # 期望: cleardns, dnsproxy x2, overture, crond, AdGuardHome
```

## 3. 自愈：杀子进程

```bash
PID=$(docker exec cds pgrep -x overture | head -1)
docker exec cds kill -9 $PID
sleep 3
docker logs cds --tail 30   # 期望: 退出原因、ghost/restarted 相关日志、新 PID 且与旧 PID 不同
docker exec cds pgrep -x overture   # 期望: 非空
docker exec cds pgrep -x cleardns   # 期望: 与之前相同（编排器未重启）
```

## 4. 优雅退出

```bash
docker stop -t 20 cds   # 期望: 容器在数秒内退出
docker inspect -f '{{.State.ExitCode}}' cds   # 期望: 0
docker logs cds --tail 20 | grep -E 'Catch signal|ClearDNS exit'
```

## 5. 通过判定

- 第 1–4 节断言全部满足 `spec.md` 的 SC-001~SC-005；
- 任何一步失败：记录容器日志与该步命令输出，按 `contracts/cli.md` 对照行为，不修改镜像内文件。