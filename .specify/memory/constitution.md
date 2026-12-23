# ClearDNS Constitution

> 本宪法约束 ClearDNS 仓库内的规格、实现、构建链与运维变更。
> 版本：1.0.0 | 批准日期：2026-12-23 | 最后修订：2026-12-23

## Core Principles

### I. 配置单向派生，生成物不手改（NON-NEGOTIABLE）
`/cleardns/cleardns.yml`（或 `--config` 指定的 JSON/YAML/TOML）是用户意图的唯一入口。`domestic.json`、`foreign.json`、`overture.json`、`/var/spool/cron/crontabs/root` 均由 `cleardns` 在每次启动时重新生成并覆盖；`AdGuardHome.yaml` 只在首次创建时注入完整默认值，之后以网页端配置为准，但 `dns.upstream_dns` 每次启动都被强制改写为 `127.0.0.1:<diverter.port>`。任何排障或修复都必须回到上游配置或代码，不得把生成物当作持久配置来手改。

**理由**：容器重启会覆盖生成物，手改会在下次启动静默丢失；而 AdGuardHome 主链路一旦脱离 overture 分流就会直接暴露或污染解析。

### II. 固定请求链路与端口契约
DNS 请求必须沿 `客户端 → AdGuardHome:53 → overture:5353 → dnsproxy domestic:4053 / foreign:6053 → 加密上游` 流转。AdGuardHome 开启时，其上游必须且只能是 `127.0.0.1:<diverter.port>`；AdGuardHome 关闭时，`diverter.port` 被改写为主 `port`，由 overture 直接承接客户端查询。国内组与国外组是两套独立 `dnsproxy` 进程，各自生成配置、各自校验端口与 `primary` 非空；默认不在 dnsproxy 侧开启缓存，缓存由 AdGuardHome 承担。

**理由**：ClearDNS 的全部价值在于「分流 + 抗污染」；链路错位或双缓存会让分流语义失效、TTL 失真。

### III. 进程监督自愈且可优雅退出（NON-NEGOTIABLE）
`cleardns` 是 PID 1 级编排器，不参与 DNS 查询。所有子进程（Domestic、Foreign、Overture、Crontab、AdGuardHome）必须由同一进程表管理：子进程退出后自动重启，同批重启合并为一次 `RESTART_DELAY`（1s）节流；`waitpid` 返回 `ECHILD`（已被回收的幽灵槽位）同样按重启处理，不得让主服务退出；`SIGCHLD`、`SIGALRM` 处理器只允许设置 `volatile sig_atomic_t` 标志，实际回收/更新在主循环中、解除阻塞掩码后执行；收到 `SIGINT`/`SIGQUIT`/`SIGTERM` 时向全部子进程发送 `SIGTERM` 并阻塞等待后以退出码 0 结束。子进程必须 `setsid` 并设置父进程死亡信号 `SIGKILL`，只继承 `PATH`/`HOME`/`TZ`/`LANG`。

**理由**：历史上 SIGCHLD 处理器饿死主流程、幽灵槽位导致整服务退出都实际发生过；信号上下文里做复杂操作会引入不可复现的挂死。

### IV. 全部编译在 GitHub Actions，构建链只允许 Debian（NON-NEGOTIABLE）
所有二进制与最终镜像统一由 GitHub Actions 编译产出；本地不编译、不构建镜像，仅允许语法级检查（如 `gcc -fsyntax-only`）和用 `docker.1ms.run`（经 `wslc-mirror`）拉取产物做部署冒烟。构建链与最终运行时统一使用 Debian（`debian:13.7-slim`），不得回退到 Alpine。Go/Node/Rust/cmake 保持最新稳定版；dnsproxy、overture、AdGuardHome 及基础镜像的大版本升级必须先向用户汇报并由用户拍板，不得擅自升级。overture 由另一个会话/仓库维护，本仓库只消费其 tag，不直接修改该仓库。

**理由**：这是用户明确设定的最高优先级约束；本地网络与工具链不稳定，CI 直连官方源才能保证可复现。

### V. 版本矩阵固定、构建结果可追溯、远程内容必须可失效
Dockerfile 中的 `ARG`/`ENV` 版本矩阵是唯一版本事实来源，升级必须同步更新 `CHANGELOG.md` 与 `.github/scripts/check-versions.py` 能解析到的格式。镜像必须带 OCI 标签 `title`、`revision`（CI 传入 `github.sha`）、`source`；ClearDNS 版本号来自 `git describe --tags`，无 git 元数据时回退 `unknown`，发版必须「先推 tag，再推触发构建的提交」。任何构建期从网络抓取的远程内容（ip2region xdb）都必须带可失效的缓存键（`IP2REGION_CACHE`），分流资源则必须通过 `COPY assets/*.xz` 进入构建上下文而不是在 `RUN` 里联机下载。

**理由**：GHA 层缓存不把 `RUN` 内网络内容计入缓存键，v2.1.1 前曾出现「每日重建但 xdb 仍是旧版」；tag 晚于 checkout 会让镜像显示旧版本号。

### VI. 分流资源完整性与原子更新
内置分流资源从 `/assets.tar.xz` 解压到 `/cleardns/assets/`，仅在目标文件不存在时解压，不覆盖已有文件；运行期合并规则固定为「先写用户自定义规则，再追加资源文件内容」。增量更新按资产粒度全有或全无：单个资产的任一来源失败则整个资产保持旧文件不变；HTTP 必须校验 2xx 状态码、120s 超时、最多重试 2 次（共 3 次请求）；文本逐行 trim、去空行、按首次出现顺序去重；落盘必须先写 `.tmp` 再 `rename` 原子替换。更新成功后必须重建 `WORK_DIR` 的合并文件并重启 overture 使新规则生效。每日资源流水线必须保留质量闸门（行数下限）与「全部上游失败则拒绝写空文件」的退出约定；`assets.disable=true` 时同时关闭解压、cron 与运行期更新。

