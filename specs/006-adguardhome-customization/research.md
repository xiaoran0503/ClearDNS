# Research: AdGuardHome 定制补丁与归属地（as-built）

## Decision 1: overlay 新文件 + 最小 git patch，而不是 fork 整棵树

- **Decision**: 新包 `internal/ipgeo` 与前端组件以 overlay 文件复制进 AGH 源码；对既有文件的修改以 `git diff` 形式存为 `0001`~`0003` patch，构建时 `git apply`。
- **Rationale**: 仓库只保存 diff，跟随 AGH 版本评审容易；构建期可验证补丁兼容性（apply 失败即构建失败）。
- **Alternatives considered**: fork AdGuardHome 仓库并维护整树（同步成本高）；运行时外挂代理/插件（AGH 无插件机制）；在构建里 `sed` 改文件（不可审阅、易碎）。

## Decision 2: ip2region xdb 自解析，不改 go.mod

- **Decision**: 将 xdb 读取器 vendored 在 `overlay/internal/ipgeo/xdb/`，保持 AGH `go.mod` 原样。
- **Rationale**: 避免新增模块依赖与 `go mod tidy` 带来的上游文件改动；降低升级冲突面。
- **Alternatives considered**: 引入第三方 ip2region 模块（需改 go.mod/go.sum，补丁面扩大）；在 ClearDNS 侧提前反查再注入（需要拦截 DNS 流量，侵入主链路）。

## Decision 3: 归属地在查询日志展示期计算，不落盘

- **Decision**: `0002` 在 `answerToJSON` 中对 A/AAAA 调用 `ipgeo.Lookup`，结果放入 `dnsAnswer.Geo`（`json:"geo,omitempty"`）；不写入 querylog 数据库。
- **Rationale**: 零迁移成本（无需改 bolt 数据库 schema）；查询日志查看时才计算且内存缓存，开销可忽略。
- **Alternatives considered**: 写入时计算并持久化（需数据库迁移、存量日志无 geo）；前端调用额外 API 反查（UI 需改接口且多网络往返）。

## Decision 4: 私有/保留地址与非法 IP 一律返回空串

- **Decision**: `Lookup` 跳过回环、私有、未指定、链路本地单播/组播、组播、IPv4 CGNAT `100.64.0.0/10`；格式层再剔除「内网/保留地址/本机地址/局域网/Private/Reserved」等标签；`geo` 依靠 `omitempty` 不出现在 JSON。
- **Rationale**: 局域网地址无地理意义，展示会误导；前端可据空值不渲染。
- **Alternatives considered**: 显示「内网」标签（UI 噪音、易与错误混淆；上游无此需求）。

## Decision 5: 中文短标签格式（国内「城市/省 ISP」，国外「中文国名 ISP」）

- **Decision**: `format.go` 解析 `Country|Province|City|ISP|CC` 五段；中国显示城市（或省份或中国，去掉「市」「省」）+ 空格 + ISP；外国显示内置中文映射表国名（或原名/cc）+ 空格 + ISP；空段省略。
- **Rationale**: 查询日志列表列宽有限，短标签可读性最好；与既有已验证 UI 一致。
- **Alternatives considered**: 显示完整 `Country/Province/City/ISP`（过长）；英文标签（面向中文用户不友好）。

## Decision 6: 独立 `ip2region` 构建阶段 + `IP2REGION_CACHE` 失效键

- **Decision**: 在 Dockerfile 单独阶段下载 v4/v6 xdb 到 `/usr/share/ip2region/`，打印 `IP2REGION_CACHE` 与 sha256；CI 传当天 UTC 日期作为该值。
- **Rationale**: 解决 GHA layer cache 不把 `RUN` 内远程下载计入缓存键导致的「每日重建仍用旧 xdb」；可指定 `IP2REGION_V4/V6` URL 覆盖。
- **Alternatives considered**: 把 xdb 提交进 git（二进制大文件不合适）；运行期每次拉取（启动慢、断网不可用）。

## Decision 7: xdb 缺失降级

- **Decision**: `ipgeo.init()` 加载失败只打印 `ipgeo: skip ...` / searcher 错误日志，`Lookup` 返回空串；不阻断 AGH 启动。
- **Rationale**: 归属地是增值功能，不能影响主 DNS 可用性。
- **Alternatives considered**: 启动致命退出（xdb 下载失败会拖垮 DNS）。

## 未决/已知事项

- `patches/adguardhome/README.md` 顶部版本号未同步（0.107.79 vs Dockerfile 1.0.0-b.2）。
- 缓存 `sync.Map` 无上限、无淘汰（唯一 IP 数量受限，实际风险低）。
- AGH 升级到 1.0.0-b.x 新 beta 时需重制 `0001`/`0003` 前端补丁并回归 `format_test.go`。