# Feature Specification: DNS 分流器（Overture）配置与路由语义

**Feature Branch**: `003-dns-diversion-routing`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐 `overture.json` 生成、分流规则文件组织、双组上游与路由判定的规格，覆盖 `cleardns` 与 overture fork 之间的配置契约。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 按域名表选择国内组或国外组 (Priority: P1)

客户端域名查询到达 overture 后，按 `chinalist.txt`、`gfwlist.txt` 与 `china-ip.txt` 判定走国内组、国外组或双查后按 IP 归属选路。

**Why this priority**: 这是 ClearDNS「无污染解析」的核心逻辑；配置错位会导致全部域名误走某一组。

**Independent Test**: 从 `:5353`（AGH 开启时）或主端口（AGH 关闭时）发送 UDP 查询，分别用已知在 chinalist、gfwlist、两者皆无的域名观察日志与返回。

**Acceptance Scenarios**:

1. **Given** 域名命中 `chinalist.txt`，**When** 查询到达分流器，**Then** 只走国内组（`Domestic`），屏蔽国外组结果。
2. **Given** 域名命中 `gfwlist.txt`，**When** 查询到达分流器，**Then** 只走国外组（`Foreign`），屏蔽国内组结果。
3. **Given** 域名两张表均未命中，**When** 查询到达分流器，**Then** 并发查询国内组与国外组；国内组应答 IP 命中 `china-ip.txt` 则采纳国内组结果，否则采纳国外组结果。
4. **Given** 请求为未被任何规则覆盖的域名，**When** 两组都返回记录，**Then** 结果按 `china-ip.txt` 归属判定，不出现未定义行为。

---

### User Story 2 - 启动时生成 overture.json 契约 (Priority: P1)

`cleardns` 每次启动必须把 `cleardns.yml` 中的 diverter/domestic/foreign/reject/hosts/ttl 选项转换为 `/etc/cleardns/overture.json`，并让 overture 以该文件启动。

**Why this priority**: overture 不直接读 `cleardns.yml`，生成配置是唯一桥接。

**Independent Test**: 构造含自定义端口、route_cache、hosts、ttl、reject 的配置启动，检查生成的 `overture.json` 全部字段。

**Acceptance Scenarios**:

1. **Given** 默认配置，**When** 启动生成 `overture.json`，**Then** 包含：`bindAddress:":5353"`、`onlyPrimaryDNS:false`、`ipv6UseAlternativeDNS:false`、`alternativeDNSConcurrent:true`、`whenPrimaryDNSAnswerNoneUse:"alternativeDNS"`。
2. **Given** `domestic.port=4053`、`foreign.port=6053`，**Then** `primaryDNS` 唯一条目名称为 `Domestic`、地址 `127.0.0.1:4053`、协议 `udp`、超时 6、`ednsClientSubnet.policy="disable"`；`alternativeDNS` 唯一名称为 `Foreign`、地址 `127.0.0.1:6053`、其余同。
3. **Given** 配置了 `hosts`、`ttl`、`reject`，**Then** 分别写出 `/etc/cleardns/hosts.txt`、`/etc/cleardns/ttl.txt`，并在 `overture.json` 写入 `hostsFile.hostsFile="hosts.txt"`、`hostsFile.finder="regex-list"`、`domainTTLFile="ttl.txt"`、`rejectQType=[...]`。
4. **Given** 未配置 `hosts`/`ttl`/`reject`，**Then** `overture.json` 不包含 `hostsFile.hostsFile` 与 `domainTTLFile` 键，也不包含 `rejectQType`；`hostsFile` 对象仍保留且 `finder` 为 `regex-list`。

---

### User Story 3 - 路由缓存与调试启动 (Priority: P2)

高频域名分流结果可缓存，且调试模式能输出 overture 详细日志。

**Why this priority**: 性能优化与排障辅助，不改变正确性。

**Independent Test**: 修改 `diverter.route_cache` 检查生成字段；`--debug` 启动检查 overture 命令行。

**Acceptance Scenarios**:

1. **Given** 未配置 `route_cache`，**Then** `overture.json` 写出 `routeCache:{size:4096,ttl:600}`。
2. **Given** `diverter.route_cache.size=8192`、`ttl=300`，**Then** 生成对应值；`size`/`ttl` 为 0 也被原样写出，由 overture 解释。
3. **Given** 开启 debug/verbose，**When** 启动 overture，**Then** 命令行追加 `-v`；否则仅 `-c overture.json`。
4. **Given** 启动 overture，**Then** 工作目录为 `/etc/cleardns/`，可解析相对文件名 `overture.json`、`chinalist.txt`、`gfwlist.txt`、`china-ip.txt`。

### Edge Cases

