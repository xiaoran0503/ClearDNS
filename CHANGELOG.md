# Changelog

> 本仓库自 v2.0.0 起由 **AI 接手维护**（原维护者 dnomd343，仓库由用户 xiaoran0503 接管）。
> 迭代记录统一在此维护，构建链与依赖版本变更均需登记。

## v2.0.0 (2026-09-22) — AI 接手首个版本

由 AI 接手维护的首个版本，完成构建链与依赖全面升级：

### 上游依赖同步（最新稳定版）

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| dnsproxy | v0.84.2 | 版本注入机制迁移至 `github.com/AdguardTeam/golibs/version`（`-X ...version=...`） |
| AdGuardHome | v0.107.79 | 0.108 仍为 beta，未升级（大版本由用户决策） |
| overture | v2.0.9 | 自有 fork（另一会话维护，MIGRATION.md 已校验适配） |

### SDK / 基础镜像升级

| SDK | 版本 | 说明 |
| --- | --- | --- |
| Debian base | 13.7-trixie-slim | 全部阶段弃用 Alpine，改用最新 Debian（含最终运行时） |
| Go | 1.27.1-trixie | 最新稳定版 |
| Node | 24.21.0-trixie | 最新 LTS（Krypton） |
| Rust | 1.98.1-trixie | 最新稳定版 |

### 构建链改造

- Dockerfile 全阶段 Debian 化，移除 `musl-dev` / `-static`，ClearDNS 主程序改为动态链接 glibc；
- Rust 静态库链接补充 `pthread dl m`；
- dnsproxy 版本注入适配新版 golibs/version 包；
- overture 构建适配 fork 新版结构（`go build -o overture ./main`）；
- 所有 GitHub 拉取地址统一走 `GH_MIRROR` 环境变量（默认 `https://ghfast.top/` 加速），支持 `--build-arg GH_MIRROR=` 覆盖；
- 运行时 crond 适配 Debian（cron 包 + 符号链接），补齐 `procps`（pgrep）与 `findutils`（xargs）依赖。

### 资源文件（assets）自动化

- 新增 `.github/workflows/update-assets.yml`：每日 04:00 自动拉取上游数据，生成 `gfwlist.txt` / `china-ip.txt` / `chinalist.txt`（含 `.xz` 压缩版），自动提交回本仓库；
- Dockerfile 构建期与运行时默认配置均改为从本仓库 `assets/` 拉取资源；
- `.gitignore` 放行三个生成的 txt 文件。

### 文档

- README 同步资源下发地址（自有仓库 + ghfast.top 镜像）；
- 本 Changelog 建立，后续迭代持续登记。

### 构建链补充优化（本版本内落地）

- 修复 golang 官方镜像默认 WORKDIR 为 `/go` 导致源码解压目录错位的问题（各阶段显式 `WORKDIR /` 后再解压）；
- ARG 作用域修复：`GH_MIRROR` / `GOPROXY` / `APT_MIRROR` 在各 FROM 阶段内重新声明，构建参数正确生效；
- 容器内包管理走国内镜像：apt=清华 TUNA（`APT_MIRROR` 可覆盖）、npm=npmmirror、cargo=rsproxy（`.cargo/config.toml`）、pip=清华 pypi；
- AdGuardHome 构建以 `GOTOOLCHAIN=local` 使用镜像内 Go 1.27.1（官方 Makefile 写死 go1.26.6 会去 proxy.golang.org 下载 toolchain，国内超时）；
- ClearDNS 阶段补齐 `libc6-dev`（gcc 编译需 glibc 开发包）；
- `cmake_minimum_required` 全部升级至最新稳定版 4.2（构建环境为 pip 安装的最新 CMake / WSL 4.2.3）；
- 新增 `.dockerignore` 排除本地 `bin/` 构建产物，避免 CMakeCache 路径污染容器构建；
- Docker 镜像完整构建验证通过：cleardns v2.0.0-1-gb0e3e08 / dnsproxy 0.84.2 / overture v2.0.9 / AdGuardHome v0.107.79，最终运行时 Debian 13 (trixie)，UPX 压缩后四件套齐备；镜像内冒烟测试 DNS 服务正常起停、assets 三列表加载成功。

## v2.0.1 (2026-09-22) — Docker Hub 自动构建 CI

### 新增

- 新增 `.github/workflows/docker-build.yml`：push master 自动构建并推送镜像至 Docker Hub（`xiaoran05032/cleardns:latest`），支持 `workflow_dispatch` 手动触发并附加指定 tag；
- Docker Hub 凭据通过仓库 Secrets（`DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN`）注入，不进入代码库；
- 海外 runner 直连上游：`GH_MIRROR=` 空（GitHub 直连）、`GOPROXY=https://proxy.golang.org,direct`、`APT_MIRROR=deb.debian.org`；启用 `type=gha` 构建缓存加速增量构建。

### 修复

- checkout 改为 `fetch-depth: 0`：Dockerfile cleardns 阶段 `git describe --tags` 取版本号依赖完整历史与 tags，浅克隆会报 `Unable to get version information` 导致 CMake 配置失败。

### 验证

- GitHub Actions run 全步骤 success（Checkout / Docker Buildx / meta / Login / Build and push 全绿）；
- 从 Docker Hub 拉取 `xiaoran05032/cleardns:latest`（198MB）并启动冒烟通过：ClearDNS v2.0.0-5-g0e649aa / dnsproxy 0.84.2 / overture v2.0.9，五服务正常；国内组（阿里 DoH）、国外组（doh.ac0.top）、主入口 overture 分流解析均正常。
### 流程变更（用户拍板：全 CI 直连编译，本地不编译）

- **所有编译统一在 GitHub Actions 完成**（push master 自动构建），本地不再编译；
- **去掉全部针对国内网络的优化**：Dockerfile 移除 ghfast.top（`GH_MIRROR` 默认空）、rsproxy cargo 源、npmmirror npm 源、清华 pip/apt 源，全部直连官方上游（`GOPROXY=https://proxy.golang.org,direct` / 官方 crates.io / npmjs / PyPI / deb.debian.org）；
- `src/loader/default.c` 与 README 中 assets 下发地址恢复为直连 `raw.githubusercontent.com`；
- 本地测试流程：仅用 1ms registry mirror（docker.1ms.run）加速拉取 Docker Hub 编译产物 → 部署 → 冒烟测试 → 记录文档；
- 后续迭代默认遵循本流程，无需重复提醒。- 直连版构建验证（run 35704866039 全绿）：Docker Hub 拉取 `xiaoran05032/cleardns:latest`（198MB，17s 经 docker.1ms.run 加速）部署冒烟通过——ClearDNS v2.0.0-8-ge374fb2 / dnsproxy 0.84.2 / overture v2.0.9，五服务正常；国内组（阿里 DoH）、国外组（doh.ac0.top）、主入口 overture 分流解析全部正常。
## v2.0.2 (2026-09-22) — 代码审查问题修复（AI 评估处置）

根据代码审查报告（WorkBuddy 2026-09-22）逐项核实后修复以下真实问题：

### 修复（核实属实）

- **S2 信号标志类型**（`src/utils/process.c`）：`EXITED/EXITING` 由 `uint8_t` 改为 `volatile sig_atomic_t`，避免信号处理器与主循环共享标志的寄存器缓存与原子性问题（`while(!EXITED) pause()` 可能永远读不到更新）；
- **S3 子进程退出事件丢失**（`src/utils/process.c`）：SIGCHLD 处理器去掉 `return`，一次信号到达时扫描并重启全部已退出进程（此前多进程同时退出只重启第一个，其余静默死亡）；重启节流 `sleep(RESTART_DELAY)` 由单次改为整批一次；
- **N2 配置根节点未校验**（`src/loader/parser.c`）：`cleardns_parser` 增加 `cJSON_IsObject` 根节点校验，避免根为数组/标量时 `strcmp(NULL, ...)` 段错误；
- **N7 错误文案不符**（`src/loader/parser.c`）：`adguard`/`assets` 两处 `"must be array"` 改为 `"must be object"`（实际校验为 object）；
- **N5 system() 退出码解析**（`src/common/system.c`）：`/256` 改为标准 `WIFEXITED/WEXITSTATUS`，并处理 `system()` 返回 -1（fork 失败）的情况。

