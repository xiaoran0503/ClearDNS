# Feature Specification: 国内外上游 DNS 组（dnsproxy）

**Feature Branch**: `004-upstream-dns-groups`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐 domestic/foreign 两组 dnsproxy 配置生成、启动参数与行为契约的规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 生成两组独立的 dnsproxy 配置 (Priority: P1)

`cleardns` 根据 `domestic` 与 `foreign` 配置段，分别生成 `/etc/cleardns/domestic.json` 与 `/etc/cleardns/foreign.json`，并各自启动一个 dnsproxy 进程监听本地 UDP/TCP 端口。

**Why this priority**: 两组上游是分流器的执行端，缺一不可。

**Independent Test**: 用默认配置与自定义配置分别启动，检查两份 JSON 与两个进程命令行、端口。

**Acceptance Scenarios**:

1. **Given** 默认配置，**When** 启动完成，**Then** 存在 `Domestic` 与 `Foreign` 两个进程，命令行均为 `dnsproxy --config-path=<file>`，工作目录 `/etc/cleardns/`。
2. **Given** `domestic.primary` 为 `[https://dns.alidns.com/dns-query]`、`fallback` 为 `[223.5.5.5,223.6.6.6]`、`bootstrap` 为 `[223.5.5.5]`，**Then** 生成的 `domestic.json` 含 `listen-ports:[4053]`、`upstream:[...primary]`、`fallback:[...]`、`bootstrap:[...]`。
3. **Given** 显式设置 `foreign.port=6054`，**Then** `foreign.json` 的 `listen-ports` 为 `[6054]`，且 `overture.json` 的 `Foreign` 地址同步为 `127.0.0.1:6054`。
4. **Given** `domestic.primary` 为空列表或未配置，**When** 加载，**Then** 致命退出并记录 `Domestic without primary dns server`。

---

### User Story 2 - 上游并发、超时与协议开关 (Priority: P1)

用户通过 `parallel`、`timeout`、`verify`、`ipv6` 控制多个上游的查询策略与证书/IPv6 行为。

**Why this priority**: 这些开关直接决定抗污染/延迟表现，是用户最常调整的字段。

**Independent Test**: 对每个布尔/超时字段构造配置，检查生成 JSON 的键出现与消失。

**Acceptance Scenarios**:

1. **Given** `parallel: true`（默认），**Then** 配置写出 `"all-servers": true`；`parallel: false` 时省略该键。
2. **Given** `timeout` 未配置，**Then** 生效值 5，配置写出 `"timeout": "5s"`；`timeout: 0` 时省略 `timeout` 键（回落 dnsproxy 内置默认）；`timeout: 10` 写出 `"10s"`。
3. **Given** `verify: false`，**Then** 写出 `"insecure": true`；`verify: true`（默认）时省略。
4. **Given** `ipv6: false`，**Then** 写出 `"ipv6-disabled": true`；`ipv6: true`（默认）时省略。

---

### User Story 3 - 可选的本地上游缓存配置 (Priority: P2)

默认缓存由 AdGuardHome 承担，但用户可以在 `cache` 段启用 dnsproxy 侧缓存作为替代或补充。

**Why this priority**: 默认关闭；仅在用户显式开启时影响行为。

**Independent Test**: 设置 `cache.enable: true`、`cache.size: 4194304`、`cache.optimistic: true` 检查两组生成 JSON。

**Acceptance Scenarios**:

1. **Given** `cache.enable: true`、`cache.size: 4194304`、`cache.optimistic: true`，**Then** 两份 dnsproxy 配置均含 `"cache": true`、`"cache-size": 4194304`、`"cache-optimistic": true`。
2. **Given** `cache.enable: false`（默认），**Then** 两份配置均不含 `cache`、`cache-size`、`cache-optimistic` 键，即 dnsproxy 不缓存。
3. **Given** `cache.enable: true` 且 `cache.optimistic: false`，**Then** 只写 `cache` 与 `cache-size`，不写 `cache-optimistic`。

### Edge Cases

