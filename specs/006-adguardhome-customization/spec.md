# Feature Specification: AdGuardHome 定制补丁与查询日志归属地

**Feature Branch**: `006-adguardhome-customization`

**Created**: 2026-12-23

**Status**: Implemented baseline（按现有代码回填）

**Input**: 为 ClearDNS 仓库补齐 `patches/adguardhome/` 下三类定制（隐藏 Setup Guide、查询日志应答归属地 API/UI、离线 ip2region 查询）与构建期 xdb 下载契约的规格。

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 构建期无侵入应用上游补丁 (Priority: P1)

Docker 构建克隆指定 tag 的 AdGuardHome 后，把 `patches/adguardhome/overlay/` 覆盖进源码树并 `git apply` 全部 `git/*.patch`，然后正常编译前后端。

**Why this priority**: 补丁应用失败会直接阻断镜像构建；把定制限制在补丁目录是仓库硬约束。

**Independent Test**: 执行 `adguard-src` 与 `adguard-web`/`adguard` 阶段构建，检查 `git apply` 无冲突且二进制/前端包含定制。

**Acceptance Scenarios**:

1. **Given** 上游 AdGuardHome `v1.0.0-b.2` 源码，**When** 构建 `adguard-src` 阶段，**Then** overlay 文件被复制到 `/AdGuardHome/`，`git apply /tmp/agh-patches/*.patch` 成功退出 0。
2. **Given** 补丁与上游冲突，**When** 构建，**Then** 构建失败（不得跳过补丁继续产出无定制镜像）。
3. **Given** 构建完成，**Then** `internal/ipgeo` 包存在并被 `internal/querylog/json.go` 引用，前端 `client_v2` 包含归属地展示改动。

---

### User Story 2 - 查询日志应答 IP 返回归属地 (Priority: P1)

用户在 AdGuardHome 查询日志中查看某次查询时，应答记录（仅 A/AAAA）带 `geo` 字段，UI 在表格与详情弹窗中显示短标签归属地。

**Why this priority**: 这是 ClearDNS 维护线相对上游的主要功能增值，用户已验收并依赖。

**Independent Test**: 发起一次返回公网 IPv4/IPv6 的查询（如 baidu.com），检查 `/control/querylog` JSON 中 `answer[].geo` 与 UI 显示。

**Acceptance Scenarios**:

1. **Given** 一次查询的应答含 A 记录 `110.242.68.66`，**When** 调用查询日志接口，**Then** 该应答对象包含 `"geo": "<短标签>"`，非 A/AAAA 记录不含 `geo` 键。
2. **Given** 应答为私有地址、回环、链路本地、组播、未指定地址或 CGNAT `100.64.0.0/10`，**When** 查询归属地，**Then** `geo` 为空字符串并在 JSON 中被 `omitempty` 省略。
3. **Given** 国内 IP（如北京联通），**Then** 短标签格式为 `<城市或省份或"中国"> <ISP>`，并去掉城市/省份后缀「市」「省」。
4. **Given** 国外 IP（如美国 Cloudflare），**Then** 短标签格式为 `<中文国家名或原国家名> <ISP>`；国家名按内置映射表转中文，未知则回退原始国家名或国家代码。

---

### User Story 3 - 离线 xdb 库加载与缺失降级 (Priority: P2)

归属地查询使用构建期下载到 `/usr/share/ip2region/` 的 `ip2region_v4.xdb` 与 `ip2region_v6.xdb`，不依赖外网与 AdGuardHome 的 `go.mod`；缺失时 AdGuardHome 仍可启动，只是归属地为空。

**Why this priority**: 离线与降级保证不因附加功能影响主 DNS 服务。

**Independent Test**: 正常镜像查 `geo` 有值；删除或替换 xdb 路径后启动，确认进程正常且 `geo` 为空。

**Acceptance Scenarios**:

1. **Given** xdb 文件存在，**When** AdGuardHome 启动，**Then** `ipgeo.init()` 分别加载 v4/v6 searcher 并在日志打印 `ipgeo: loaded <path> (<bytes> bytes)`。
2. **Given** xdb 文件缺失或损坏，**When** 启动，**Then** 日志打印 `ipgeo: skip ...` 或 searcher 错误，对应版本查询返回空，AdGuardHome 启动不受影响。
3. **Given** 运行环境变量 `IP2REGION_V4` / `IP2REGION_V6` 设为自定义文件路径，**When** 启动，**Then** `ipgeo` 优先加载该路径而非默认路径。
4. **Given** 同一 IP 被重复查询，**When** 再次调用 `Lookup`，**Then** 命中进程内 `sync.Map` 缓存，不重复查 xdb。

### Edge Cases

