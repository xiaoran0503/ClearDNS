# Data Model: 分流资源与定时更新

## Entity: asset（配置 `assets.update` 条目）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| file | string | 目标文件名（键名），如 `gfwlist.txt`；写入 `/cleardns/assets/<file>` |
| sources[] | string[] | 来源列表；可为空（会被写成空文件，已知行为） |
| 顺序 | 配置顺序 | 更新遍历顺序与配置一致 |

内置三资产：`gfwlist.txt`、`china-ip.txt`、`chinalist.txt`。

## Entity: 资源文件布局

| 路径 | 作用 | 缺失/空时行为 |
| --- | --- | --- |
| `/assets.tar.xz` | 镜像内置资源包（三成员） | 解压失败警告，不阻断 |
| `/cleardns/assets/<file>` | 当前生效的内置资源 | 启动时缺失则解压；更新成功才替换 |
| `/etc/cleardns/<file>` | overture 实际读取的合并规则 = 自定义 + `/cleardns/assets/<file>` | 空文件由 overture 处理 |

## Entity: crontab 文件

| 字段 | 值 |
| --- | --- |
| 路径 | `/var/spool/cron/crontabs/root` |
| 内容 | `<assets.cron>\tkill -14 <cleardns_pid>\n` |
| 权限/属主 | `0600`，`root:root` |
| 校验（`check_cron_expression`） | 非空；`len <= 256`；不含 `\t`；按空格分隔恰好 5 字段；字符集 `[0-9*,\/-]` |

## Entity: 运行期信号/状态标志

| 标志 | 类型 | 含义 |
| --- | --- | --- |
| ASSETS_PENDING | `volatile sig_atomic_t` | 有待执行更新；由 `SIGALRM` 置位，`assets_update_run` 开头清零 |
| assets_init.done | bool | 是否已 `assets_load` 装载更新列表 |

## 抓取流程状态（Rust `asset_update`）

```text
for each source:
  trim
  ├─ http(s):// → reqwest GET（120s timeout）
  │     └─ 非瞬时错误 / 重试2次后仍失败 → return 1（不改目标文件）
  │     └─ 2xx → text 按行 trim → 去空行
  └─ 本地路径 → 相对 ASSETS_DIR 解析 / 绝对路径；读失败 → return 1
合并 → 保序去重 → 每行加 "\n"
写 <target>.tmp → rename(<target>.tmp, <target>)
写/改名失败：仅日志警告
return 1（成功）/ 0（失败）
```

## 错误与返回值契约

| 场景 | `asset_update` 返回 | 文件效果 | 日志 |
| --- | --- | --- | --- |
| 全部来源成功 | 1 | 原子替换 | Debug: `Asset updated` |
| 任一来源失败 | 0 | 保持不变 | Warn: 失败来源 + `Asset ... update failed` |
| 空来源列表 | 1 | 写出空文件（`""`） | Debug: `from N source(s)` 等 |
| 写/改名失败 | 1（抓取本身成功） | 可能保持旧文件/残留 tmp | Warn |