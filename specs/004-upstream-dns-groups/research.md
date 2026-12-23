# Research: 国内外上游 DNS 组（as-built）

## Decision 1: 两个独立 dnsproxy 进程，而非一个进程多上游

- **Decision**: Domestic 与 Foreign 各自一个 dnsproxy 实例、各自端口、各自配置。
- **Rationale**: overture 需要按组分别指向 `127.0.0.1:<port>`；隔离后某组配置/故障/重启不影响另一组进程表槽位。
- **Alternatives considered**: 单 dnsproxy 多 listen-port + 不同 upstream（dnsproxy 无法按端口分流上游）；在 dnsproxy 前自研代理（重复轮子）。

## Decision 2: 默认省略布尔默认键，保留上游默认语义

- **Decision**: 只有非默认时才写出 `insecure`（verify=false）、`ipv6-disabled`（ipv6=false）、`all-servers`（parallel=true 时写出）、`cache*`（cache.enable 且有 size）；`timeout=0` 省略。
- **Rationale**: 生成 JSON 精简且跟随 dnsproxy 默认值；`all-servers` 默认 true 需显式开启，符合"并发查询抗污染"预期。
- **Alternatives considered**: 全部显式写出（与上游默认耦合，升级可能语义漂移）；全部缺省（并行查询默认行为不明确）。

## Decision 3: 共享 `cache` 段，仅 enable 时生效

- **Decision**: `cache.enable=true` 时才把 `size`/`optimistic` 复制到两组；`enable=false` 时两组 `cache=0/optimistic=false`，不输出任何缓存键。
- **Rationale**: ClearDNS 默认由 AdGuardHome 承担缓存，避免两级缓存 TTL 叠加；需要时可显式开启。
- **Alternatives considered**: 默认在 dnsproxy 开缓存（与 AGH 缓存重复、绕过 AGH 统计）；仅一组缓存（用户无法配置且语义奇怪）。

## Decision 4: `primary` 非空硬校验与端口校验

- **Decision**: `dnsproxy_load` 对 `port` 再查 `(0,65535]`；`primary` 数组长度为 0 时 `log_fatal("Domestic without primary dns server")`（名称随组）。
- **Rationale**: dnsproxy 无上游时启动即无效或行为不可预期；提前失败给明确日志。
- **Alternatives considered**: 允许空并交由 dnsproxy 报错（错误信息不直观）；自动回填公共 DNS（覆盖用户意图）。

## Decision 5: 透传上游字符串，不解析协议

- **Decision**: `upstream`/`bootstrap`/`fallback` 数组按原字符串写出，支持 dnsproxy 的明文 IP、`tls://`、`https://`、`quic://`、`sdns://` 等。
- **Rationale**: 协议支持范围由 dnsproxy 决定，ClearDNS 不重复实现校验；用户可自由组合。
- **Alternatives considered**: C 侧校验 URL（需维护协议清单且易误杀新协议）。

## Decision 6: 调试 `--verbose`

- **Decision**: debug/verbose 模式给 dnsproxy 追加 `--verbose`。
- **Rationale**: 排障需看上游请求细节。
- **Alternatives considered**: 通过配置控制（dnsproxy 无对应配置字段）。

## 未决/已知事项

- `cache: {enable: true}` 不写 `size` 时 `size=0`，导致不输出缓存键（见 spec Edge Cases）。是否有必要在 parser 中对 `enable && size==0` 告警，待用户决定。
- `timeout` 对 `parallel: true` 多上游的具体行为依赖 dnsproxy 0.87.1 语义。