### 评估后不修复（附理由）

- **N1 AdGuardHome 明文密码日志**：用户指示不处理；debug 日志默认不输出；
- **S1 信号处理器调用非 async-signal-safe 函数**：完整修复需 self-pipe/signalfd 专项重构守护进程核心逻辑，改动风险高于收益；本次 S2/S3 精简已显著降低触发概率，专项重构留档后续评估；
- **N4 pgrep 杀全部 overture 实例**：容器隔离场景影响有限，且改动需跨模块传 PID，收益低；
- **N6 malloc 无 NULL 检查**：系统性补齐成本高，OOM 场景 log_fatal 已兜底多数路径；
- **N8 shell cat 追加文件**：参数均为编译期常量无注入风险；
- **O8 bin/ 与 src/target/ 混入仓库**：误报，`.gitignore` 已含 `/bin/`、`/src/target/`，未跟踪。

### 验证

- 代码改动经 GitHub Actions 全量构建（无国内优化直连版）；构建成功后按流程 1ms 拉取镜像部署冒烟测试。- v2.0.2 构建（run 35707091974 全绿）经 1ms 拉取部署冒烟通过：ClearDNS v2.0.0-10-g208e0f0 / dnsproxy 0.84.2 / overture v2.0.9；国内组（阿里 DoH）、国外组（doh.ac0.top）、主入口 overture 分流解析全部正常；**S3 修复实测**：`kill -9` overture 后 6 秒内自动重启（新 PID），重启后解析正常。
## v2.0.3 (2026-09-22) — 复审新缺陷修复（幽灵槽位）

复审验证报告（WorkBuddy 第二轮）经真实源码编译运行复现并验证新严重缺陷，修复已核实采纳：

### 修复（核实属实，已采纳）

- **单组件崩溃可导致整个 DNS 服务退出**（`src/utils/process.c` get_sub_exit）：死亡进程就地重启后若新子进程在 1 秒内再次死亡，会被末尾兜底 `waitpid(-1)` 回收，`proc->pid` 残留为"幽灵 PID"；下一次 SIGCHLD 扫描时 `waitpid(幽灵PID)` 返回 `-1/ECHILD`，旧代码将其当作致命错误调用 `server_exit(EXIT_WAIT_ERROR)`，杀光全部子进程并退出——单个组件崩溃升级为整个服务中断。
- 修复：新增 `#include <errno.h>`，`get_sub_exit()` 内对 `waitpid == -1 && errno == ECHILD` 降级为"重启该进程"（复用 `restarted` 标记与 1 秒节流），其余 waitpid 错误维持原退出语义。一处守卫同时覆盖两条触发路径（重启后秒死 / 扫描与兜底之间的竞态窗口）。
- 验证：复审沙箱实测 RUN A（旧代码）启动约 1 秒后整服务退出码 3；RUN C（新代码）15 秒持续存活、每秒重启 1 次、零致命错误；项目构建参数（gnu99 -Wall -Wextra -Werror）编译零警告。

### 复审对既有修复的确认

- S2 / S3 / N2 / N5 / N7 均确认已修复；O8 撤回（我方上轮误报）；N6 依据修正为"OOM 概率低，且守护进程由容器重启策略兜底"；S1 维持留档（self-pipe 专项重构）。
- 复审更正上轮 S3 表述：SIGCHLD 在 handler 执行期间不丢弃而是 pending 合并，真正根因是"信号合并 + 命中即 return"，本轮全表扫描修复方向正确。

### 验证（CI 流程）

- 代码经 GitHub Actions 直连构建；构建成功后 1ms 拉取镜像部署冒烟（含子进程 kill -9 自动重启验证）。- v2.0.3 构建（run 6 / 35709014957 全绿）经 1ms 拉取部署冒烟通过：ClearDNS v2.0.0-12-ga5dab0c / dnsproxy 0.84.2 / overture v2.0.9；国内组/国外组/主入口分流解析全部正常。
- **崩溃重启实测**：连续两轮 `kill -9` overture / domestic dnsproxy / foreign dnsproxy，全部自动重启成功（19→80→162、17→114、18→195），全程无 `waitpid error`（旧代码此场景会致命退出）；容器日志确认整体退出仅由外部 SIGTERM 触发（`Get exit signal` 正常路径），`--restart` 策略自动拉起，服务无残留故障。
## v2.0.4 (2026-09-22) — 第三轮审阅处置（SIGCHLD 重构 + 构建链加固）

第三轮审阅报告（WorkBuddy 第三轮）经真实源码编译运行复现新严重缺陷，连同构建/发布链问题一并处置：

### 修复（核实属实，已采纳）

- **P0 首个组件崩溃循环导致全部组件不启动**（`src/utils/process.c`）：SIGCHLD 处理器原在主流程之外执行整套重启工作（含 `sleep(1)` 节流），处理器被反复重入、主流程 `pause()` 被饿死——进程列表中**第一个**组件秒死时，其后组件（真实映射即 Domestic dnsproxy 崩溃 → Foreign/overture/crond/AdGuardHome 全部起不来）永不启动，服务整体不可用。审阅沙箱对照实验：修复前 B/C 启动 0 次，修复后各 1 次。
  - 修复（信号处理器异步安全化 + 主循环接管）：新增 `CHILD_EXIT` 标志，`get_sub_exit()` 只置标志；新增 `reap_sub_exit()`（原处理器函数体原样迁移），由 `process_list_daemon()` 主循环在 **SIGCHLD 阻塞态**下检查标志、**解除阻塞态**下执行重启（避免 `fork` 让子进程继承阻塞掩码——crond 等自 fork 组件将无法获知子进程结束），`sigsuspend` 原子等待不丢事件；ECHILD 幽灵槽位守卫（v2.0.3）原样保留。
  - 权衡（审阅明示，已接受）：重启动作从信号处理器移至主循环，最长延迟毫秒级；`cleardns.c` 首次资源更新（SIGALRM 处理器内同步执行，最多数分钟）期间子进程死亡待处理、更新结束后重启——行为回退量级为一次资源更新时间，属可接受权衡。
  - 验证：审阅沙箱三场景（A 崩溃循环+B/C 长驻 / 全正常 / 全崩溃循环）+ 子进程信号掩码检查（SigBlk 全 0）全部通过，`-std=gnu99 -Wall -Wextra -Werror` 编译零警告；本机语法级编译复核通过。
- **B4 资源更新缺数据质量闸门**（`assets/*.py` + `.github/workflows/update-assets.yml`）：三个脚本用 `os.popen('curl -sL')` 抓取上游，curl 静默失败不产生非零退出码，空内容会被写文件并无条件提交推送 → Dockerfile assets 阶段打包空分流表发布给所有用户。
  - 修复：脚本改用 `subprocess.run` 检查返回码 + `curl -sfL`（HTTP 错误返回非零），源失败计数告警、**全部源失败则拒绝写空文件并退出非零**；workflow 新增 Validate assets 步骤（gfwlist ≥ 5000 行 / china-ip ≥ 500 行 / chinalist ≥ 5000 行，不达标 fail，阻断提交）。
- **B3 构建硬依赖 git 元数据**（`CMakeLists.txt`）：源码压缩包（无 `.git`）或仓库无 tag 时 `git describe` 失败即 `FATAL_ERROR`；改为失败回退 `VERSION="unknown"` + warning，仅 CI 环境要求 git describe。
- **B8 默认配置生成空指针**（`src/loader/default.c`）：`.json` 后缀路径下 `to_json_format()` 可能返回 NULL 导致 `fputs(NULL, fp)`；增加 NULL 检查并回退写入 YAML 原文。
- **B5 构建上下文污染**（`.dockerignore`）：补 `src/target`（Rust 本地产物不再进构建上下文）。
- **B7 并发构建竞态**（`.github/workflows/docker-build.yml`）：新增 `concurrency: {group: docker-build, cancel-in-progress: true}`，连续 push 不再并发构建竞相推送 latest。
- **B2 工具链未锁定**（`Dockerfile`）：`pip3 install cmake` 未锁版本，未来装出 3.x 会导致 CI 失败；改为 `'cmake>=4.2,<5'`（保持 4.x 下限可复现）。说明：项目 CMakeLists 使用指令均为 3.x 既有 API，`cmake_minimum_required(VERSION 4.2)` 即启用 CMake 4.x 策略集，无需为用而用引入冗余特性。

