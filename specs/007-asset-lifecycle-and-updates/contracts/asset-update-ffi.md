# Contract: `asset_update` FFI 与资源/定时契约

## 1. Rust FFI（`src/assets` staticlib，C 侧声明见 `include/utils/assets.h`）

```c
// 初始化 Rust→C 日志桥接；level: 0=off? 1=error 2=warn 3=info 4=debug 5=trace（以 ffi.rs 映射为准）
void assets_log_init(int level);

// 更新单个资产。sources 为字符串数组；返回 1 成功，0 失败
int asset_update(const char *file, const char *const *sources, int count, const char *assets_dir);
```

| 参数 | 约束 |
| --- | --- |
| `file` | 相对文件名，不以 `/` 开头（如 `gfwlist.txt`） |
| `sources` | 每个元素为 `http://`/`https://` URL、绝对路径或相对 `assets_dir` 的路径；调用前 trim |
| `count` | `>= 0`；0 表示成功写出空文件 |
| `assets_dir` | `/cleardns/assets`（目标目录与相对源根目录） |

## 2. 抓取与清洗规则

| 规则 | 值 |
| --- | --- |
| HTTP 超时 | 120 秒/请求 |
| 重试 | 最多 2 次重试（总最多 3 次请求），指数退避底数 2，间隔限制在 5s–60s |
| 成功判定 | `response.status().is_success()`（2xx） |
| 清洗 | 按行 trim；丢弃空行；按首次出现顺序去重 |
| 输出 | 每个条目后 `\n`；空结果写空串 |
| 原子写 | 同目录 `<target>.tmp` → `rename` 覆盖 `<target>` |
| 失败语义 | 任一来源失败即返回 0，目标文件保持旧内容 |

## 3. 合并文件契约（`/etc/cleardns`）

```text
gfwlist.txt  =  diverter.gfwlist 各行  +  /cleardns/assets/gfwlist.txt 全文（若存在）
china-ip.txt =  diverter.china-ip 各行 +  /cleardns/assets/china-ip.txt 全文（若存在）
chinalist.txt=  diverter.chinalist各行 +  /cleardns/assets/chinalist.txt 全文（若存在）
```

- 启动时与每次更新后都会重建；自定义规则始终在前。
- 仅这三个文件参与合并；`assets.update` 中其他 key 只写 `/cleardns/assets/<key>`。

## 4. root crontab 契约

```text
文件: /var/spool/cron/crontabs/root
内容: "<assets.cron>\tkill -14 <cleardns_pid>\n"    # 5 字段 cron，末尾换行
权限: 0600   属主: root:root
非法 cron → 启动 log_fatal（exit 1），不写文件
```

## 5. 更新完成动作

```text
重建 /etc/cleardns/{gfwlist,china-ip,chinalist}.txt（自定义 + 最新 assets）
→ 执行 `pgrep overture | xargs -r kill`
→ 001 进程监督检测退出并在 ~1s 后重启 overture
```

## 6. 禁用契约

`assets.disable=true`：不解压、不追加内置、不写 crontab、不启动 crond、不触发启动期/定时更新；`load_diverter` 仍写自定义规则文件（可为空文件）。