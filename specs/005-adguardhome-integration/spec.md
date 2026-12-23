# Feature Specification: AdGuardHome 集成与配置托管

**Feature Branch**: `005-adguardhome-integration`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐 AdGuardHome 进程启用/禁用、`AdGuardHome.yaml` 首次生成与合并策略、凭据与上游强制指向的规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 首次生成可用的 AdGuardHome 配置 (Priority: P1)

用户以默认配置首次启动。`cleardns` 创建 `/cleardns/adguard/` 并生成 `AdGuardHome.yaml`（含管理员账号、DNS 端口、缓存、EDNS、上游指向 overture），随后以 `--work-dir` 启动 AdGuardHome。

**Why this priority**: AdGuardHome 是查询入口（`:53`）与管理界面（`:80`），首次配置错误会导致 DNS 或管理页不可用。

**Independent Test**: 清空 `/cleardns/adguard/` 后启动容器，检查生成的 YAML 字段、登录页面与 DNS 应答。

**Acceptance Scenarios**:

1. **Given** `AdGuardHome.yaml` 不存在，**When** 启动加载，**Then** 以 `schema_version: 27` 为基底生成配置；`users` 仅包含 `{name: <adguard.username>, password: <bcrypt 哈希>}`。
2. **Given** 默认配置，**Then** `dns.port=53`、`dns.bind_hosts=["0.0.0.0"]`、`dns.upstream_dns_file=""`、`dns.bootstrap_dns=["223.5.5.5","119.29.29.29"]`、`dns.fallback_dns=["223.5.5.5","119.29.29.29"]`、`dns.edns_client_subnet.enabled=true`、`dns.cache_size=4194304`、`dns.cache_ttl_min=30`、`dns.cache_ttl_max=300`、`dns.cache_optimistic=true`。
3. **Given** 任意首次或已有配置，**Then** `dns.upstream_dns` 必须被改写为 `["127.0.0.1:<diverter.port>"]`，仅此一条。
4. **Given** 生成的配置，**When** 启动 AdGuardHome 进程，**Then** 命令行包含 `--no-check-update --work-dir /cleardns/adguard/ --port <adguard.port>`；调试模式下追加 `--verbose`。

---

### User Story 2 - 已有网页端配置优先，仅强制上游 (Priority: P1)

用户在 AdGuardHome 网页端修改过滤规则、缓存、上游之外的设置并重启容器。`cleardns` 必须保留这些修改，只覆盖 `dns.upstream_dns`，使主链路始终经过 overture。

**Why this priority**: 网页端是 AdGuardHome 的主要使用入口；若每次重启覆盖全部设置会丢失用户配置。

**Independent Test**: 修改 `AdGuardHome.yaml` 中 `cache_ttl_max`、`filtering` 等字段，重启后检查这些值保留、`upstream_dns` 仍指向 overture。

**Acceptance Scenarios**:

1. **Given** `AdGuardHome.yaml` 已存在，**When** 启动加载，**Then** 读取现有 YAML 并转换为 JSON，仅替换 `dns.upstream_dns` 后写回，其余字段（`users`、`dns.port`、`bind_hosts`、缓存、过滤规则、查询日志等）保持原值。
2. **Given** 网页端修改了用户名或密码（与 `cleardns.yml` 不一致），**When** 启动，**Then** 记录警告说明「网页端配置优先；删除 AdGuardHome.yaml 可重新应用 cleardns.yml 凭据」，不覆盖凭据。
3. **Given** 网页端修改了 `dns.port`（与 `cleardns.yml` 主 `port` 不一致），**When** 启动，**Then** 以现有 YAML 为准（不告警、不覆盖）；AdGuardHome 进程网页端口仍由 `--port <adguard.port>` 指定。
4. **Given** 已有 YAML 语法损坏无法转换，**When** 启动，**Then** 记录致命错误并退出（属于用户破坏配置的边缘场景，不尝试修复）。

---

### User Story 3 - 关闭 AdGuardHome 时的直通模式 (Priority: P2)

用户设置 `adguard.enable=false`，希望由 overture 直接对外提供 DNS 服务，不启动 AdGuardHome。

**Why this priority**: 面向低资源/纯分流部署；默认配置不启用此路径。

**Independent Test**: `adguard.enable: false` 启动，检查无 AdGuardHome 进程、overture 绑定主端口、`:80` 未监听。

**Acceptance Scenarios**:

1. **Given** `adguard.enable=false`，**When** 加载配置，**Then** `diverter.port` 被改写为主 `port` 并打印警告；不登记 AdGuardHome 进程；`:53`（或主 `port`）直接由 overture 应答。
2. **Given** `adguard.enable=true`，**When** 校验 AdGuardHome 配置，**Then** DNS 端口与网页端口均须在 `(0, 65535]`，用户名/密码不得为空，否则致命退出。
3. **Given** 密码仍为默认值 `cleardns`，**When** 加载，**Then** 记录警告建议生产环境修改，但继续启动。

### Edge Cases