- 端口加载时由 `dnsproxy_load` 再次校验 `(0, 65535]`，非法致命退出。
- `cache.size` 在配置文件中出现时必须位于 `(0, 1073741824]`；但若 `cache` 块完全省略、仅通过其他途径令 `enable` 为 true（例如配置文件只写 `cache: {enable: true}` 不写 size），内存 `size` 为 0，此时不会写出 `cache`/`cache-size` 键，dnsproxy 缓存实际不生效——这是现有代码行为。
- 列表字段为 `null` 等价空数组，生成 JSON 时为空数组 `[]`；`upstream` 为空会触发 `primary` 非空校验而致命退出。
- 上游地址支持明文 IP、`tls://`、`https://`、`quic://`、`sdns://` 等 dnsproxy 语法，ClearDNS 不解析其协议，只原样透传。
- dnsproxy 由上游项目维护（当前 0.86.0），ClearDNS 不修改其源码，只生成配置与守护进程。
- 调试模式下 dnsproxy 命令行追加 `--verbose`。
- dnsproxy 的加密协议能力、bootstrap 解析、fallback 触发策略由 dnsproxy 自身实现；本规格只约束透传字段。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: 必须为 domestic 与 foreign 各生成一份 JSON 到 `/etc/cleardns/domestic.json` 与 `/etc/cleardns/foreign.json`，分别以 `dnsproxy --config-path=domestic.json` 与 `--config-path=foreign.json` 在工作目录 `/etc/cleardns/` 启动。
- **FR-002**: 生成配置必须包含 `listen-ports: [<port>]`（domestic 默认 4053，foreign 默认 6053），端口必须在 `(0, 65535]`。
- **FR-003**: `primary` 列表必须映射为 `upstream` 数组；`bootstrap`、`fallback` 列表同名映射为数组；`primary` 为空时必须致命退出。
- **FR-004**: `parallel=true`（默认）时必须写 `all-servers: true`；`false` 时省略。
- **FR-005**: `timeout` 默认 5 秒，有效范围 `[0, 60]`；大于 0 时必须写字符串 `"<N>s"`，等于 0 时省略该键。
- **FR-006**: `verify=false` 时写 `insecure: true`，`true`（默认）时省略；`ipv6=false` 时写 `ipv6-disabled: true`，`true`（默认）时省略。
- **FR-007**: `cache.enable=true` 且 `cache.size>0` 时，两组配置必须写 `cache: true` 与 `cache-size: <size>`；`cache.optimistic=true` 时写 `cache-optimistic: true`；`cache.enable=false` 时三项全部省略。
- **FR-008**: 两组共享同一 `cache` 段配置；其余字段各自独立。
- **FR-009**: 调试模式下 dnsproxy 进程必须追加 `--verbose`。
- **FR-010**: `domestic`/`foreign` 段的 `port`/`timeout`/`ipv6`/`verify`/`parallel`/`bootstrap`/`fallback`/`primary` 解析与校验规则遵循 002 规格。

### Key Entities

- **dnsproxy 生成配置**：`listen-ports`、`upstream`、`bootstrap`、`fallback`、`all-servers`、`insecure`、`ipv6-disabled`、`timeout`、`cache`、`cache-size`、`cache-optimistic`。
- **Domestic / Foreign 组**：由各自端口、上游列表与全局缓存段组成的两个独立 dnsproxy 实例。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 默认配置启动后 `/etc/cleardns/domestic.json` 与 `foreign.json` 存在且为合法 JSON，`listen-ports` 分别为 `[4053]`、`[6053]`。
- **SC-002**: `timeout` 未配置时两份配置均含 `"timeout":"5s"`、`"all-servers":true`；`timeout: 0` 时 `timeout` 键消失；`parallel:false` 时 `all-servers` 键消失。
- **SC-003**: `cache.enable:false` 时两份配置均不出现任何缓存键；开启后两份均出现且数值一致。
- **SC-004**: 从 `:4053` 直接 UDP 查询任一 primary 可达的域名返回正常应答；从 `:6053` 查询返回正常应答，二者互不串口。

## Assumptions

- dnsproxy 自身对上游协议、fallback 条件、缓存语义、TTL 处理负责；ClearDNS 只负责配置生成与进程生命周期。
- 用户生产配置的国内外 primary/fallback 列表属于部署数据，不写入规格；默认值以 002 规格 FR-007 为准。
- `all-servers` 与 `timeout` 的语义以 dnsproxy 上游文档为准。

## Source Anchors (as-built)

- `src/applet/dnsproxy.c` — `dnsproxy_init`、`dnsproxy_config`、`dnsproxy_load`、`dnsproxy_dump`
- `src/loader/loader.c` — `load_domestic`、`load_foreign` 字段映射与缓存开关
- `src/loader/parser.c` — `upstream_parser`、`cache_parser` 范围校验
- `include/applet/dnsproxy.h` — 配置结构
- `include/constant.h.in` — `DOMESTIC_PORT`、`FOREIGN_PORT`
- `HANDOVER.md` — §四 dnsproxy ×2 行为说明