### 评估后不修复（附理由）

- **B1 默认配置隐私/凭据**：`doh.ac0.top` 为维护者私有 DoH——用户指定选用，不更换；默认口令 `admin/cleardns` 与 AdGuardHome 监听 0.0.0.0:80——用户指示密码明文问题不处理（默认仅限内网部署场景，README 已说明可改）。
- **B6 其余项**：上游源码无校验和（供应链加固留档）；Header.css 按 DOM 顺序隐藏导航项（低概率，升级 AdGuardHome 时纳入检查清单）；UPX 壳在强化内核下可能拒绝加载（低概率，镜像冒烟已覆盖可启动断言）。

### 验证

- 本机 WSL：`process.c` / `default.c` / `assets.c` 以 `-std=gnu99 -Wall -Wextra -Werror` 语法级编译零警告零错误；三个 assets 脚本 `py_compile` 通过。
- 推送后 GitHub Actions 直连构建（run 35711899182 全绿，GHA 缓存加速约 3 分钟）；1ms 拉取镜像部署。
- **容器级复现验证（真实镜像实测）**：将 Domestic 组 `dnsproxy` 替换为条件秒死脚本（domestic 调用 exit 1、foreign 转交真实二进制）模拟"首个组件崩溃循环"：
  - `Process start complete` 出现（启动循环走完，旧代码此场景永不出现）；Foreign / overture / crond / AdGuardHome 全部被拉起并存活；
  - Domestic 崩溃循环被节流处理：每 1 秒重启一次（PID 25→128→141→…→146，7 次），全程 0 `waitpid error` / 0 fatal；
  - **v2.0.3 ECHILD 幽灵槽位守卫被真实触发 6 次**（`already reaped -> restart`，秒死 PID 被兜底回收后守卫降级重启而非致命退出），两轮修复协同生效；
  - 首次崩溃处理延迟 45 秒系 assets 首更（SIGALRM 同步拉取）占用所致——CHILD_EXIT 标志待处理、更新结束后统一重启，无事件丢失（报告 2.5 节权衡符合预期）；
  - 容器最终仅因外部 SIGTERM 退出（`Get exit signal` 正常路径），非缺陷。
- **干净镜像冒烟（v2.0.0-14-g1cfddc2）**：五服务 running success + `Process start complete`；国内组（阿里 DoH）、国外组（doh.ac0.top）、主入口 overture 分流解析全部正常。


## v2.0.5 (2026-09-23) — 默认缓存方案落地 + 国外组上游调整

按运行日志分析结论（doh.ac0.top 故障导致国外组查询超时）与缓存收益评估，调整默认配置：

### 变更

- **ClearDNS 组缓存默认关闭**（`src/loader/default.c`）：`cache.enable: true -> false`——与 AdGuardHome 缓存二选一，避免分流器上重复缓存开销；
- **AdGuardHome 默认开启缓存 4MiB + 乐观缓存**（`src/applet/adguard.c`）：生成 AdGuardHome.yaml 时注入 `dns.cache_size=4194304` / `cache_ttl_min=0` / `cache_ttl_max=0` / `cache_optimistic=true`——缓存位于链路最上游，上游故障期间已缓存查询完全本地返回；
- **国外组 primary 更换**（`src/loader/default.c`）：`https://doh.ac0.top/google-query` -> `https://doh.18bit.cn/dns-query`（上游可用性调整，fallback 8.8.8.8/1.1.1.1 保留）。

### 验证

- `default.c` / `adguard.c` 以 `-std=gnu99 -Wall -Wextra -Werror` 语法级编译零警告；
- 推送后 GitHub Actions 直连构建（run 35805563825 全绿），1ms 拉取部署实测（v2.0.0-16-gf081791）：
  - `cleardns.yml` 生成 `cache.enable: false`（ClearDNS 组缓存关闭）；
  - `AdGuardHome.yaml` 生成 `cache_size: 4194304` / `cache_optimistic: true`（4MiB + 乐观缓存注入成功，含 AdGuardHome 默认 `cache_optimistic_answer_ttl: 30s` 等优化字段）；
  - `foreign.json` upstream 确认 `doh.18bit.cn/dns-query`（国外组 google 返回 216.239.38.120，新上游生效）；
  - 国内组（阿里 DoH）、国外组（doh.18bit.cn）、主入口分流解析全部正常。


## v2.0.6 (2026-09-23) — 修复 assets 解压错位（分流文件长期为空）

### 背景

用户核查成品镜像时发现 `china-ip.txt` / `chinalist.txt` / `gfwlist.txt` 出现在 `/cleardns/` 顶层（与 `cleardns.yml` 平级），而 `/cleardns/assets/` 目录为空。

### 根因

`src/utils/assets.c` 的 `extract()` 解压命令为：

```
tar xf /assets.tar.xz <file> -C /cleardns/assets/
```

`-C` 位于归档成员参数**之后**，GNU tar 在此调用形式下不切换目录，三个文件被解压到进程当前工作目录 `/cleardns/`（而非 `/cleardns/assets/`）。`extract()` 仅以 `tar` 退出码判断成功（退出码 0），**假成功**；随后 `load_diverter_assets()` 的 `file_append` 因源文件不存在复制失败，`/etc/cleardns/*.txt` 全部为 0 字节 —— overture 加载的空分流列表，**gfwlist / chinalist / china-ip 分流自 v2.0.0 起实际未生效**（未匹配域名全部落入 domestic 组兜底）。

### 修复

- `extract()`：`-C` 移到归档成员之前：`tar xf /assets.tar.xz -C /cleardns/assets/ <file>`；
- 解压后增加存在性校验（`is_file_exist`），失败不再报 success，输出 `verify failed` 告警（避免内存泄漏）。

### 验证

- `assets.c` 以 `-std=gnu99 -Wall -Wextra -Werror` 语法级编译零警告；
- 推送后 CI 构建，1ms 拉取部署：`/cleardns/assets/` 三个文件存在且非空、`/etc/cleardns/*.txt` 与 assets 内容一致（非 0 字节）、gfwlist/chinalist 分流真实生效。


## v2.0.7 (2026-09-23) — AdGuardHome 缓存 TTL 覆盖 / EDNS / 上游加固

按用户要求调整 AdGuardHome 生成配置（`src/applet/adguard.c` 的 `adguard_config()`，每次启动覆盖）：

### 变更

- **缓存 TTL 覆盖**：`cache_ttl_min: 0 -> 30`（最小 TTL 30 秒）、`cache_ttl_max: 0 -> 300`（最大 TTL 300 秒）——低 TTL 记录（如故障探测域名）不低于 30s、高 TTL 不超 300s，减少对上游的重复查询；
- **EDNS 开启**：`edns_enabled: true`（EDNS Client Subnet）；
- **Bootstrap DNS**：`223.5.5.5` + `119.29.29.29`（此前为空数组，无法解析 DoH 主机名时兜底）；
- **后备 DNS（fallback_dns）**：`223.5.5.5` + `119.29.29.29`（主上游不可用时直接走国内明文 DNS）。

### 验证

- `adguard.c` 以 `-std=gnu99 -Wall -Wextra -Werror` 语法级编译零警告；
- 推送后 CI 构建，1ms 拉取部署：确认 AdGuardHome.yaml 生成 `cache_ttl_min: 30` / `cache_ttl_max: 300` / `edns_enabled: true` / `bootstrap_dns` 与 `fallback_dns` 双地址，AdGuardHome 正常启动、DNS 解析正常。


## v2.0.8 (2026-09-23) — AdGuardHome 配置尊重网页端（仅强制上游指向 overture）

### 背景

用户反馈：AdGuardHome 网页端修改的设置（缓存、TTL、EDNS、引导/后备 DNS 等）在重启容器后被还原。

根因：`adguard_config()` 每次启动（含容器重启）都用 `json_field_replace` 强制覆盖写回 `dns` 段全部核心字段与 `users`。

### 变更

`src/applet/adguard.c` 重构，`adguard_config()` 增加 `is_new` 参数：

