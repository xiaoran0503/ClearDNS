# Feature Specification: 配置加载、默认值与校验

**Feature Branch**: `002-configuration-and-validation`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐 `cleardns.yml`（JSON/YAML/TOML）加载、默认配置生成、字段语义与配置校验的规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 首次启动自动生成默认配置 (Priority: P1)

用户把空的 `/cleardns` 目录挂载进容器直接启动，程序应自动生成一份可用的默认 `cleardns.yml`，并立即按该配置启动服务。

**Why this priority**: 开箱即用是部署主路径；缺失默认文件会让首次启动直接崩溃。

**Independent Test**: 在空目录下启动容器（或调用 `load_default_config`），检查 `/cleardns/cleardns.yml` 生成内容与进程启动。

**Acceptance Scenarios**:

1. **Given** 配置文件不存在，**When** 启动加载配置，**Then** 写出默认 YAML 配置（主端口 53、AGH 开启 80/admin/cleardns、diverter 5353+route_cache 4096/600、domestic 4053、foreign 6053、dnsproxy timeout 5、assets cron `0 5 * * *` 与三个本仓库资源 URL），然后继续解析并启动。
2. **Given** 配置文件已存在，**When** 启动，**Then** 不覆盖、不合并默认文件，只解析现有文件（缺失字段使用内存默认值）。
3. **Given** `--config foo.json` 且文件不存在，**When** 启动，**Then** 默认配置先转换为 JSON 再写入 `foo.json`。

---

### User Story 2 - 三种配置格式统一解析 (Priority: P1)

用户可以用 YAML、TOML 或 JSON 编写配置，字段语义完全一致。

**Why this priority**: 配置格式是用户与编排器之间的唯一契约。

**Independent Test**: 用等价的 YAML/TOML/JSON 配置分别启动，比较生成的 `domestic.json`/`overture.json` 字段一致。

**Acceptance Scenarios**:

1. **Given** 非 `.json` 后缀文件，**When** 解析，**Then** 交由 `to_json` 依次尝试 JSON → TOML → YAML 反序列化，再交给 C 侧 cJSON 解析；转换失败视为致命错误退出。
2. **Given** `.json` 后缀文件，**When** 解析，**Then** 跳过格式转换，直接以 JSON 解析；语法错误导致致命退出。
3. **Given** 配置根节点不是对象（数组/标量），**When** 解析，**Then** 记录致命错误并退出（不得段错误）。
4. **Given** 配置文件含未知字段，**When** 解析，**Then** 未知字段被忽略，不报错。

---

### User Story 3 - 字段语义与严格校验 (Priority: P1)

配置中的端口、超时、缓存大小、列表类型等必须按约定校验；非法值在启动阶段立即致命退出，而不是运行期出现未定义行为。

**Why this priority**: 大量字段直接进入端口绑定、内存分配与外部进程参数，越界会导致崩溃或错误配置。

**Independent Test**: 对每个边界值构造配置启动，断言退出码、日志文案与最终生效值。

**Acceptance Scenarios**:

1. **Given** `port: 70000` 或 `diverter.port: 0` 或 `domestic.port: -1`，**When** 启动，**Then** 记录字段名与取值范围并致命退出（退出码 1）。
2. **Given** `domestic.timeout: 61` 或 `-1`，**When** 启动，**Then** 致命退出；`timeout: 0` 合法并透传为「不写 timeout 字段，使用 dnsproxy 内置默认」。
3. **Given** `cache.size: 0` 或 `1073741825`，**When** 配置中出现该键，**Then** 致命退出；范围 `(0, 1073741824]`。
4. **Given** `diverter.route_cache.size: -1` 或 `1048577`，**Then** 致命退出；`ttl` 超出 `[0, 86400]` 同样致命退出。
5. **Given** `adguard.enable: false`，**When** 加载完成，**Then** `diverter.port` 被改写为主 `port` 并打印警告，后续 Overture 按新端口生成配置。
6. **Given** `reject: ["255"]` 或 `hosts: 123` 或 `domestic.primary: {}`，**When** 解析，**Then** 因类型不符致命退出；`reject` 接受数字或数字数组，`hosts`/`ttl`/`custom`/各上游列表接受字符串或字符串数组，`null` 等价空列表。

