# ClearDNS 规格索引（As-Built Baseline）

本目录是在 **2026-12-23** 为已有 `ClearDNS` 仓库回填的第一版规格基线，使用 Spec Kit（`.specify/` + `.agent/commands/speckit.*.md`）组织。规格描述**系统现在做什么、如何验收**，不描述代码风格；每个规格末尾的 `Source Anchors (as-built)` 列出对应的代码事实来源。

- 项目宪法：`.specify/memory/constitution.md`
- 仓库说明：`README.md`
- 维护交接权威：`HANDOVER.md`
- 迭代记录：`CHANGELOG.md`

## 规格清单

| 编号 | 规格 | 范围 | 关键验收点 |
| --- | --- | --- | --- |
| 001 | [编排器启动与进程监督](001-orchestrator-and-process-supervision/spec.md) | `cleardns` PID 1 启动顺序、CLI/环境变量、进程表、SIGCHLD/SIGALRM 标志、自动重启、优雅退出与退出码 | 五进程拉起、杀子进程自愈、ECHILD 幽灵槽位重启、SIGTERM 全退且退出码 0 |
| 002 | [配置加载、默认值与校验](002-configuration-and-validation/spec.md) | YAML/TOML/JSON 配置、首次默认文件生成、内存默认值、字段范围校验、AGH 关闭端口改写、dump 脱敏 | 默认文件内容、越界致命退出、类型校验、密码脱敏、三格式等价 |
| 003 | [DNS 分流器（Overture）配置与路由语义](003-dns-diversion-routing/spec.md) | `overture.json` 全部字段、双组 UDP 地址、hosts/ttl/reject 透传、route_cache、chinalist/gfwlist/china-ip 路由判定 | 生成 JSON 字段齐全、三表命中规则、可选键出现/省略、调试 `-v` |
| 004 | [国内外上游 DNS 组（dnsproxy）](004-upstream-dns-groups/spec.md) | `domestic.json`/`foreign.json` 字段映射、timeout/all-servers/insecure/ipv6-disabled、可选缓存、primary 非空校验 | 字段出现与省略边界、timeout `"Ns"`、cache 开关、端口透传 |
| 005 | [AdGuardHome 集成与配置托管](005-adguardhome-integration/spec.md) | `AdGuardHome.yaml` 首次生成（schema 27 + bcrypt 用户 + 缓存/EDNS 默认）、已有配置仅强制 `upstream_dns`、凭据警告、关闭时直通 | 首次字段完整、upstream 单条指向 overture、网页端修改保留、弱口令警告 |
| 006 | [AdGuardHome 定制补丁与查询日志归属地](006-adguardhome-customization/spec.md) | overlay `internal/ipgeo` + 3 个 git patch、xdb 构建期下载与缓存失效键、A/AAAA 应答 geo 字段与 UI 展示 | `git apply` 成功、`answer[].geo` 格式、私有/保留地址为空、xdb 缺失降级 |
| 007 | [分流资源加载、定时更新与合并](007-asset-lifecycle-and-updates/spec.md) | `/assets.tar.xz` 解压、自定义+内置合并、root crontab 生成与校验、SIGALRM 更新、Rust 抓取/重试/状态码/去重/原子写、overture 重载 | 合并顺序与行数、cron 非法拒绝、单源失败保留旧文件、`.tmp` 原子替换 |
| 008 | [容器镜像构建与发布流水线](008-build-and-release-pipeline/spec.md) | Dockerfile 多阶段、版本矩阵、UPX、OCI 标签、ip2region/assets 缓存失效键、Docker Build 触发/标签/并发 | 版本输出、镜像内容清单、忽略路径不构建、`IP2REGION_CACHE` 失效 |
| 009 | [分流资源自动生成与依赖版本巡检工作流](009-repository-automation-workflows/spec.md) | Update Assets 三脚本来源与过滤、行数闸门、xz 压缩与提交；Check Versions 版本对比、job summary、去重 issue 与降级 | 行数阈值、全源失败中止、issue 去重、403 降级不失败 |

## 系统边界与跨规格关系

```text
                   cleardns.yml（002 配置）
                          │ 启动时生成（单向覆盖）
        ┌─────────────────┼──────────────────────┬─────────────────────┐
        ▼                 ▼                      ▼                     ▼
  domestic.json     overture.json         foreign.json         AdGuardHome.yaml
   （004 契约）      （003 契约）            （004 契约）          （005 托管，仅 upstream 强制）
        │                 │                      │                     │
        ▼                 ▼                      ▼                     ▼
   dnsproxy         overture fork         dnsproxy            AdGuardHome + 006 补丁/ipgeo
   :4053            :5353（或主端口）      :6053               :53 DNS / :80 管理
        ▲                 ▲                      ▲                     ▲
        └───── 007 资源合并（WORK_DIR/*.txt）───┴──── 001 进程监督（子进程自愈/优雅退出）
                          ▲
             009 Update Assets（GHA 每日）→ assets/*.txt(.xz) → 008 Docker Build
```

