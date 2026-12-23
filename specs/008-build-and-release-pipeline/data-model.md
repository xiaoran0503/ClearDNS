# Data Model: 构建矩阵与镜像产物

## Entity: 版本矩阵（Dockerfile）

| 组件 | 变量/位置 | 当前值 | 来源/构建方式 |
| --- | --- | --- | --- |
| 基础镜像 | `ARG DEBIAN` | `13.7-slim` | Debian 官方 |
| Node 构建镜像 | `ARG NODE` | `26.13.0-trixie` | 官方 node 镜像 |
| Rust 构建镜像 | `ARG RUST` | `1.99.1-trixie` | 官方 rust 镜像 |
| Go 构建镜像 | `ARG GOLANG` | `1.27.4-trixie` | 官方 golang 镜像 |
| dnsproxy | `ENV DNSPROXY` | `0.86.0` | `AdguardTeam/dnsproxy` 源码 tag |
| overture | `ENV OVERTURE` | `2.6.2` | `xiaoran0503/overture` 源码 tag（fork） |
| AdGuardHome | `ENV ADGUARD` | `1.0.0-b.2` | `AdguardTeam/AdGuardHome` 源码 tag（含 006 补丁） |
| cmake | pip 约束 | `>=4.2,<5` | Debian cleardns 阶段 `pip install --break-system-packages` |
| ip2region xdb | 构建期下载 | v4/v6 | `IP2REGION_V4`/`IP2REGION_V6` URL，`IP2REGION_CACHE` 失效键 |

## Entity: 构建阶段（Dockerfile 多阶段，逻辑顺序）

| 阶段 | 基础 | 产物 |
| --- | --- | --- |
| dnsproxy | Go 镜像 | `/tmp/dnsproxy`（CGO 关闭，注入版本） |
| overture | Go 镜像 | `/tmp/overture`（注入 `v<version>`） |
| adguard-src | Debian + git | 叠加 overlay + `git apply` 后的 AGH 源码 |
| adguard-web | Node | 前端静态构建产物 `/tmp/static` |
| adguard | Go 镜像 | `/tmp/AdGuardHome` |
| rust-mods | Rust 镜像 | `libassets.a`、`libto_json.a` → `/tmp/` |
| cleardns | Debian + gcc/cmake | `/cleardns/bin/cleardns`（strip） |
| ip2region | Debian + wget | `/usr/share/ip2region/ip2region_v{4,6}.xdb` |
| assets | Debian + xz-utils | `/tmp/assets.tar.xz` |
| release | Debian + upx | `/release/usr/bin/{4 binaries}`、`/release/assets.tar.xz` |
| 最终镜像 | `debian:13.7-slim` | 运行时根文件系统 |

## Entity: 最终镜像布局

| 路径 | 说明 |
| --- | --- |
| `/usr/bin/cleardns` | 入口二进制（动态链接 glibc） |
| `/usr/bin/{dnsproxy,overture,AdGuardHome}` | 子组件（UPX 压缩后） |
| `/assets.tar.xz` | 三份分流表（`gfwlist.txt`、`china-ip.txt`、`chinalist.txt`） |
| `/usr/share/ip2region/ip2region_v4.xdb`、`ip2region_v6.xdb` | 归属地库（只读） |
| `/usr/sbin/crond` | Debian `cron` 提供 `/usr/sbin/cron`，镜像创建 `crond` 软链供 001 启动 |
| `/cleardns/` | `WORKDIR`（挂载点：配置、AGH 数据、assets） |
| `ENTRYPOINT ["cleardns"]` | 容器主进程 |
| OCI Labels | `title=ClearDNS`、`revision=<BUILD_REVISION>`、`source=https://github.com/xiaoran0503/ClearDNS` |

## Entity: 构建参数与标签（CI）

| 项 | 值/规则 |
| --- | --- |
| `GH_MIRROR` | 默认空（直连官方源）；可覆盖 GitHub 下载前缀 |
| `GOPROXY` | `https://proxy.golang.org,direct` |
| `IP2REGION_CACHE` | `date -u +%Y%m%d` |
| `BUILD_REVISION` | `${{ github.sha }}` |
| 镜像名 | `xiaoran05032/cleardns` |
| 标签 | `latest` + `workflow_dispatch` 输入 tag（如有） |
| 缓存 | `cache-from: type=gha` / `cache-to: type=gha,mode=max` |

## 状态转换（一次发布）

```text
[push assets/** / docs] ──(paths-ignore)──▶ 不触发 Docker Build
[push master 其他变更] ─▶ Docker Build ─▶ 推 latest
[Update Assets 成功] ─workflow_run─▶ Docker Build ─▶ 推 latest
[workflow_dispatch + tag] ─▶ Docker Build ─▶ 推 latest + <tag>
并发: 新运行到达 → 取消同组旧运行
```