**理由**：分流表为空或被错误页覆盖会导致国内外分流完全错乱；半写入文件会让 overture 加载到截断规则。

### VII. 上游改动最小化、安全边界默认保守
对第三方组件（尤其 AdGuardHome）的定制只允许放在 `patches/adguardhome/`（`overlay/` 新文件 + `git/*.patch` 补丁），在构建期叠加并 `git apply`，不得把整棵上游源码纳入仓库，也不得在镜像里手改。配置校验失败必须 `log_fatal` 立即退出（端口越界、超时越界、缓存大小越界、crontab 表达式非法、缺少 `primary` 等）；写入 root crontab 前必须做 5 字段字符白名单校验并设置 `0600 root:root`；默认口令 `admin/cleardns` 只允许告警不得静默放行到日志以外的地方，日志与 debug dump 中密码必须脱敏为 `***`。配置即信任边界，不为了理论风险破坏现有兼容行为；但任何新增外部输入（URL、本地路径、cron、端口）都必须显式校验。

**理由**：ClearDNS 以 root 运行且直写 crontab，上游补丁越多越难跟随版本；保守的校验与脱敏是低成本、可验证的底线。

## 技术与部署约束

- 运行时基线：Debian 13.7-slim（trixie）；最终镜像仅包含 `cleardns`、`dnsproxy`、`overture`、`AdGuardHome`、`/assets.tar.xz`、`/usr/share/ip2region/*.xdb` 以及 `ca-certificates cron procps findutils xz-utils`。
- ClearDNS 主程序为 C99 + CMake（`>=4.2,<5`），动态链接 glibc 与 Rust 静态库 `libassets.a`、`libto_json.a`、`pthread dl m`；编译选项 `-Wall -Wextra -Werror`；`include/constant.h` 由 `constant.h.in` 经 CMake 生成，不入库。
- 配置格式支持 JSON/YAML/TOML（`to_json` 按 JSON → TOML → YAML 顺序尝试）；`.json` 后缀走原生 JSON 解析，其余走 Rust 转换。
- 工作目录：配置与用户可见持久化在 `EXPOSE_DIR=/cleardns/`；生成配置与合并后的分流表在 `WORK_DIR=/etc/cleardns/`；内置资源解压在 `ASSETS_DIR=/cleardns/assets/`；AdGuardHome 工作目录 `ADGUARD_DIR=/cleardns/adguard/`。
- 生产配置与 `docker-compose.yml` 不在本仓库内；本仓库不保存用户生产 `cleardns.yml`，也不提交 `src/target/release/lib*.a` 本地产物。
- 本地验证只做：`gcc -std=gnu99 -Wall -Wextra -Werror -fsyntax-only`（WSL）与拉取已发布镜像的容器冒烟（五进程存活、生成配置字段、`/etc/cleardns/*.txt` 行数、`:53`/`:5353`/`:4053`/`:6053` UDP 解析）。

## 开发与评审流程

1. **规格先行**：行为、配置项、构建链或工作流变更先落到 `specs/NNN-*/spec.md`（或新建下一编号），再进入实现；本仓库当前基线为 `Implemented baseline（按现有代码回填）`。
2. **先读代码再改**：涉及 C/Rust/Go 行为变更必须完整阅读对应源码后再动手；审查报告只作线索，以源码实测为准。
3. **文档同步**：每次迭代更新 `CHANGELOG.md`（版本 + 日期 + 变更 + 验证）；配置或运维行为变化同步更新 `README.md` / `HANDOVER.md`；规格与代码冲突时以代码为准并在同一变更订正规格。
4. **CI 与验证**：push master 触发 Docker Build；修改资源脚本须能通过 Update Assets 的 validate 闸门；涉及配置解析、端口、信号、资源更新的改动必须在本地冒烟中给出具体证据（容器内版本号、生成 JSON 字段、列表行数、实际解析结果）。
5. **保守处置**：已知遗留项（ac0.top 上游抽风、PTR 分流盲区、AdGuardHome beta 线、Node 26 自担风险、安全审查搁置项）不得在无用户确认时顺手改动；发现误报只记录不扩散。

## Governance

- 本宪法是仓库内规格、实现计划、代码评审与构建变更的最高约束；与历史文档（含 `README.md` 旧样例、`patches/adguardhome/README.md` 旧版本字样）冲突时，以本宪法与当前代码/`Dockerfile` 为准。
- 修订宪法必须说明变更理由、影响范围与迁移方式；版本号遵循语义化版本：破坏性治理变更升主版本，新增或实质性扩展原则升次版本，措辞澄清升补丁版本。
- 所有规格与计划在评审时必须核对是否违反本宪法；确需违反的，必须在计划中列出「违反项 / 为何必需 / 更简单方案为何不可行」。
- 规格基线与 as-built 的 `plan.md`/`research.md`/`data-model.md`/`contracts/`/`quickstart.md`/`tasks.md` 已随 001–009 生成；`tasks.md` 是验收与加固 backlog，不代表从零实现；`checklists/` 在具体评审立项时再按 Spec Kit 流程生成。

**Version**: 1.0.1 | **Ratified**: 2026-12-23 | **Last Amended**: 2026-12-23