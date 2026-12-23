# Quickstart: 验证镜像构建与发布

> 禁止本地 `docker build`。仅通过 GitHub Actions 构建并拉取产物冒烟。

## 1. 触发构建

```bash
# 方式 A：手动（可选 tag 作为镜像标签）
gh workflow run "Docker Build" -f tag=test-$(date +%m%d)  # 需要 gh 登录且有仓库权限；也可在网页 Actions 页面点 Run workflow

# 方式 B：push master 非忽略路径
git push origin master

# 方式 C：等待每日 Update Assets 成功后自动 workflow_run
```

## 2. 核对 Actions 运行

在 Actions 页面或 `gh run list --workflow="Docker Build"` 确认：
- 触发源符合预期（push / workflow_run / workflow_dispatch）；
- `Build and push` job success；耗时在 90 分钟内；
- 构建日志中 `IP2REGION_CACHE=<yyyymmdd>` 为当天 UTC 日期，且 `sha256sum` 输出 xdb 哈希。

## 3. 拉取产物与镜像内容

```bash
IMG=docker.1ms.run/xiaoran05032/cleardns:latest
docker pull $IMG
docker run --rm --entrypoint sh $IMG -c '
  cleardns --version;
  dnsproxy --version;
  overture -v 2>&1 | head -2;
  AdGuardHome --version;
  ls -l /assets.tar.xz /usr/share/ip2region/;
  tar tf /assets.tar.xz;
  ls -l /usr/bin/cleardns /usr/bin/dnsproxy /usr/bin/overture /usr/bin/AdGuardHome;
'
docker inspect -f '{{json .Config.Labels}}' $IMG      # 期望含 title/revision/source
docker inspect -f '{{.Config.WorkingDir}} {{json .Config.Entrypoint}}' $IMG   # /cleardns ["cleardns"]
```

## 4. 资产哈希核对

```bash
# 宿主机仓库（Windows 路径经 WSL 挂载）与镜像内对比
sha1sum /mnt/e/缓存/ClearDNS/ClearDNS/assets/{gfwlist,china-ip,chinalist}.txt
docker run --rm --entrypoint sh $IMG -c 'mkdir -p /tmp/a && tar xf /assets.tar.xz -C /tmp/a && sha1sum /tmp/a/*.txt'
```

## 5. 冒烟启动

```bash
docker run -d --name cds08 --cap-add=NET_BIND_SERVICE -p 15353:53/udp -p 18082:80 $IMG
sleep 8 && docker logs cds08 --tail 20 && docker exec cds08 ps -eo comm
```

## 6. 忽略路径行为

向 `master` 提交仅修改 `assets/README.md`（或 `CHANGELOG.md`）的变更并 push，确认 `Docker Build` 无新的 push 触发运行（Actions 页面核对）。

## 通过判定

对应 `spec.md` SC-001~SC-005；版本号是否与 `git describe --tags` 一致需注意 tag 必须在 checkout 前已存在。