- **首次创建**（AdGuardHome.yaml 不存在）：注入完整默认值——账号密码、`dns.port/bind_host`、`upstream_dns`、`bootstrap_dns`(223.5.5.5/119.29.29.29)、`fallback_dns`(223.5.5.5/119.29.29.29)、`edns_client_subnet.enabled=true`、缓存 4MiB + TTL 30–300s + 乐观缓存；
- **已存在配置**：**仅强制 `upstream_dns = 127.0.0.1:5353`**（主链路命脉，防止网页配置导致分流链路断裂），其余字段（缓存、TTL、EDNS、引导/后备 DNS、账号、端口等）完全尊重网页端设置，重启不再还原。

### 验证

- `adguard.c` 以 `-std=gnu99 -Wall -Wextra -Werror` 语法级编译零警告；
- 推送后 CI 构建，1ms 拉取部署：首启生成完整默认 AdGuardHome.yaml；修改 yaml 中缓存值后重启容器，缓存值保留、`upstream_dns` 仍指向 127.0.0.1:5353、解析正常。


## v2.0.9 (2026-09-23) — 依赖版本自动核查（CI 定时巡检）

### 背景

用户要求列出"未拉到最新的依赖/组件/编译工具/运行时"清单。核查结论（2026-09-23）：**当前版本矩阵全部为最新稳定版，无任何升级动作**——Debian 13.7 / Go 1.27.1 / Node 24.21.0 LTS / Rust 1.98.1 / dnsproxy 0.84.2 / AdGuardHome 0.107.79 / overture fork 2.0.9 / cmake 4.4.3（pip 约束 `>=4.2,<5` 内）。

为免人工逐次核查，新增自动巡检：

### 变更

- **新增 `.github/scripts/check-versions.py`**：从 `Dockerfile` 解析当前版本矩阵（ARG/ENV 镜像 tag 与版本变量），对比官方最新稳定版——GitHub Releases API（dnsproxy / AdGuardHome / cmake / overture fork tags）、go.dev（Go）、nodejs.org（Node 最新 LTS）、rust-lang 官方 channel manifest（Rust stable）、debian.org（trixie 最新 point release）；
- **新增 `.github/workflows/check-versions.yml`**：每周一 00:00 UTC + 手动触发，输出核查表格到 job summary；发现新版本时自动创建**去重 issue**（标题含日期，已存在同标题 open issue 则跳过），大版本升级（major 变化）标注"需用户决策"，overture 为 fork 特判"需先同步 fork"；
- cmake 为 pip 范围约束（非固定版本），脚本校验最新 4.x 是否落在 `>=4.2,<5` 区间内，越界才告警；
- 本版本不修改任何构建/运行配置（核查结论：全部已最新）。

### 验证

- 本地直连实测脚本：8 个组件全部解析成功且判定"✅ 最新"，输出 Markdown 表格正常；
- 推送后触发 workflow_dispatch 两轮：首轮触发暴露"全部最新时仍尝试创建空 issue（HTTP 410）"→ 修复为无更新项时直接跳过 issue 创建；第二轮（run #3，head 78fa0d8）**CI 全绿**，核查表格正常输出到 job summary，且未创建任何 issue（无更新时行为正确）。
- 本地直连实测脚本：8 个组件全部解析成功且判定"✅ 最新"，输出 Markdown 表格正常；
- 推送后触发 workflow_dispatch 两轮：首轮触发暴露"全部最新时仍尝试创建空 issue（HTTP 410）"→ 修复为无更新项时直接跳过 issue 创建；第二轮（run #3，head 78fa0d8）**CI 全绿**，核查表格正常输出到 job summary，且未创建任何 issue（无更新时行为正确）。


## v2.0.10 (2026-09-23) — 第五轮审阅报告修复（A1–A9）

### 背景

第五轮审阅报告（基线 v2.0.8 @ `6c2de78`）列出 A1–A10 问题。**逐项对照源码核实后**修复 A1–A9，A10 维持搁置（见下）。

### 变更

| 编号 | 问题（核实结论） | 修复 |
| --- | --- | --- |
| A1 · P0 | crontab 无尾随换行 + 0644 → vixie-cron 判损坏整份忽略，**每日资源更新从未执行**（启动时 `kill(SIGALRM)` 掩盖；`update-assets.yml` 生成的新分流表永不落地） | `crontab_load()`：cron 表达式补 `\n`，写盘后 `chmod 0600` + `chown root:root` |
| A1.7 | 容器 cron 与 GHA `update-assets` 同为 04:00 UTC，可能撞生成窗口 | 真正生效点为 `src/loader/default.c` 的 `DEFAULT_CONFIG`（`assets.cron: "0 4 * * *"` 写死，覆盖常量），改为 `"0 5 * * *"`；`UPDATE_CRON` 常量（`constant.h.in`）同步改为 `"0 5 * * *"`（未配置时的 init 兜底值），两处一致 |
| A2 · P2 | `dns.bind_host`（单数）为 v0.106 前字段，v0.107.79 只认 `bind_hosts` 数组（镜像内实测键被丢弃，无功能影响但将来绑定失效） | 首启注入改为 `bind_hosts: ["0.0.0.0"]` |
| A3 · P1 | `fetch.rs` 不校验 HTTP 状态码，4xx/5xx 错误页正文会经 `asset_tidy` 覆盖写盘（与构建期 `curl -sfL` 闸门不对称） | `http_fetch()` 显式 `response.status().is_success()` 校验，非 2xx 返回 Err |
| A3b · P2 | `ffi.rs` 直接 `truncate` 写目标文件，SIGTERM 打断留半截分流表，且 `extract()` "存在即跳过" 导致坏数据长期留存 | 改为写 `*.tmp` 后 `rename` 原子替换 |
| A4 · P2 | `cJSON_free()` 只释放单节点：`parser.c` 循环后释放 NULL（配置树全量泄漏）、`adguard.c` 只释放根节点（子树泄漏） | 两处改 `cJSON_Delete()`（递归释放）；`parser.c` 保留 root 指针 |
| A5 · P2 | v2.0.8 起 `users` 仅首启写入，已存在配置时 `cleardns.yml` 账号口令修改**静默失效** | 已存在配置分支增加 `bcrypt_verify` 一致性检查，不一致时 `log_warn` 提示（维持"网页端优先"拍板，不强制覆盖） |
| A6 · P2 | `adguard_config_ret`（`cJSON_Print` 堆串）从未释放 | `save_file` 后 `free` |
| A7 · P2 | `parser.c` 覆盖 `config->cron` 前未释放 `config_init()` 的 `strdup(UPDATE_CRON)` | 赋值前 `free(config->cron)` |
| A8 · P3 | `log_perror()` 缺 `va_end(ap)`（与 `log_printf` 不对称） | 补 `va_end(ap)` |
| A9 · P3 | `pgrep overture | xargs kill`：pgrep 无匹配时 xargs 无参执行 `kill` 产生 usage 噪音 | 改 `xargs -r kill` |

### 不修（记录为已知风险）

- **A10 · P3**：SIGALRM 处理器内执行 Rust FFI + `system()`，非 async-signal-safe（S1 重构的扩展路径）。**维持搁置**——用户此前已拍板搁置 S1 信号处理器重构，风险已稳定运行多轮且重构涉及主循环架构，收益/风险比不划算，继续记录。

### 验证

- 改动 5 个 C 文件（`crontab.c`/`adguard.c`/`parser.c`/`logger.c`/`assets.c`）在 WSL 以 `-std=gnu99 -Wall -Wextra -Werror` 语法级编译**零警告**；
- Rust 侧（`fetch.rs`/`ffi.rs`）改动交由 CI 全量编译验证；
- 推送后 CI 构建 + 1ms 拉取部署冒烟：cron 文件 0600 带尾换行、每日 05:00 触发、AdGuardHome.yaml 生成 `bind_hosts`、功能解析正常（见验证记录）。

**v2.0.10 终版镜像（e07901e，CI run #16）完整冒烟验证记录：**