- `overture_load` 校验端口必须在 `(0, 65535]`；`timeout` 固定为常量 `DIVERTER_TIMEOUT=6`，为 0 时致命退出（当前配置不可把它设为 0）。
- `ipNetworkFile.alternative` 固定为 `/dev/null`，`domainFile` 的 `primary`/`alternative` 固定为 `chinalist.txt`/`gfwlist.txt`；`china-ip.txt` 只作为国内 IP 二次校验表，不用于决定首次分流组。
- `domainFile.matcher` 固定 `suffix-tree`；`ednsClientSubnet.policy` 两组均固定 `disable`。
- `diverter.port` 在 `adguard.enable=false` 时被改写为主 `port`（见 002 规格），`overture.json` 的 `bindAddress` 随之变化，而 `primaryDNS`/`alternativeDNS` 地址仍指向 4053/6053。
- 规则文件不存在或为空时 overture 行为由上游决定；`cleardns` 在 assets 未禁用时会解压内置资源并合并（见 007 规格）；`assets.disable=true` 时只写用户自定义规则（可为空文件）。
- 分流错误/解析失败表现为 DNS 查询超时或 SERVFAIL，需按 009 假设区分上游故障。
- overture 由独立 fork 仓库维护（当前 v2.6.2），本仓库只生成配置，不实现路由算法，也不直接修改该仓库。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `cleardns` 必须把 diverter 配置生成为 JSON 写入 `/etc/cleardns/overture.json`，并以 `overture -c overture.json` 在工作目录 `/etc/cleardns/` 启动。
- **FR-002**: `bindAddress` 必须为 `:<diverter.port>`；端口必须在 `(0, 65535]`。
- **FR-003**: 配置必须固定 `onlyPrimaryDNS=false`、`ipv6UseAlternativeDNS=false`、`alternativeDNSConcurrent=true`、`whenPrimaryDNSAnswerNoneUse="alternativeDNS"`，以保证双组并发与主组无应答回落备组。
- **FR-004**: `primaryDNS` 必须包含唯一 `Domestic` 条目：`address=127.0.0.1:<domestic.port>`、`protocol=udp`、`timeout=6`、`ednsClientSubnet.policy="disable"`；`alternativeDNS` 必须包含唯一 `Foreign` 条目：`address=127.0.0.1:<foreign.port>`、其余字段相同。
- **FR-005**: `domainFile` 必须固定 `primary="chinalist.txt"`、`alternative="gfwlist.txt"`、`matcher="suffix-tree"`；`ipNetworkFile` 必须固定 `primary="china-ip.txt"`、`alternative="/dev/null"`。
- **FR-006**: `routeCache` 必须始终写入，取 `diverter.route_cache.size`（默认 4096）与 `ttl`（默认 600）。
- **FR-007**: 当 `hosts` 列表非空时，必须写入 `/etc/cleardns/hosts.txt`（每项一行）并在 `overture.json` 写 `hostsFile.hostsFile="hosts.txt"` 与 `hostsFile.finder="regex-list"`；为空时只写 `finder`。
- **FR-008**: 当 `ttl` 列表非空时，必须写入 `/etc/cleardns/ttl.txt` 并写 `domainTTLFile="ttl.txt"`；为空时不写该键。
- **FR-009**: 当 `reject` 列表非空时，必须写 `rejectQType` 数字数组；为空时不写该键。
- **FR-010**: 路由语义必须保持：chinalist 命中 → 仅国内组；gfwlist 命中 → 仅国外组；都未命中 → 并发双组，国内组 IP 命中 `china-ip.txt` 采纳国内组，否则采纳国外组。
- **FR-011**: 自定义 `diverter.gfwlist`、`diverter.china-ip`、`diverter.chinalist` 必须写入对应 `WORK_DIR` 规则文件；assets 未禁用时在运行时或启动期把 `/cleardns/assets/` 的资源内容追加在其后（见 007 规格）。
- **FR-012**: 调试模式下 overture 必须带 `-v` 参数启动。
- **FR-013**: 资源更新完成后必须通过重启 overture 使新规则生效（由 007 规格的更新流程触发）。

### Key Entities

- **overture.json**：`bindAddress`、`primaryDNS[]`、`alternativeDNS[]`、`ipNetworkFile`、`domainFile`、`routeCache`、`hostsFile`、`domainTTLFile`、`rejectQType` 等字段的生成配置。
- **分流资源**：`chinalist.txt`（国内域名，约 13.5 万条）、`gfwlist.txt`（被墙域名，约 7800 条）、`china-ip.txt`（国内 IP 段/CIDR，约 1 万条）。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 任意合法配置启动后，`/etc/cleardns/overture.json` 可被 `python -m json.tool` 等 JSON 解析器无错解析，且必填字段齐全。
- **SC-002**: 默认配置下 `overture.json` 的 `routeCache` 为 4096/600，双组地址为 `127.0.0.1:4053` 与 `127.0.0.1:6053`，`bindAddress` 为 `:5353`。
- **SC-003**: `hosts`/`ttl`/`reject` 配置能分别反映为对应文件与字段；未配置时对应可选键不出现。
- **SC-004**: 冒烟中 `baidu.com` 等国内域名经国内组返回正确记录，`example.com`/`google.com` 等经国外组或双查返回正确记录（RTT 与结果以容器内 UDP 实测为准）。
- **SC-005**: `adguard.enable=false` 时对主端口 `:53` 的 UDP 查询直接由 overture 应答，`:5353` 不再绑定。

## Assumptions

- overture fork 的路由实现与配置字段兼容性由 `xiaoran0503/overture` 维护方保证；本规格只约束 ClearDNS 生成的配置内容与已知路由语义。
- `china-ip.txt` 同时包含 IPv4 与 IPv6 CIDR（见 009 规格的生成脚本）。
- 当前生产配置的 primary/fallback 上游列表属于用户数据，不在本规格中固化；本规格只约定结构。
- 已知 PTR 反查不在 chinalist 导致走国外组属于 overture 规则数据盲区，记录在 `HANDOVER.md`，不在本规格的修复范围。

## Source Anchors (as-built)

- `src/applet/overture.c` — `overture_init`、`overture_config`、`overture_load`
- `src/loader/loader.c` — `load_diverter`：自定义规则写入、内置资源解压与合并、reject 透传
- `src/loader/parser.c` — `diverter_parser`：端口与 `route_cache` 校验
- `include/constant.h.in` — `DIVERTER_PORT`、`DIVERTER_TIMEOUT`、`ROUTE_CACHE_SIZE/TTL`、资源文件名
- `README.md` — 分流语义与资源说明
- `.github/workflows/update-assets.yml`、`assets/*.py` — 规则数据来源（见 009 规格）