---

### User Story 4 - 配置调试输出脱敏 (Priority: P2)

开启 debug/verbose 时，配置加载过程输出完整生效值便于排障，但不得泄露明文密码。

**Why this priority**: 排障体验重要，但属于辅助能力。

**Independent Test**: 以 `--debug` 启动，检查日志中的配置 dump。

**Acceptance Scenarios**:

1. **Given** `--debug` 与自定义 `adguard.password`，**When** 配置 dump 输出，**Then** 密码显示为 `*** (len=<长度>)`，不出现明文；AGH 信息 dump 同样脱敏。
2. **Given** `--debug`，**When** 配置加载完成，**Then** 日志包含 DNS 端口、缓存、各上游组配置、route_cache、AdGuardHome、assets 更新项、reject/hosts/ttl/custom 的生效值。

### Edge Cases

- 内存默认值与默认文件内容不同：`config_init()` 中 `cache.size=0`、`optimistic=false`、`cache.enable=false`；只有首次生成默认文件时才写入 `size: 4194304`、`optimistic: true`。现有配置若完全省略 `cache` 块，实际 `size=0`，即使 `enable` 被设为 true 也不会生成 dnsproxy cache 字段（见 004 规格）。
- `assets.cron` 在本规格中只做字符串读取；表达式合法性在 Crontab 加载时校验（见 007 规格）。代码默认值为 `0 5 * * *`（README 早期样例写作 `0 4 * * *`，以代码为准；用户生产配置使用 0 4 属用户自定义）。
- 数字字段同时接受 JSON 数字与十进制字符串（如 `"53"`），按 int32 范围校验；带小数、尾随字符或溢出字符串致命退出。
- 布尔字段必须是 JSON 布尔值，字符串 `"true"`/`"false"` 不被接受。
- 各对象字段（`cache`、`domestic`、`foreign`、`diverter`、`adguard`、`assets`、`assets.update`、`diverter.route_cache`）若存在但不是对象，致命退出并提示期望 `object`。
- `assets.update` 是「文件名 → 来源列表」的映射；键名即目标文件名，值可为单个字符串、字符串数组或 null（空列表）；资源更新语义见 007 规格。
- 相对路径的配置文件在 `chdir(/cleardns/)` 之后解析，即相对于 `/cleardns/`。
- 配置解析失败统一通过 `log_fatal` 以退出码 1 终止，不进入守护循环。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: 加载顺序必须为：初始化内存默认值 → 若配置文件不存在则生成默认文件 → 解析为用户配置并覆盖默认值 → dump 配置 → 转换为各组件配置。
- **FR-002**: 必须支持 YAML、TOML、JSON 三种格式：`.json` 后缀直接 JSON 解析，其余经 `to_json` 按 JSON→TOML→YAML 顺序识别；任何转换或语法错误必须退出码 1。
- **FR-003**: 根节点与每个已知对象型字段必须是对象；已知字段类型不符合要求时必须致命退出。
- **FR-004**: `port`、`diverter.port`、`domestic.port`、`foreign.port`、`adguard.port` 必须在 `(0, 65535]`；越界致命退出。
- **FR-005**: `domestic.timeout` 与 `foreign.timeout` 默认 5，有效范围 `[0, 60]` 秒；`0` 表示禁用显式透传。
- **FR-006**: 内存默认值：`port=53`；`cache.enable=false`、`cache.size=0`、`cache.optimistic=false`；domestic `port=4053,timeout=5,ipv6=true,verify=true,parallel=true` 且 bootstrap/fallback/primary 为空；foreign `port=6053` 其余同 domestic；diverter `port=5353,route_cache.size=4096,route_cache.ttl=600` 且三个自定义列表为空；adguard `enable=true,port=80,username=admin,password=cleardns`；assets `disable=false,cron="0 5 * * *"` 且 update 为空；reject/hosts/ttl/custom 为空。
- **FR-007**: 首次生成默认文件的内容必须包含：`port: 53`、`cache.enable:false/size:4194304/optimistic:true`、`diverter.port:5353` + `route_cache 4096/600`、`adguard enable:true/port:80/admin/cleardns`、`domestic port:4053/timeout:5/bootstrap:223.5.5.5/primary:[https://dns.alidns.com/dns-query]/fallback:[223.5.5.5,223.6.6.6]`、`foreign port:6053/timeout:5/bootstrap:8.8.8.8/primary:[https://doh.18bit.cn/dns-query]/fallback:[8.8.8.8,1.1.1.1]`、`assets.cron:"0 5 * * *"` 及三条指向 `xiaoran0503/ClearDNS/master/assets/` 的资源 URL。
- **FR-008**: `cache.size` 在配置中出现时必须在 `(0, 1073741824]`（单位字节），越界致命退出。
- **FR-009**: `diverter.route_cache.size` 有效范围 `[0, 1048576]`，`diverter.route_cache.ttl` 有效范围 `[0, 86400]`；省略时使用 4096/600。
- **FR-010**: `reject` 接受数字或数字数组或 null，元素必须是 cJSON number；`hosts`、`ttl`、`custom`、`diverter.gfwlist`、`diverter.china-ip`、`diverter.chinalist`、各上游 `bootstrap`/`primary`/`fallback` 接受字符串或字符串数组或 null。
- **FR-011**: `adguard.enable=false` 时必须把 `diverter.port` 覆盖为主 `port` 并记录警告；`adguard.enable` 默认为 true。
- **FR-012**: `assets.disable` 默认为 false；`assets.cron` 默认为 `"0 5 * * *"`；`assets.update` 每个条目生成一个资产项，顺序保持配置文件顺序。
- **FR-013**: 配置 dump 必须输出全部生效选项，并对 `adguard.password` 一律脱敏为 `*** (len=<长度>)`。
- **FR-014**: `reject` 列表最终透传为 overture 的 `rejectQType`，`hosts` 写为 `hosts.txt`、`ttl` 写为 `ttl.txt`（见 003 规格）；`custom` 脚本在子进程启动前执行（见 001 规格）。