- **001 是骨架**：所有子进程由它拉起与重启；007 的更新跑在它的主循环，更新后借 `pgrep overture | xargs -r kill` 让 001 重启 overture。
- **002 是唯一输入**：003/004/005/007 的字段都来自 002 的解析结果；`adguard.enable=false` 会把 `diverter.port` 改写成主 `port`，同时影响 003 与 005。
- **003 与 004 的端口互相耦合**：003 的 `primaryDNS`/`alternativeDNS` 地址取 004 的两组端口；005 强制 `upstream_dns` 取 003 的端口。
- **006 是 005 的扩展面**：依赖 008 构建期下载的 xdb；`IP2REGION_CACHE`（构建参数）与运行环境变量 `IP2REGION_V4/V6`（文件路径）同名但阶段不同。
- **007 的数据来自 009**：009 每日产出 `assets/*.txt(.xz)`；008 构建时从仓库内 `.xz` 打包 `/assets.tar.xz`，运行期 007 解压并与用户自定义规则合并。
- **008 与 009 的联动**：Update Assets 成功完成经 `workflow_run` 触发 Docker Build；仅改 `assets/**` 的提交不直接触发 push 构建。

## 需求追踪（规格 → 实现 → 验证方式）

| 规格 | 主要实现锚点 | 现有验证 |
| --- | --- | --- |
| 001 | `src/cleardns.c`、`src/utils/process.c`、`include/constant.h.in` | 容器冒烟：五进程存活、kill 子进程观察重启、`SIGTERM` 退出；无自动化测试 |
| 002 | `src/loader/parser.c`、`config.c`、`default.c`、`loader.c`、`src/to-json/` | Rust `to-json` 单元测试（`cargo test`，需编译环境）；配置边界靠冒烟 |
| 003 | `src/applet/overture.c`、`loader/loader.c` | 容器内检查 `/etc/cleardns/overture.json` 与 UDP 解析结果；overture fork 自身测试在另一仓库 |
| 004 | `src/applet/dnsproxy.c`、`loader/loader.c` | 容器内检查两份 JSON、`:4053`/`:6053` UDP 实测 |
| 005 | `src/applet/adguard.c`、`src/bcrypt/`、`loader/loader.c` | 冒烟：登录管理页、查询日志、`AdGuardHome.yaml` 字段与重启保留；无自动化测试 |
| 006 | `patches/adguardhome/`、`Dockerfile` ip2region 阶段 | 构建日志 `git apply`；`internal/ipgeo/format_test.go` 随 AGH 构建；冒烟查 `answer[].geo` |
| 007 | `src/utils/assets.c`、`src/applet/crontab.c`、`src/assets/` | Rust `assets` 测试（含网络用例）；冒烟：规则行数、cron 触发后 overture 重启 |
| 008 | `Dockerfile`、`CMakeLists.txt`、`.github/workflows/docker-build.yml` | GHA 构建结果 + 镜像内版本/哈希核对 + WSL 冒烟；本地不构建 |
| 009 | `.github/workflows/update-assets.yml`、`check-versions.yml`、`assets/*.py`、`.github/scripts/check-versions.py` | Actions 运行日志与 job summary；无本地单测 |

**已知覆盖缺口**：仓库没有统一的自动化测试入口（Rust 单元测试需构建环境且部分网络用例依赖公网）；部署用 `docker-compose.yml` 与生产 `cleardns.yml` 不在仓库内；`patches/adguardhome/README.md` 的版本字样落后于 Dockerfile；`README.md` 仍保留上游阶段的多镜像源说明与旧样例值；这些属于文档/运维边界，未单独设规格。

## 使用约定

- **状态**：九份规格均为 `Implemented baseline（按现有代码回填）`，约束当前已实现行为，不是待开发需求。
- **冲突处理**：若代码、生成物或 CI 与历史文档不一致，以当前代码与 `Dockerfile` 实测为准，并在改代码的同一个变更中同步更新规格与文档。示例：`assets.cron` 代码默认为 `0 5 * * *` 而非 README 样例的 `0 4 * * *`；AGH 补丁实际目标版本为 `1.0.0-b.2` 而非 `patches/adguardhome/README.md` 顶部写的 `0.107.79`。
- **后续工作**：九份规格均已配套 as-built 的 `plan.md`、`research.md`、`data-model.md`、`contracts/`、`quickstart.md` 与 `tasks.md`；其中 `tasks.md` 是「核对现有实现 / 补可重复验证 / 收敛文档漂移」的验收 backlog，未勾选不代表功能未实现。新功能/重构立项时新建 `010-*`，再执行 `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`。
- **变更纪律**：修改规格时必须保留 `User Scenarios & Testing`、`Requirements`、`Success Criteria` 三个强制章节；结构遵循 `.specify/templates/spec-template.md`；同时核对是否违反 `.specify/memory/constitution.md`。