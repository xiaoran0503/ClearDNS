# Contract: 查询日志 Geo 与构建期补丁

## 1. 查询日志 HTTP API（AdGuardHome `/control/querylog`）

上游 `answerToJSON` 输出对象新增字段：

```json
{
  "data": [
    {
      "question": { "name": "baidu.com", "type": "A" },
      "answer": [
        { "type": "A", "value": "110.242.68.66", "ttl": 300, "geo": "北京 联通" },
        { "type": "AAAA", "value": "2400:3200::1", "ttl": 300, "geo": "中国 阿里云" },
        { "type": "CNAME", "value": "www.a.shifen.com", "ttl": 300 }
      ]
    }
  ]
}
```

| 规则 | 说明 |
| --- | --- |
| 适用记录类型 | 仅 `A`、`AAAA`；其他类型（CNAME/TXT/MX/SOA 等）不写 `geo` |
| 字段名 | `geo`（Go json tag `geo,omitempty`） |
| 空值 | 私有/保留/未知/非法/无 xdb 时为空串且字段被省略 |
| 计算时机 | `/control/querylog` 序列化 `answerToJSON` 时，不修改 bolt 存储 |
| IP 预处理 | `strings.TrimSpace(answer.Value)` 后传入 `ipgeo.Lookup` |

## 2. Go 包接口（overlay `internal/ipgeo`）

```go
package ipgeo

// Lookup 返回 IP 的短标签归属地；私有/保留/非法/未加载对应 xdb 返回 ""。
func Lookup(ipStr string) string
```

- 初始化副作用：包 `init()` 读取 `IP2REGION_V4`/`IP2REGION_V6`（默认 `/usr/share/ip2region/ip2region_v4.xdb`、`ip2region_v6.xdb`），加载失败仅记日志。
- 线程安全：并发 `Lookup` 安全（`sync.Map` + searcher 只读）。

## 3. 补丁应用契约（构建期）

```bash
# adguard-src 阶段（逻辑顺序）
git clone --depth 1 -b v1.0.0-b.2 https://github.com/AdguardTeam/AdGuardHome.git /AdGuardHome
cp -r /agh-patches/overlay/. /AdGuardHome/
git -C /AdGuardHome apply /agh-patches/git/*.patch     # 任一失败 → 构建失败
```

补丁清单：

| 补丁 | 目标 | 约束 |
| --- | --- | --- |
| `0001-header-hide-nav.patch` | `client_v2/.../Menu.tsx` | 仅移除 Setup Guide 菜单项 |
| `0002-querylog-json-geo.patch` | `internal/querylog/json.go` | 新增 `Geo` 字段 + A/AAAA 计算，不改其他字段 tag |
| `0003-querylog-ui-geo.patch` | `client_v2` 查询日志列/详情/helper/i18n | 不引入新 npm 依赖 |

## 4. 静态资源契约（运行时）

| 路径 | 必需 | 缺失行为 |
| --- | --- | --- |
| `/usr/share/ip2region/ip2region_v4.xdb` | 否 | 日志 `ipgeo: skip ...`，v4 查空 |
| `/usr/share/ip2region/ip2region_v6.xdb` | 否 | 同上，v6 查空 |

## 5. 前端展示契约

- 查询日志表格新增归属地列：无 `geo` 的应答渲染空/占位，不报错；
- 详情弹窗渲染 `geo`（如有）；
- 中英文文案键新增于 `zh-cn.json`/`en.json`，缺键不得导致页面崩溃。