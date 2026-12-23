# Data Model: 归属地查询与展示

## Entity: xdb 记录（ip2region 原始区划）

| 段索引 | 名称 | 示例 | 说明 |
| --- | --- | --- | --- |
| 0 | Country | `中国` / `United States` | 可能为 `0`（未知） |
| 1 | Province | `北京市` / `California` | 可能与 Country 相同 |
| 2 | City | `北京市` / `Los Angeles` | `0` 表示缺失 |
| 3 | ISP | `联通` / `Cloudflare, Inc.` | 可能为空 |
| 4 | CC | `CN` / `US` | ISO 两位代码 |

## Entity: 归属地短标签（`ipgeo.Lookup` 输出）

| 输入 IP | 结果示例 | 规则 |
| --- | --- | --- |
| 国内公网（`110.242.68.66`） | `北京 联通` / `中国 阿里云` | 去「市」「省」后缀；空城市回退省份；再空回退「中国」；拼接 ISP |
| 国外公网（`1.1.1.1`） | `美国 Cloudflare` | 中文国名（映射表）或原名/CC + 空格 + ISP |
| 私有/回环/未指定/链路本地/组播/CGNAT | `""`（JSON 省略 geo） | 在 `Lookup` 与 `format` 两层过滤 |
| 非法/空文本 | `""` | 直接返回 |
| IPv4-mapped IPv6 | 按 IPv4 查 v4 库 | `To4() != nil` |

**空格规则**：空段省略且不产生多余空格；国家段空则回退 CC。

**缓存键**：`Lookup` 的 `ipStr` 原始输入（trim 后）；值 string（含空串，避免重复查）。`sync.Map`，进程生命周期。

## Entity: 前端展示模型（`client_v2`）

| 字段 | 来源 | 展示位置 |
| --- | --- | --- |
| `answer[].geo` | `/control/querylog` JSON | 表格 Geo 列（仅 A/AAAA 且有值） |
| detail answer geo | 同上 | 查询详情「响应」区 |

对应 UI 组件：`GeoCell.tsx`、查询日志详情（按 `0003` patch 实际文件），文案键 `en.json`/`zh-cn.json`。

## 构建期实体

| 名称 | 值/来源 | 约束 |
| --- | --- | --- |
| `ADGUARD` | `1.0.0-b.2` | Dockerfile ENV，patch 目标版本 |
| `IP2REGION_CACHE` | CI 传入 `date -u +%Y%m%d` | 层失效键，打印到构建日志 |
| `IP2REGION_V4` | 默认 `https://raw.githubusercontent.com/lionsoul2014/ip2region/master/data/ip2region_v4.xdb`（以 Dockerfile 为准） | 可 `--build-arg` 覆盖 |
| `IP2REGION_V6` | 默认 v6 xdb URL | 同上 |
| 运行时 `IP2REGION_V4/V6` | 环境变量，覆盖本地 xdb 文件路径 | 与构建参数同名但阶段不同 |