- `ipgeo.Lookup` 对空字符串、前后空白、非 IP 文本返回空串；IPv4 映射的 IPv6 地址按 IPv4 查 v4 库。
- 私有/保留地址标签（含「内网」「保留地址」「本机地址」「局域网」或英文 Private/Reserved）在格式化阶段同样被丢弃返回空串。
- ip2region 返回 `0`、`*` 或空字段视为未知并剔除；字段不足 5 段时补空。
- 归属地查询在「查询日志 API 展示时」计算，不落盘、不修改数据库；同一进程生命周期内缓存可无限增长（每唯一 IP 一条），这是现有行为。
- `0001` 仅隐藏 `client_v2` 菜单中的 Setup Guide 链接；`0003` 同时改 `dnsAnswer.ts`、`helpers.tsx`、`components/QueryLog`、`en.json`、`zh-cn.json`。
- `patches/adguardhome/README.md` 顶部仍写 v0.107.79，属历史文档未同步；实际补丁目标版本以 `Dockerfile` 的 `ENV ADGUARD="1.0.0-b.2"` 为准。
- xdb 下载位于独立 `ip2region` 构建阶段，`IP2REGION_CACHE` 不变时 GHA 会复用旧层；需要刷新时必须改变该构建参数（CI 已传日期）。
- 构建参数 `IP2REGION_V4`/`IP2REGION_V6`（URL 覆盖，构建期）与运行环境变量同名（文件路径覆盖，运行期）处于不同阶段，互不冲突。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: 所有对 AdGuardHome 的源码改动必须只存在于 `patches/adguardhome/overlay/` 与 `patches/adguardhome/git/*.patch`，构建期按「复制 overlay → `git apply` 全部 patch」顺序应用。
- **FR-002**: `0001-header-hide-nav.patch` 必须移除 `client_v2/src/common/ui/Menu/Menu.tsx` 中 Setup Guide 菜单项。
- **FR-003**: `0002-querylog-json-geo.patch` 必须为 `dnsAnswer` 结构新增 `Geo string \`json:"geo,omitempty"\``，并在 `answerToJSON` 中对 `A`/`AAAA` 记录调用 `ipgeo.Lookup(strings.TrimSpace(a.Value))`。
- **FR-004**: `0003-querylog-ui-geo.patch` 必须在 `client_v2` 查询日志表格列、悬停提示/详情弹窗与中英文文案中展示应答归属地。
- **FR-005**: `overlay/internal/ipgeo/` 必须自带 ip2region xdb 解析（不修改 AdGuardHome 的 `go.mod`），实现 `Lookup(ipStr) string`。
- **FR-006**: `ipgeo` 必须在包初始化时从 `IP2REGION_V4`/`IP2REGION_V6`（默认 `/usr/share/ip2region/ip2region_v4.xdb`、`/usr/share/ip2region/ip2region_v6.xdb`）加载 v4/v6 searcher；加载失败只记日志并令对应查询返回空。
- **FR-007**: `Lookup` 必须跳过回环、私有、未指定、链路本地单播/组播、组播以及 IPv4 CGNAT `100.64.0.0/10` 地址，返回空串；结果按原始输入字符串缓存在 `sync.Map`。
- **FR-008**: 归属地短标签规则：ip2region 区划 `Country|Province|City|ISP|CC` 字段补齐到 5 段；四类区划全空或私有标签返回空；中国（`CC=CN`/country=中国/China）显示「城市或省份（去市/省后缀）或中国 + 空格 + ISP」；其他国家显示「映射后的中文国家名或原名/代码 + 空格 + ISP」；空段省略且不产生多余空格。
- **FR-009**: 内置国家/地区中文映射表至少覆盖 `format.go` 中列出的 ISO 代码、英文名与本地名；未命中时回退原始 country 再回退 cc。
- **FR-010**: 构建期 `ip2region` 阶段必须下载 v4/v6 xdb 到 `/usr/share/ip2region/`，使用 `IP2REGION_CACHE` 构建参数打印缓存键并作为层失效条件，`IP2REGION_V4`/`IP2REGION_V6` 可覆盖下载 URL；最终镜像必须拷贝该目录。
- **FR-011**: `xdb` 解析代码的许可证说明必须保留在 `overlay/internal/ipgeo/xdb/LICENSE.md`。

### Key Entities

- **ipgeo 短标签**：形如 `北京 联通`、`中国 阿里云`、`美国 Cloudflare` 的可读字符串，未知/私有地址为空。
- **xdb 文件**：`ip2region_v4.xdb`、`ip2region_v6.xdb`，运行时只读，不在 git 仓库中。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 从零构建 v1.0.0-b.2 镜像时 `git apply` 三个补丁全部成功，无 fuzz/冲突导致失败。
- **SC-002**: 容器冒烟查询 `baidu.com` 后，`/control/querylog` 中该查询的 A 应答 `geo` 非空且格式为中文短标签；私有地址应答不出现 `geo` 键。
- **SC-003**: 删除 `/usr/share/ip2region/` 后重启，AdGuardHome 仍监听 `:53` 并正常解析，日志出现 `ipgeo: skip`，查询日志无 `geo`。
- **SC-004**: UI 查询日志中归属地列与详情弹窗「响应」区均能显示归属地；侧栏不出现 Setup Guide 入口。

## Assumptions

- AdGuardHome 处于 `1.0.0-b.2` beta 线，升级到新版本时必须重新验证并可能重制 `0001`/`0003` 补丁；这是 `HANDOVER.md` 记录的已知维护项。
- ip2region 官方 xdb 数据随时更新，镜像内是否为最新通过 `IP2REGION_CACHE` 与 GitHub Actions 每日重建保证。
- UI 补丁只针对 `client_v2`（当前 1.0 前端），不涉及已废弃的旧 `client/`。

## Source Anchors (as-built)

- `patches/adguardhome/README.md` — 补丁布局与刷新步骤（版本号字样已过时）
- `patches/adguardhome/git/0001-header-hide-nav.patch`、`0002-querylog-json-geo.patch`、`0003-querylog-ui-geo.patch`
- `patches/adguardhome/overlay/internal/ipgeo/ipgeo.go`、`format.go`、`format_test.go`、`xdb/`
- `patches/adguardhome/overlay/client_v2/src/components/QueryLog/blocks/LogTable/blocks/GeoCell.tsx`
- `Dockerfile` — `adguard-src`、`adguard-web`、`adguard`、`ip2region` 阶段
- `HANDOVER.md` — §四 归属地补丁说明、§五 构建期资源陈旧坑