# Research: 配置加载、默认值与校验（as-built）

## Decision 1: Rust `to_json` 统一格式，C 只处理 JSON

- **Decision**: 除 `.json` 后缀外，所有配置先交给 `to_json` 依次按 JSON→TOML→YAML 尝试转为 JSON 文本，再由 C cJSON 解析。
- **Rationale**: 复用成熟 serde 生态，避免 C 侧写三套解析器；C 侧只维护一套字段校验。
- **Alternatives considered**: 全部用 libfyaml/libconfuse（依赖多、维护弱）；强制只用 YAML（用户已有 JSON/TOML 配置）。

## Decision 2: `.json` 后缀短路

- **Decision**: 仅当文件名以 `.json` 结尾时跳过 Rust 转换，直接 `cJSON_Parse`。
- **Rationale**: 避免 JSON 被 TOML 语法误判或额外序列化开销；也保证 JSON 语法错误信息直接来自 cJSON。
- **Alternatives considered**: 全部走 `to_json`（YAML 是 JSON 超集，语义可通但多一层不确定性与拷贝）。

## Decision 3: 两套默认值并存：内存默认 + 默认文件

- **Decision**: `config_init()` 给结构体保守内存默认（如 cache.size=0）；`load_default_config()` 在文件缺失时写入更「开箱即用」的默认 YAML（含公共 DNS、cache 4MiB/optimistic、assets URL）。
- **Rationale**: 已有配置只写部分字段时不应被隐式塞入额外上游/缓存；首次启动则要能直接可用。
- **Alternatives considered**: 单一默认来源（要么首次启动不可用，要么已有配置被注入意外缓存/上游）。现状差异已记录在 spec Edge Cases，不改为行为一致以避免破坏现有部署。

## Decision 4: 解析即校验，越界/错型 `log_fatal`

- **Decision**: 端口 `(0,65535]`、timeout `[0,60]`、cache.size `(0,1073741824]`、route_cache.size `[0,1048576]`、ttl `[0,86400]`；已知对象字段必须是 object；布尔只接受 JSON bool；数字接受 JSON number 或十进制字符串。违规 `log_fatal`（exit 1），不尝试钳制。
- **Rationale**: 这些值直达 bind/内存分配/子进程参数，静默钳制会掩盖运维错误。
- **Alternatives considered**: 钳制到边界并警告（错配看似可用、排障困难）；延迟到组件启动再报错（错误点分散）。

## Decision 5: 首次默认文件内容硬编码，URL 指向本仓库 master

- **Decision**: `default.c` 内置完整 YAML 文本；`assets.update` 指向 `raw.githubusercontent.com/xiaoran0503/ClearDNS/master/assets/{gfwlist.txt,china-ip.txt,chinalist.txt}`。
- **Rationale**: 用户自维护仓库是数据源；默认无需额外配置即可定时更新。
- **Alternatives considered**: 指向镜像内静态资源（运行期会过期）；指向第三方（不可控）。

## Decision 6: 配置 dump 全量脱敏

- **Decision**: 调试级别打印全部生效字段；密码统一输出 `*** (len=<len>)`，AGH 信息 dump 同样脱敏。
- **Rationale**: 满足排障同时避免明文进入日志采集系统。
- **Alternatives considered**: 仅打印是否非空（排障信息不足）。

## 未决/已知文档漂移（不改代码，改文档或记录）

- `README.md` 旧样例 `assets.cron: "0 4 * * *"` 与代码默认 `0 5 * * *` 不一致（用户生产可能自定义为 0 4）。
- `README.md` 中 `hosts: "1.1.1.1 example.com"` 旧样例语法与现行列表语义存在出入。
- 内存 `cache.size=0` 与默认文件 `4194304` 的差异需在运维文档保持说明。