# Research: Overture 配置与路由语义（as-built）

## Decision 1: 只做「配置翻译器」，不改 overture

- **Decision**: ClearDNS 生成 overture.json 并守护进程，所有匹配/选路行为由 `xiaoran0503/overture` fork v2.6.2 实现。
- **Rationale**: 保持上游可替换、避免维护 Go DNS 引擎；已有 fork 提供所需 `routeCache`、`suffix-tree`、`rejectQType` 与双组语义。
- **Alternatives considered**: 在 ClearDNS C 代码里实现路由（重复造轮子、性能与协议栈维护成本高）；直接改官方 overture（无上游控制权，fork 已解决）。

## Decision 2: 固定 Overture 配置骨架，只开放必要字段

- **Decision**: 固定 `onlyPrimaryDNS=false`、`ipv6UseAlternativeDNS=false`、`alternativeDNSConcurrent=true`、`whenPrimaryDNSAnswerNoneUse="alternativeDNS"`、`matcher="suffix-tree"`、EDNS `disable`、`timeout=6`、`alternative` IP 文件 `/dev/null`。用户可调字段仅端口、route_cache、三列表、hosts/ttl/reject。
- **Rationale**: 这些开关是 ClearDNS「双组并发 + 按归属地选路」契约的一部分，开放会增加误配面；固定值覆盖绝大多数部署。
- **Alternatives considered**: 全部透传（需要维护大量上游字段与校验）；暴露部分（无实际需求）。

## Decision 3: 规则分文件，内置资源追加式合并

- **Decision**: 用户自定义列表写 `WORK_DIR` 同名文件，assets 启用时再把 `/cleardns/assets/<file>` 追加到末尾；overture 只读相对文件名。
- **Rationale**: 用户规则优先级高（suffix-tree 匹配时先出现的规则生效）；更新内置资源后无需重建整表，重置+追加即可。
- **Alternatives considered**: 运行时内存合并（需要 overture 改接口）；直接把内置覆盖自定义（用户规则失效）。

## Decision 4: routeCache 显式写出，允许 0

- **Decision**: 始终生成 `routeCache:{size,ttl}`，默认 4096/600；对 0 不做特殊处理，由 overture 解释。
- **Rationale**: 默认缓存可显著降低重复域名延迟；显式写入避免依赖 overture 默认值变化。
- **Alternatives considered**: 仅非默认时写出（给上游默认值留漂移空间）。

## Decision 5: 可选键按「空则省略」

- **Decision**: `hostsFile.hostsFile`、`domainTTLFile`、`rejectQType` 只有对应列表非空才写出；`hostsFile.finder` 始终写 `regex-list`。
- **Rationale**: 避免让 overture 加载不存在的空文件或空 reject 列表；语义清晰。
- **Alternatives considered**: 总是写路径并创建空文件（多两个空文件写入，且部分 overture 版本对空文件处理不一致）。

## Decision 6: 调试参数 `-v`

- **Decision**: debug/verbose 模式给 overture 追加 `-v`。
- **Rationale**: 排障需要看匹配与双组查询细节。
- **Alternatives considered**: 改用配置文件 log level（当前 overture 参数即为 `-v`）。

## 未决/已知事项

- PTR 反查不在 chinalist 走向国外组，属规则数据盲区，记录在 `HANDOVER.md`。
- 规则文件存在性依赖 007 解压/合并；assets 禁用且无自定义规则时产生空文件，overture 行为由上游决定。
- `overture_load` 对 `timeout==0` 致命退出，但 timeout 为固定常量 6，配置层无法触发。