- **crontab**：`/var/spool/cron/crontabs/root` 权限 0600，内容 `0 5 * * *	kill -14 1`（含尾换行）——默认配置 `DEFAULT_CONFIG` 04→05 修复确认生效（此前 v2.0.10 首版镜像仍为 04，因真正生效源是 `default.c` 而非常量，已补修并重推）；
- **AdGuardHome.yaml**：首启生成 `bind_hosts: [0.0.0.0]`（A2 确认）；
- **assets**：`china-ip.txt` 10,263 行 / `chinalist.txt` 135,243 行 / `gfwlist.txt` 7,778 行，均非空；
- **DNS 全链路**（WSL 宿主 UDP 直查容器 bridge IP）：`:53`（AdGuardHome 主入口）baidu 4 条 / google 6 条 A 记录；`:5353`（overture 分流）国内外域名均正常；`:4053`（国内 dnsproxy·阿里 DoH）/ `:6053`（国外 dnsproxy·18bit DoH）直连解析正常——4053/6053 为 UDP 服务，冒烟初版脚本误用 TCP 端口映射导致"超时"，属脚本问题，非软件缺陷；
- **A5 凭据一致性**：修改 AdGuardHome.yaml 的 `users[0].password` 后重启，正确输出 `AdGuardHome password differs from cleardns.yml -> web config wins; delete AdGuardHome.yaml to re-apply cleardns.yml credentials` 警告。

**已知限制（记录不修）**：用户手动改坏 `AdGuardHome.yaml`（YAML 语法错误）时，cleardns 对已有配置的解析（v2.0.8+ 新增路径）会持续告警重试并可能触发容器重启循环——属用户侧破坏配置的边缘场景，维持保守处理（A10 同类风格），不做鲁棒性重构。

## v2.0.11 (2026-09-23) — 第六轮审阅报告修复（P1×1 / P2×5 / P3×2）

### 背景

第六轮审查报告（基于最新 master）列出 14 项未修复问题（2×P1 / 6×P2 / 6×P3）。**逐项对照源码核实后**修复 8 项，6 项核实后判定不修/暂缓（见下）。

### 修复

| 编号 | 问题（核实结论） | 修复 |
| --- | --- | --- |
| P1-1 | SIGALRM 处理器内执行 `fprintf/malloc/system`/Rust FFI 等非 async-signal-safe 操作，堆破坏/死锁风险；crontab 修复后暴露频率由启动期一次性升为每日 05:00 | handler 改为仅置 `volatile sig_atomic_t` 标志（`assets_update_entry`），更新逻辑整体移入主循环 `assets_update_run()`（`process_list_daemon` 检查 `assets_pending()`）；注册改 `sigaction` + `SA_RESTART` |
| P2-1 | 凭据明文写入 debug 日志（`adguard.c:40` / `config.c:83` / `hash.c` 三处 data/salt/hash） | 全部改为 `*** (len=N)` 摘要或删除 |
| P2-3 | `json_int_value` 用 `strtol` 无 ERANGE/终止符检查，`port: 70000`→4464、`-1`→65535、`cache.size: -1`→4GB OOM | 改 `strtoll` + `errno==ERANGE` + 终止符 + int32 范围检查；`parser.c` 各赋值点补 `port∈(0,65535]`、`cache.size∈(0,1GiB]` 校验后转型 |
| P2-4 | cron 表达式未校验直接写 root crontab，配置含注入即每日 root RCE（`assets.cron: "* * * * * /bin/sh -c 'id>/tmp/pwn'"` 实测可执行） | `crontab_load` 前白名单校验：5 字段、每字段仅 `[0-9*,/-]`、拒绝 `\t`、长度 ≤256；非法 `log_fatal` 拒绝启动 |
| P2-5 | 子进程 env 全空（`process_init` 空 env），HOME/LANG/TZ 缺失、裁剪 PATH 镜像全挂 | `process_init` 从调用进程透传 `PATH/HOME/TZ/LANG`（存在才复制） |
| P2-6 | 默认弱口令 `admin/cleardns` 硬编码 | 启动时若口令为默认值 `log_warn` 提示改密（不强制，保持部署便利） |
| P3-2 | `gfwlist.py`/`chinalist.py` 域名正则 `.` 未转义（任意单字节可混入标签分隔）；`china-ip.py` `except: pass` 吞 `AddrFormatError` 上游变更静默失效 | `.` → `\.`；精确捕获 `AddrFormatError` 并打印 `[warn]` |
| P3-5 | `signal()` 缺 `SA_RESTART`（process.c 4 信号 + assets.c SIGALRM） | 全部改 `sigaction` + `SA_RESTART` |

### 核实后判定不修（记录理由）

- **P1-2**（ECHILD 误判 fork 风暴）：逐行分析未复现"多 fork"机制——ECHILD 分支（`waitpid` 返回 ECHILD 即该 pid 已死）重启语义正确，与成功分支等价且不重复；尾部 `waitpid(-1)` 消费与循环 waitpid 的竞态净效果仍是重启一次。**维持现状，建议后续 strace 实测确认后再议**。
- **P2-2**（`system()` 拼接注入）：所有 `system()` 拼接参数均来自**编译期常量**（`extract` 的 ASSET_*、`file_append` 的 loader.c 内部路径），无用户输入路径；`cleardns.c:116` 的 `run_command(*script)` 是**设计上的用户自定义脚本功能**。判定为低危/误报，不修。
- **P3-1**（CVE 审计缺位）：`cargo audit` / `pip-audit` 列入后续待办（需 CI 安装 audit 工具链），本轮不引入。
- **P3-3**（密码轮换需手动删 yaml）：v2.0.10 已加 `bcrypt_verify` 一致性警告缓解；`rewrite_password` 选项为功能扩展，暂缓。
- **P3-4**（容器 root 运行）：降权为架构级改动（crond spool 0600/root:root、AdGuardHome 目录权限、dnsproxy 绑定 53/80 低端口连锁），风险/收益不划算，维持 root，记录。
- **P3-6**（启动 `usleep(8000)`×6 串行 48ms）：低价值，不修。
- **P3-7**（check-versions.py None 崩溃）：`major(None)` 实际不可达（解析失败分支已 `continue`、最新版字段有兜底）；`update-assets.yml` 的 `contents: write` 是自动维护回推必需权限（恶意脚本需先合入 master，有常规 review 防线），保持。

### 验证

- 8 个 C 文件 WSL `-std=gnu99 -Wall -Wextra -Werror` **零警告**；
- cron 白名单独立单元测试 13 用例全 PASS（合法表达式接受：`0 5 * * *`/`*/15 * * * *`/`5,10,15 * * * *`/`*/2 */3 1-7 * *`；注入拒绝：追加命令、嵌入 `\t`、shell 元字符、4/6 字段）；
- Python 正则修正后 `a:b.com` / `bad,domain.com` / `has space.com` 均被过滤（修复前通过）；
- 完整镜像构建 + 冒烟见 CI 验证记录。

## v2.0.12 (2026-09-23) — 信号诊断 hotfix + 容器退出循环根因定位

### 变更

- `src/utils/process.c` `get_exit_signal` 增加信号号参数并打印 `Get exit signal -> %d`，用于精确定位 cleardns 收到的终止信号来源（诊断用途，无行为变更）。

### 根因定位：容器 exit 循环 = WSL 环境故障，非软件缺陷

v2.0.10/v2.0.11 冒烟均观察到同一模式：`assets_update_run()` 末尾执行 `pgrep overture | xargs -r kill` 后，容器日志出现 `Get exit signal` → `ClearDNS exit` → 容器被 docker 重启。经系统性排查（见下），**该关联为巧合**，真实根因如下：

**触发链**：Windows 侧 WSL 服务（9P 文件系统协议 `p9io.cpp`）持续异常（4 小时内 `AcceptAsync canceled` 异常 1350 次）→ WSL 发行版周期性执行关机流程（journalctl 4 小时内 88 次 power off 事件，每 30~90 秒一次）→ systemd 停止所有服务（含 `docker.service`，日志证实 `Stopping docker.service → Processing signal 'terminated'`）→ dockerd 向全部容器 PID 1 发 SIGTERM → cleardns 收到 SIGTERM 记录 `Get exit signal` 优雅退出 → WSL 服务恢复后 systemd 自动拉起 docker（`Restart=always RestartSec=2`）→ `--restart unless-stopped` 容器自动恢复。

