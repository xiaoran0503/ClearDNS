# Research: AdGuardHome 集成（as-built）

## Decision 1: 首次生成用内置 JSON 模板，已有则 YAML→JSON→YAML

- **Decision**: 新文件时直接写 `schema_version:27` 的完整 JSON 结构并序列化为 YAML；已有文件时先经 Rust `to_json` 解析成 JSON，只改 `dns.upstream_dns` 再写回 YAML。
- **Rationale**: 新环境开箱即用（含缓存、EDNS、DNS 端口与管理员）；已有环境保留网页端全部改动，避免升级覆盖用户配置。
- **Alternatives considered**: 每次按 cleardns.yml 全量重建（网页端配置丢失，不可接受）；只生成最小字段让 AGH 补默认（无法保证缓存/EDNS/绑定地址符合预期）。

## Decision 2: `upstream_dns` 每次强制为 overture 本地地址

- **Decision**: 无论新建还是已有配置，最终 `dns.upstream_dns` 都替换为单元素 `["127.0.0.1:<diverter.port>"]`。
- **Rationale**: 确保所有查询经过 overture 分流；网页端即使改了上游，重启后也会被拉回，防止绕过分流造成污染。
- **Alternatives considered**: 尊重网页端上游（会破坏分流主链路，不可接受）；多条上游（不需要）。

## Decision 3: 凭据只影响首次生成；网页端修改为准并告警

- **Decision**: 已存在 YAML 时若 `users[0].name` 或密码 bcrypt 校验与配置不一致，分别 warn 提示「网页端优先，删除 AdGuardHome.yaml 可重置」，不写入。
- **Rationale**: AdGuardHome 网页端改密后哈希变化是正常操作；静默忽略容易困惑，强覆盖则丢失网页端修改。
- **Alternatives considered**: 强制以 cleardns.yml 为准（网页端改密立即被回滚）；完全静默（用户困惑于 CONFIG 里密码为何不生效）。

## Decision 4: 默认弱口令允许但告警

- **Decision**: 用户名/密码非空硬校验；密码等于 `cleardns` 时打印弱口令警告但继续启动。
- **Rationale**: 保持开箱即用与与现有部署兼容；默认凭据已在文档中公开，静默放行风险更高。
- **Alternatives considered**: 默认强随机密码（首次登录需要看日志找密码，体验差）；拒绝启动（破坏开箱即用）。

## Decision 5: 新配置字段以 schema 27 为基底

- **Decision**: 写入 `schema_version:27`、`dns.bind_hosts=["0.0.0.0"]`、`upstream_dns_file=""`、bootstrap/fallback 均为 `223.5.5.5,119.29.29.29`、`edns_client_subnet.enabled=true`、`cache_size=4194304`、`cache_ttl_min=30/max=300/optimistic=true`、`users[0].name/password`。
- **Rationale**: 匹配 AGH 1.0.0-b.2 可自动迁移的旧版 schema；实测启动后迁移到 34，字段生效。
- **Alternatives considered**: 直接写 schema 34 完整结构（随 AGH 版本变化快，升级即需重写模板）；不指定 schema（AGH 拒绝或自行猜测）。

## Decision 6: 端口/凭据校验在 `adguard_load`

- **Decision**: DNS 端口与网页端口 `(0,65535]`；username/password 非空；不合法 `log_fatal`。不额外校验网页端 dns.port 与配置 port 的一致性。
- **Rationale**: 避免多一份「配置 vs 网页端」冲突规则；日志/文档已告知网页端优先。
- **Alternatives considered**: 启动时比对并告警（增加噪音，且网页端改端口是合法操作）。

## 未决/已知事项

- 已有 YAML 语法损坏时启动失败并触发重启循环，无自动回退/备份。
- `adguard.port` 与主 `port` 同为 0/65536 等错误在 002 或 005 均可拦截，需保证错误信息一致。
- AGH beta 线的 `users` 字段已从 `username` 改为 `name`，模板与校验已按新版实现，升级需回归。