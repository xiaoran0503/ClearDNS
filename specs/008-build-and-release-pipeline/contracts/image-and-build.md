# Contract: 镜像构建输入/输出与发布工作流

## 1. Dockerfile 构建参数契约

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `DEBIAN` | `13.8-slim` | 构建与运行基础镜像 |
| `NODE` | `26.15.1-trixie` | AdGuardHome 前端构建镜像 |
| `RUST` | `1.100.1-trixie` | Rust 静态库构建镜像 |
| `GOLANG` | `1.27.5-trixie` | dnsproxy/overture/AdGuardHome 后端构建镜像 |
| `GH_MIRROR` | 空 | GitHub 下载前缀（如 `https://ghfast.top/`） |
| `GOPROXY` | `https://proxy.golang.org,direct` | Go 模块代理 |
| `IP2REGION_CACHE` | `unset` | xdb 下载层失效键；打印到日志并作为缓存边界 |
| `IP2REGION_V4` / `IP2REGION_V6` | 上游 raw URL | xdb 文件来源，可覆盖 |
| `BUILD_REVISION` | `unknown` | 写入 OCI `revision` 标签 |
| `APT_MIRROR` | （遗留声明） | 当前未应用，保留兼容 |

## 2. 版本号注入契约

```text
VERSION = $(git describe --tags)       # 例如 v2.1.1 或 v2.1.1-3-gabc1234
若为空 → VERSION = "unknown" 且 CMake WARNING
cleardns --version  →  "ClearDNS version <VERSION>"
```

## 3. 最终镜像内容契约（必须存在）

```text
/usr/bin/cleardns
/usr/bin/dnsproxy
/usr/bin/overture
/usr/bin/AdGuardHome
/assets.tar.xz                        # 成员: gfwlist.txt china-ip.txt chinalist.txt
/usr/share/ip2region/ip2region_v4.xdb
/usr/share/ip2region/ip2region_v6.xdb
WORKDIR /cleardns
ENTRYPOINT ["cleardns"]
```

运行时包：`ca-certificates`、`cron`（提供 `/usr/sbin/crond` 软链）、`procps`（pgrep）、`findutils`（xargs）、`xz-utils`（解压 `/assets.tar.xz`）。

OCI Labels：`org.opencontainers.image.title=ClearDNS`、`org.opencontainers.image.revision=<sha|unknown>`、`org.opencontainers.image.source=https://github.com/xiaoran0503/ClearDNS`。

## 4. Docker Build 工作流契约

| 项 | 值 |
| --- | --- |
| 名称 | `Docker Build` |
| 触发 | `push`（`master`，`paths-ignore: assets/**, CHANGELOG.md, README.md, .github/workflows/update-assets.yml`）；`workflow_run`（`Update Assets`，types `completed`，仅 `conclusion == success`）；`workflow_dispatch`（`inputs.tag` 可选） |
| Runner | `ubuntu-26.04` |
| 权限 | `contents: read` |
| 并发 | `group: docker-build`，`cancel-in-progress: true` |
| 超时 | `90` 分钟 |
| Checkout | `actions/checkout@v5`，`fetch-depth: 0` |
| 构建器 | `docker/setup-buildx-action` |
| 登录 | `docker/login-action`，`DOCKERHUB_USERNAME`/`DOCKERHUB_TOKEN` Secrets |
| 标签 | `docker/metadata-action`：`type=raw,value=latest`（且 `images: xiaoran05032/cleardns`）；dispatch 输入存在时追加 `type=raw,value=${{ inputs.tag }}` |
| 构建/推送 | `docker/build-push-action` 带 build-args 与 `cache-from/to: type=gha`（`mode=max`） |

## 5. 发版顺序契约

```text
1) 本地提交并 push 代码到 master
2) 推送同提交的 tag（git push origin <tag>）
3) 再触发/等待 Docker Build（dispatch 可填 tag 仅作为镜像标签；版本号仍来自 git describe）
```

## 6. 变更门槛

- 任何从网络抓内容的构建阶段，必须同时提供可失效 ARG/ENV 或改为 `COPY` 上下文；
- 新增组件版本需同步：Dockerfile、`check-versions.py` 可解析格式、`CHANGELOG.md`、必要时 `HANDOVER.md`；
- 基础镜像或 dnsproxy/overture/AdGuardHome 大版本升级必须用户确认后执行。