**排除的假设**（实测证据）：
1. 容器内子进程死亡转发 SIGTERM——`sigtest` 容器内 fork+setsid+kill 子进程，父进程仅收 SIGCHLD，无 SIGTERM，排除；
2. 进程组广播——cleardns 各子进程独立 sid/pgid，排除；
3. cleardns 自身信号处理错误——手动 `kill -CHLD 1` 不触发 exit、SIGINT 触发，行为正确；
4. 高频只读 docker CLI（ps/exec/logs/inspect）——逐个测试均未触发 dockerd 重启；
5. 代理/镜像源问题——dockerd 无 crash/panic/OOM 日志，退出均为 systemd stop 引发的优雅 shutdown。

**决定性证据**：停止高频 `wsl` 命令后 dockerd 连续 120s+ 零重启；`journalctl -u docker` 显示每次容器 exit 均对应 `systemd Stopping docker.service`；三容器（v211/v212/v213）重启时间与 systemd 停止 docker 时间完全对齐。

**处置**：
- 判定为 **WSL 环境问题**（Windows 侧 wslservice 9P 异常循环），非 ClearDNS 代码缺陷，**无需修复代码**；
- v2.0.12 保留信号号打印（低开销诊断能力，后续环境异常可快速区分信号来源）；
- 用户侧建议：`wsl --update` 升级 WSL / 检查 Windows 侧安全软件与代理对 wslservice 的干扰；调试时避免高频访问 `/mnt/c`（9P 挂载）加剧异常；
- GitHub Actions 编译产物与生产部署不受本环境问题影响。

### 验证

- v2.0.12（commit `851678c`）CI run `35816786157` success；
- 本条目为诊断结论记录，无新增代码行为变更（信号号打印除外）。

## v2.0.13 (2026-09-23) — 生产日志问题处置 + assets 正则回归修复

### 变更

1. **dnsproxy 上游超时可配置（生产建议 2）**：`domestic` / `foreign` 段新增可选 `timeout` 字段（秒，默认 5s；0 = dnsproxy 内置默认）。
   - 生成 `domestic.json` / `foreign.json` 时输出 `"timeout": "5s"`（dnsproxy `timeutil.Duration` 格式），上游不可用时失败从 30s 缩短到 5s；
   - 涉及 `include/loader/config.h`、`include/applet/dnsproxy.h`、`src/loader/config.c`（init/dump）、`src/loader/parser.c`（校验 `[0,60]`）、`src/loader/loader.c`、`src/applet/dnsproxy.c`、`src/loader/default.c`。
2. **Update Assets workflow 失败修复（截图 #3，定时 09-23 触发）**：v2.0.11 的 P3-2 正则修复将 `(.[a-z...])` 误改为 `(\\.[a-z...])`——Python 原始字符串中 `\\` 匹配字面反斜杠，正常域名全部被过滤，`gfwlist.txt` / `chinalist.txt` 被写成 1 行，validate 拦截退出码 1。
   - 修正为单反斜杠 `\.`（匹配字面点），并补充纯 IPv4 排除（`^\d{1,3}(\.\d{1,3}){3}$`）；
   - 单测验证：修复前 `google.com` 等全部 False → 修复后 True；`bad,domain.com` / 单标签 / 超长 / 纯 IP 仍正确过滤。
3. **workflow 运行时升级**：三个 workflow 全部 `runs-on: ubuntu-26.04`（锁定，避开 2026-10-19 `ubuntu-latest` 迁移 Ubuntu 26 的不确定性）、`actions/checkout@v5`、`actions/setup-python@v6`（消除 Node.js 20 弃用告警）。
4. **docker-compose 日志轮转（生产建议 4）**：`E:\缓存\ClearDNS\docker-compose.yml` 增加 `logging`（json-file，max-size 10m × max-file 3），上游不可用时 ERROR 刷屏不再撑爆磁盘。

### 验证

- WSL 本地编译通过（`make` 100%，无新告警）；
- 本地运行确认：默认配置含 `timeout: 5`，解析 `Domestic/Foreign timeout -> 5`，生成的 `domestic.json` / `foreign.json` 均含 `"timeout":"5s"`；
- Update Assets 修复由 GitHub Actions workflow_dispatch 实测验证（见 CI 记录）；镜像构建与冒烟见 Docker Build 记录。
- **补丁（2026-09-24，同日续修）**：`config_init` 中 domestic/foreign `timeout` 缺省默认由 0 改为 5。此前**已存在旧配置（无 `timeout` 字段）时解析为 0（不输出字段，回落 dnsproxy 内置 30s）**，生产卷内旧 cleardns.yml 升级后不会自动获得 5s；现改为未配置默认 5s（显式 `timeout: 0` 仍可禁用）。已用无 timeout 字段的旧配置实测：dump `timeout -> 5`、生成的 json 含 `"timeout":"5s"`。

## v2.0.14 (2026-09-29) — dnsproxy 0.85.0 + Check Versions workflow 容错

### 变更

1. **dnsproxy 0.84.2 → 0.85.0（小版本升级，经用户决策）**：Dockerfile `ENV DNSPROXY` 升级，源码编译产物随之更新。Check Versions 巡检 issue #1 记录的官方最新稳定版。
2. **Check Versions workflow 红屏修复（2026-09-28 schedule 触发，7 秒失败）**：
   - 根因：仓库 Issues 功能曾被关闭，脚本检测到 dnsproxy 有更新后尝试自动创建巡检 issue，GitHub 对禁用 Issues 的仓库 POST `/issues` 返回 **HTTP 410 Gone**，脚本未捕获直接 traceback exit 1；
   - 修复：`.github/scripts/check-versions.py` 的 `ensure_issue()` 整体 try/except 容错——410/403（Issues 关闭/权限不足）及任何 API 异常仅打 warning 继续，版本核查表格照常输出到 job summary，**巡检结果不再依赖 issue 创建成功**；
   - 同步通过 API 重新开启仓库 Issues（`has_issues=true`），修复后手动触发验证：run `36530862137` success，自动创建巡检 issue #1 成功。

### 验证

- Check Versions run `36530862137` success（head 08eb4fa）；issue #1「[版本更新] ClearDNS 依赖有新版本 (2026-09-29)」自动创建；
- 镜像构建见 Docker Build CI 记录（dnsproxy 0.85.0 从源码 go build，CGO_ENABLED=0 静态产物，无 MIGRATION 破坏性变更）。

## v2.0.15 (2026-09-30) — overture 2.5.0

### 变更

1. **overture fork 2.0.9 → 2.5.0（小版本升级，经用户决策）**：Dockerfile `ENV OVERTURE` 升级，源码编译产物随之更新。fork 已发布 v2.5.0；`MIGRATION.md` 明确 v2.0.9 之后均为纯增量，默认配置行为不变。
2. **ClearDNS 适配**：无。分流器仍生成既有 JSON（本机 UDP 4053/6053、alternativeDNSConcurrent=true），不启用 DoQ/DoH3/health check/sequential failover。加密上游继续由 dnsproxy 承担。

### 验证

- 镜像构建见 Docker Build CI 记录（overture 2.5.0 从源码 `go build ./main`，CGO_ENABLED=0 静态产物）。

## v2.0.16 (2026-09-30) — AdGuard Home 查询日志应答 IP 归属地

### 变更

1. **查询日志应答归属地（离线 ip2region）**：自编译 AdGuard Home v0.107.79 在查询日志 API 展示时为 A/AAAA 应答附加 `geo`（不写入 `querylog.json`，不走客户端 WHOIS）。详情弹窗/桌面 tooltip 跟在每条 A/AAAA 后面；表格在「响应」与「客户端」之间新增「归属地」列，显示第一条 A/AAAA 的省市+运营商（如 `北京 百度` / `美国 Cloudflare`）。CNAME/PTR/内网/查不到为 `-`。
2. **AGH 定制收口到 `patches/adguardhome/`**：新文件 overlay 拷贝，既有文件 git patch；原 Dockerfile 一行 `Header.css` 藏导航迁入 `0001-header-hide-nav.patch`。ip2region golang `xdb` searcher vendor 进 overlay，不改 AGH `go.mod`。
3. **镜像附带官方 xdb**：构建期下载 `ip2region_v4.xdb` / `ip2region_v6.xdb` 到 `/usr/share/ip2region/`（可用 `IP2REGION_V4`/`V6` 覆盖）。xdb 缺失时 AGH 仍启动，归属地为空。