- `adguard.port` 为 0、65536 或非数字类型时在 002 规格的解析阶段或 `adguard_load` 的 `check_port` 阶段致命退出。
- `adguard.username` 或 `adguard.password` 为空字符串时致命退出；两者必须在 YAML 中以字符串类型提供。
- 默认凭据 `admin/cleardns` 已知且被用户接受，不得因此阻断启动；文档与默认配置保持该值。
- 首次创建配置时，即使 `users` 中存在其他字段也只由 `cleardns` 写入单个管理员；bcrypt 哈希使用随机盐并在 debug 日志中输出的是哈希而非明文。
- 现有 YAML 缺少 `dns` 段时自动创建对象再写 `upstream_dns`；缺少 `users` 时不告警。
- AdGuardHome 1.0.0-b.2 启动时会把旧 schema（27）自动迁移到新版本（实测 27→34），此迁移由上游完成，`cleardns` 不手工改版本号。
- 已知限制：若 `AdGuardHome.yaml` 被用户改坏，重启会持续告警/失败并可能触发容器重启循环；不自动回退覆盖。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `adguard.enable` 默认为 true；为 true 时必须登记 `AdGuardHome` 受管进程，为 false 时必须跳过且不读写 `/cleardns/adguard/` 下的 `AdGuardHome.yaml`。
- **FR-002**: 启用时 `cleardns` 必须把 `dns.upstream_dns` 强制设为单元素数组 `["127.0.0.1:<diverter.port>"]`，无论配置是首次生成还是已存在。
- **FR-003**: 首次生成（文件不存在）必须写入：`schema_version: 27`、`users[0].name=adguard.username`、`users[0].password=bcrypt(adguard.password)`、`dns.port=<主 port>`、`dns.bind_hosts=["0.0.0.0"]`、`dns.upstream_dns_file=""`、`dns.bootstrap_dns` 与 `dns.fallback_dns` 均为 `["223.5.5.5","119.29.29.29"]`、`dns.edns_client_subnet.enabled=true`、`dns.cache_size=4194304`、`dns.cache_ttl_min=30`、`dns.cache_ttl_max=300`、`dns.cache_optimistic=true`。
- **FR-004**: 已有 `AdGuardHome.yaml` 时必须先经 `to_json` 解析为 JSON，仅替换 `dns.upstream_dns`，写回后其余字段保持现有值；解析失败必须致命退出。
- **FR-005**: 已有配置时如果 `users` 第一个用户的 `name` 与配置不同或 `password` 不匹配 bcrypt 校验，必须分别记录「网页端配置优先」警告；不得覆盖凭据。
- **FR-006**: 加载时必须校验 DNS 端口与网页端口在 `(0, 65535]`、用户名非空、密码非空，否则致命退出；密码等于 `cleardns` 时记录弱口令警告。
- **FR-007**: 生成的 `AdGuardHome.yaml` 路径必须为 `/cleardns/adguard/AdGuardHome.yaml`，目录不存在时自动创建。
- **FR-008**: AdGuardHome 进程必须运行在 `WORK_DIR` 下，命令行参数为 `--no-check-update --work-dir /cleardns/adguard/ --port <adguard.port>`，调试模式追加 `--verbose`。
- **FR-009**: 配置 dump 与加载 dump 中不得出现 AdGuardHome 明文密码。
- **FR-010**: AdGuardHome 的定制补丁与归属地功能由 006 规格约束；本规格只负责配置托管与进程启动。

### Key Entities

- **adguard_config**：enable、port（网页端口）、username、password。
- **AdGuardHome.yaml**：AdGuardHome 工作配置，`cleardns` 只管理首次默认值与 `dns.upstream_dns`。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 空 `/cleardns/adguard/` 启动后生成合法 YAML；使用配置中的用户名与密码可登录 `:80`，默认 `admin/cleardns` 可登录。
- **SC-002**: 对 `:53` 的 DNS 查询经由 AdGuardHome 转发到 `127.0.0.1:5353`（可在 overture 日志或 `upstream_dns` 字段核对）。
- **SC-003**: 修改网页端缓存 TTL 或过滤规则并重启容器后，这些值保持；`upstream_dns` 仍为 `["127.0.0.1:5353"]`。
- **SC-004**: `adguard.enable=false` 时无 `AdGuardHome` 进程，overture 绑定主端口并应答 DNS。
- **SC-005**: 默认口令场景日志中可检索到弱口令警告；debug 日志中检索不到明文密码。

## Assumptions

- AdGuardHome 版本为 1.0.0-b.2（beta 线），其 YAML schema、登录 API 字段（`name` 而非 `username`）、`/control/querylog` 结构差异属于上游行为；`cleardns` 只写 schema 27 基底，迁移交给 AdGuardHome。
- 用户已在网页端建立的配置视为权威；需要恢复 `cleardns.yml` 凭据时由用户删除 `AdGuardHome.yaml` 重新生成。
- AdGuardHome 以子进程方式运行，不触发 GPLv3 对主程序的传染，许可证说明见 README。

## Source Anchors (as-built)

- `src/applet/adguard.c` — `adguard_init`、`adguard_config`、`adguard_load`
- `src/loader/loader.c` — `load_filter`、AdGuardHome 关闭时的端口覆盖
- `src/loader/parser.c` — `adguard_parser`
- `src/bcrypt/`、`src/common/json.c` — bcrypt 哈希/校验、JSON 字段创建与替换
- `include/applet/adguard.h`、`include/constant.h.in` — 结构与默认凭据/端口
- `HANDOVER.md` — §四 AdGuardHome 行为与已知限制