### Key Entities

- **cleardns_config**：顶层配置，包含 port、cache、domestic、foreign、diverter、adguard、assets、reject、hosts、ttl、custom。
- **upstream_config**：port、timeout、ipv6、verify、parallel、bootstrap[]、fallback[]、primary[]。
- **diverter_config**：port、route_cache.size、route_cache.ttl、gfwlist[]、china-ip[]、chinalist[]。
- **assets_config**：disable、cron、update 映射（每项为 asset{file, sources[]}）。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 空目录首次启动后生成 `/cleardns/cleardns.yml`，按该文件启动可拉起全部默认组件且 DNS 端口为 53。
- **SC-002**: 同一配置分别以 YAML、TOML、JSON 表达时，生成的 `domestic.json`、`foreign.json`、`overture.json` 语义一致。
- **SC-003**: 对所有端口越界、timeout 越界、cache.size 越界、route_cache 越界、类型错误用例，启动均在配置阶段以退出码 1 失败，日志包含字段名。
- **SC-004**: `adguard.enable=false` 时生成的 `overture.json` 中 `bindAddress` 为 `:<port>`（默认 `:53`），且不生成 AdGuardHome 进程。
- **SC-005**: debug 日志中不出现用户配置的明文 AdGuardHome 密码，只出现脱敏占位与长度。

## Assumptions

- 用户配置承担信任边界；不要求对配置内容做沙箱化或防注入处理。
- VERSION、目录路径等编译期常量由构建链决定（见 008 规格）。
- `README.md` 中部分样例仍保留上游写法（例如 `assets.cron: "0 4 * * *"`、`hosts` 示例引号），实际默认以 `src/loader/default.c` 与 `config_init()` 为准。
- 当前不支持配置文件热重载；修改后需重启容器。

## Source Anchors (as-built)

- `src/loader/default.c` — 首次启动默认 YAML 与 JSON 转换写入
- `src/loader/loader.c` — 配置到各组件结构的装载、AGH 关闭时端口覆盖
- `src/loader/parser.c` — 各字段解析与范围校验
- `src/loader/config.c` — 内存默认值、dump 脱敏、释放
- `src/common/json.c` — JSON 值类型/列表转换与范围校验辅助
- `src/to-json/src/parser.rs`、`src/to-json/src/ffi.rs` — YAML/TOML/JSON 自动识别与转换
- `include/loader/config.h`、`include/constant.h.in` — 数据结构与默认常量