### 验证

- overlay `internal/ipgeo` 文案规则与私网跳过见 `format_test.go`（镜像构建不跑该测试）。
- 推送 `master` 触发 Docker Build（`Dockerfile` / `patches/` 不在 `paths-ignore`）。

## v2.0.17 (2026-09-30) — overture 2.6.0 + routeCache

### 变更

1. **overture fork 2.5.0 → 2.6.0**：Dockerfile `ENV OVERTURE` 升级。2.6 核心是可选域名表分流缓存 `routeCache`（默认关）；配置无新必填项，构建仍为 `go build ./main`。
2. **ClearDNS 适配 / 增量开启**：`config_init` 默认 `diverter.route_cache.size=4096 ttl=600`。**已有 cleardns.yml 不含该字段时同样开启**（解析只覆盖出现的键）。新默认模板写入 `diverter.route_cache`。可在 yml 里改 size/ttl；`size: 0` 关闭。生成的 overture JSON 带上 `routeCache`。IP 反污染仍每次现查。不传 `cacheSize`，不启用 DoQ/DoH3/health check。

### 验证

- 镜像构建见 Docker Build CI 记录。

## v2.0.18 (2026-09-30) — 修复查询日志归属地未生效

### 变更

1. **根因**：AdGuard Home v0.107.79 的 `make js-build` 编译的是 **`client_v2`**（SolidJS：时间/请求/状态/原因/客户端），v2.0.16 补丁打在已废弃的 `client/` 上，所以页面完全看不到归属地。
2. **修复**：UI 补丁改打 `client_v2`（表格「原因」后加「归属地」列、详情弹窗 A/AAAA 后跟 geo）。后端 `answer[].geo` 补丁不变。隐藏安装向导改为去掉 `client_v2` Menu 的 setup_guide。

### 验证

- 推送 `master` 触发 Docker Build；部署后查询日志应出现「归属地」列，详情如 `A: 172.67.147.11 (ttl=300) 美国 Cloudflare`。

## v2.0.19 (2026-10-20) — 依赖批量升级（Check Versions issue #4 驱动）

### 变更

1. **overture fork 2.6.0 → 2.6.1**：纯依赖季度刷新（quic-go / go-redis / client_golang / x/net 等批量升最新，govulncheck 0 可达漏洞），无配置字段、协议行为与 DNS 应答语义变化（MIGRATION.md 已核验）；ClearDNS 生成的 overture.json 无需适配。
2. **dnsproxy 0.85.0 → 0.86.0**：AdguardTeam 小版本升级，上游配置字段（listen-ports / bootstrap / upstream / fallback / all-servers / timeout）兼容，无 MIGRATION 破坏性变更。
3. **构建 SDK 全部升到最新稳定版**：Go 1.27.1 → 1.27.2、Node 24.21.0 → 24.22.0、Rust 1.98.1 → 1.99.1。
4. **routeCache 保持默认开启**（size 4096 / ttl 600，v2.0.17 起，仅缓存域名表分流决策，IP 反污染每次现查）。

### 验证

- 由 Check Versions workflow 巡检 issue #4（2026-10-19）驱动，全部为小版本升级，用户已决策；
- 推送 `master` 触发 Docker Build；WSL 冒烟：镜像内 `overture --version` / `dnsproxy --version` 版本核对 + 国内外解析测试。
## v2.1.0 (2026-11-07) — AdGuardHome 升级到 1.0.0-b.2（实验线转正）

### 变更

1. **AdGuardHome 0.107.79 → 1.0.0-b.2**：1.0 beta 线最新版（2026-11-05），稳定线仍为 0.107.80。三项定制全部保留并在 1.0 上重新适配：隐藏安装向导（`0001`）、querylog JSON 应答 `geo`（`0002`，1.0 上原样可用）、表格归属地列 + 详情回应归属地（`0003`，按 1.0 的 `client_v2` 重制，10 个文件）。
2. **Go 1.27.2 → 1.27.3**：AGH 1.0 的 `go.mod` / `Makefile` 锁定 `go1.27.3`，Dockerfile 使用 `GOTOOLCHAIN=local`，必须同版本。
3. **Node 24.22.0 → 26.13.0**：GHA 实测构建通过（run 42347163742，2 分 56 秒全绿）；前端仅构建期使用，最终镜像不含 Node。
4. **其余上游均为当前最新，未动**：Rust 1.99.1、Debian 13.7-slim、dnsproxy 0.86.0、overture 2.6.1。
5. **1.0 行为差异（后续排查注意）**：登录 API 字段 `username` → `name`（旧写法返回 403）；querylog 的 `question` 由数组变为对象；配置文件 schema 27→34 自动迁移（6 级）；查询日志 UI 重构——表格内「查询详情」浮层只含基础字段与跟踪器，应答归属地在点击行打开的详情弹窗「响应」区。
6. **CI 收口**：实验期临时 workflow `agh10-preview.yml`（推 `agh1.0-preview` tag）已删除，合入后沿用 `docker-build.yml`（master push 构建 `latest`）。

### 验证

- 构建：run 42345455537（Node 24.22.2）、42347163742（Node 26.13.0）均 success。
- 部署冒烟（WSL + 1ms 镜像，AGH 1.0 镜像）：启动日志 `AdGuard Home, version v1.0.0-b.2`、schema 迁移 27→34 全通过、`ipgeo` 双 xdb 加载（v4 11.1MB / v6 37.3MB）、`dnsproxy 0.86.0`、`Overture v2.6.1`；UDP 15353 四条查询（baidu/github/example/qq）全部应答。
- 定制验证：`/control/querylog` 应答含 `geo`（深圳 联通 / 美国 / 韩国 / 保定 联通）；页面无「设置向导」；表格含「归属地」列；行详情弹窗「响应」显示 `A: 172.66.147.243 (ttl=130) 美国`；页脚 `v1.0.0-b.2`。
- 登录 API 变更已实测：`{"username":...}` → 403，`{"name":...}` → 200（cookie `agh_session`）。
- Node 26 镜像的运行期冒烟未在本机完成（1ms 镜像站 digest 同步延迟），已由用户自测确认正常。

## v2.1.1 (2026-11-11) — overture 2.6.2 + Go 1.27.4 + 修复镜像内数据因层缓存而静默陈旧

### 变更

1. **overture fork 2.6.1 → 2.6.2**（fork 2026-11-11 发布）：coredns 1.14.7 → 1.15.0、quic-go 0.64.1 → 0.65.0、x/net 0.61.0 → 0.62.0（清 GO-2026-6860 / GO-2026-6866，均落在 `x/net/html`，本项目只 import `x/net/proxy`，模块级不可达）、x/sync 0.24.0 → 0.25.0。公开配置与 DNS 应答语义不变，ClearDNS 生成的 `overture.json` 无需适配。
2. **Go 1.27.3 → 1.27.4**（patch）：AGH 1.0.0-b.2 的 `go.mod` 只要求 `go 1.27.3` 下限，`GOTOOLCHAIN=local` 下 1.27.4 可满足；dnsproxy / overture 同阶段一并受益。
3. **修复构建链静默陈旧（v2.1.0 遗留缺陷）**：
   - **暴露的证据**：11-10 构建镜像（digest `sha256:a95b82d8…`）内 `ip2region_v4.xdb` 为 11122714 B / `46249ad1…`，等于上游 **2026-10-28 提交 6a276cc7**；上游 master（2026-11-09 `f8410adb`）为 11122742 B / `a12ad5ac…`。镜像内三张分流表 106223 / 165003 / 1694184 B 与 **11-07 提交 697d973** 完全一致，而当时 master（11-10）为 106214 / 164918 / 1694148 B。
   - **根因**：`docker-build.yml` 启用 gha 层缓存（`cache-from/cache-to: type=gha, mode=max`），而 ip2region、assets 两阶段在 `RUN` 里 `wget` 远程内容——网络响应不进层缓存键，Dockerfile 不变就一直复用 11-07 的旧层。此前"每日 assets 同步后重建即刷新 ip2region xdb"的结论不成立。
   - **修复**：ip2region 阶段新增 `ARG IP2REGION_CACHE`（CI 传构建日期强制失效）与真正可用的 `IP2REGION_V4` / `IP2REGION_V6` URL 覆盖；assets 阶段改为 `COPY` 仓库内已跟踪的 `.xz`（层缓存键随文件内容变化，同时去掉对 raw.githubusercontent 的构建期依赖）。
4. **补打 git tag `v2.1.0` / `v2.1.1`**：此前最新 tag 只有 `v2.0.18`，导致镜像内 `cleardns --version` 停留在 `v2.0.18-49-g…`，与 CHANGELOG 对不上；镜像版本号由 `git describe --tags` 生成，tag 必须在 CI checkout 之前就存在。
5. **镜像加 OCI 标签**：`org.opencontainers.image.revision=${BUILD_REVISION}`（CI 传 `github.sha`）、`title`、`source`，便于从镜像反查提交。

### 影响面

- 生产若在 11-07~11-10 期间拉取过 `latest`，其 AdGuardHome 归属地库为 **10-28 版**（差 1 次数据更新），分流表为 11-07 版（仅影响首启，运行后每日 cron 会重新下发覆盖）。升级到 v2.1.1 镜像即带 11-09 版 xdb 与当日分流表。

### 验证（2026-11-11 实测）

- **产物**：`docker.1ms.run/xiaoran05032/cleardns@sha256:d8080816737edd59cbb2b760d2000eb0af496d19dfefe1539adcec3fdf12c625`（Docker Hub `latest`，`last_updated 2026-11-11T06:49:35Z`），OCI 标签 `org.opencontainers.image.revision=751394f26897298a83013b0d3615fed5a9de518d`、`title=ClearDNS`、`source=https://github.com/xiaoran0503/ClearDNS`。
- **数据新鲜度**：`ip2region_v4.xdb` = 11122742 B / `a12ad5aca1277d67e525efcda531a20cc0d654ff4f087150d45bc17fca4bc260`（= 上游 `f8410adb` / 2026-11-09）；`ip2region_v6.xdb` = 37277813 B / `939f6b46bd2b8bec3cf7c5ceb8ba782266ae9b1f35b5ba7916700dec0b7506ed`。三张分流表 = 106214 / 164918 / 1694148 B，与 `751394f` 提交内文件逐字节一致。
- **组件版本**：`ClearDNS version v2.1.1-1-g751394f`、`Overture v2.6.2`、`dnsproxy version 0.86.0`、`AdGuard Home, version v1.0.0-b.2`；AGH 配置自动迁移 `yaml from=27 to=34`。
- **容器冒烟**（WSL docker，映射 15353 → 53/udp，挂载测试配置）：`Assets loading complete` → Domestic / Foreign / Overture / Crontab / AdGuardHome 全部 `running success`（PID 25/26/27/28/29）；`ipgeo: loaded … ip2region_v4.xdb (11122742 bytes)` 与 v6；`/etc/cleardns` 内 gfwlist / china-ip / chinalist = 7839 / 10307 / 134736 行。
- **解析实测**（`15353` 端口，UDP）：baidu.com `rcode=0 an=4`、qq.com `rcode=0 an=1`、example.com `rcode=0 an=2`、github.com `rcode=0 an=1`（20.205.243.166）。

## v2.1.2 (2026-12-23) — 上游依赖全套同步：SDK / Debian / dnsproxy / AdGuardHome 升至最新

### 变更

1. **AdGuardHome 1.0.0-b.2 → 1.0.3**（1.0 稳定线，2026-12-21 release；`1.1.0-b.x` 预发布线不跟踪）。含上游安全修复（配置文件信息泄露到 UI/日志）；`go.mod` 要求 `go 1.27.5`。三项定制在 1.0.3 上重新适配：
   - `0001`（隐藏 Setup Guide 菜单）：1.0.3 中 `referenceWrapper` 被包进 `<Show>` 组件，原补丁上下文漂移，已按 1.0.3 的 `client_v2/src/common/ui/Menu/Menu.tsx` 结构重制；
   - `0002`（querylog JSON 应答 `geo` 字段）：干净 apply（offset -7）；
   - `0003`（查询日志表格 / 详情弹窗 / 中英文文案归属地）：干净 apply（小 offset）。
2. **dnsproxy 0.86.0 → 0.87.1**：含上游 panic 防护类安全修复；本项目写入配置的字段（upstream / bootstrap / fallback / listen-ports / timeout / all-servers / cache / cache-size / cache-optimistic / ipv6-disabled / insecure）schema 未变，无需适配。
3. **构建 SDK 与基础镜像升至最新稳定**：
   - Debian `13.7-slim` → `13.8-slim`（trixie）；
   - Node `26.13.0` → `26.15.1-trixie`（LTS Lithium）；
   - Rust `1.99.1` → `1.100.1-trixie`；
   - Go `1.27.4` → `1.27.5-trixie`（对齐 AGH 1.0.3 的 `go 1.27.5` 下限，`GOTOOLCHAIN=local`）。
4. **未动**：overture fork `2.6.2`（已是 fork 最新）；cmake pip 约束 `>=4.2,<5`（最新 4.5.2 仍在区间内）。
5. **挂起项（本轮决策范围外）**：Rust crate semver 内锁文件更新（本机无 cargo 工具链，需 CI 环境生成）；reqwest 链（reqwest-middleware / reqwest-retry）与 toml 跨 major 升级需 API 评审；6 个 CI Actions major 版本升级待后续决策。

### 验证（2026-12-23 实测）

- **补丁适用性**：临时树解压 AGH `v1.0.3` 源码并叠加 `patches/adguardhome/overlay/`，`git apply --check` 0001（重制后）/ 0002 / 0003 全部退出 0；10 个补丁目标文件路径在 1.0.3 均存在。
- **CI 构建**：`docker-build.yml` run `51242000356`（#77，push `master`，`c8ad8af`）success，约 11m25s；镜像 `docker.1ms.run/xiaoran05032/cleardns:latest` digest `sha256:77e491a083fce7fd3936d446ce08d821cc86166604567a4a076bbb74b901622e`，OCI `org.opencontainers.image.revision=c8ad8affc5cc4ca6a4255ec4e573cf1ef22828dd`，镜像构建时间 2026-12-23 03:58:54Z。
- **组件版本**：`ClearDNS version v2.1.2`、`dnsproxy version 0.87.1`、`Overture v2.6.2`、`AdGuard Home, version v1.0.3`；AGH 配置自动迁移 `yaml from=27 to=35`（1.0.3 比 `1.0.0-b.2` 多一级迁移）。
- **进程与配置**：五进程全起（cleardns PID 1、dnsproxy 25/26、overture 27、crond 28、AdGuardHome 29）；`/etc/cleardns/domestic.json` / `foreign.json` 字段符合预期（all-servers、timeout `5s`、listen-ports 4053/6053、bootstrap/fallback/upstream）；AGH `upstream_dns=127.0.0.1:5353`、bootstrap/fallback `223.5.5.5` / `119.29.29.29`、bind `0.0.0.0`。
- **资源新鲜度**：分流表 gfwlist 7874 / china-ip 8235 / chinalist 133699 行，与仓库 `5f22494` 提交内文件逐行一致；ip2region v4 11124956 B / `6521281f…`、v6 37283723 B / `ff19d609…`（`IP2REGION_CACHE=20261223` 重新拉取）。
- **解析实测**（`15353` UDP）：baidu.com `rcode=0 an=4`、qq.com `rcode=0 an=1`、example.com `rcode=0 an=2`、github.com `rcode=0 an=1`。
- **定制验证**：`/control/querylog` 应答含 `geo`（github.com 韩国 Microsoft Corporation、example.com 美国×2、qq.com 深圳 联通、baidu.com 石家庄 移动 / 保定 联通 / 保定 电信 / 石家庄 移动）；前端 bundle 含归属地列渲染器与 `answer_geo_table_header` 列头；侧栏 Guide 菜单链接已移除（路由表保留 `io.Guide`，按设计仅隐藏入口）。详情弹窗归属地代码来自 0003 补丁，随前端编译通过；无头环境未做页面级点击复核。
- **镜像体积**：266MB（归属地双 xdb 占大头，见 §八遗留事项）。
