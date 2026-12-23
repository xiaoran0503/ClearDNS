# Contract: cleardns CLI 与退出码

## 命令行调用

```text
cleardns [options]
  --config <file>   指定配置文件（默认 cleardns.yml）
  --debug           调试模式（子组件 verbose/debug + Rust trace）
  --verbose         详细日志（Rust debug，子组件仅 Overture/Crontab 等带 verbose 的按各自规则）
  --version         打印 "ClearDNS version <VERSION>" 后退出 0
  --help            打印帮助后退出 0
```

## 环境变量

| 变量 | 取值 | 语义 |
| --- | --- | --- |
| `CONFIG` | 文件路径 | 默认配置文件；`--config` 优先 |
| `DEBUG` | 严格等于 `TRUE` | 等价 `--debug`；`--debug` 优先 |
| `VERBOSE` | 严格等于 `TRUE` | 等价 `--verbose`；`--verbose` 优先 |

## 退出码

| 码 | 触发条件 |
| --- | --- |
| 0 | 正常退出、`--version`、`--help`、收到 `SIGINT/SIGQUIT/SIGTERM` 并完成子进程收尾 |
| 1 | 配置/目录/`chdir` 致命错误、`--config` 缺值、子进程 `fork` 失败、`log_fatal` |
| 2 | 子进程 `execvpe` 失败（由子进程退出，守护循环按退出事件重启） |
| 3 | `waitpid` 返回除 `ECHILD` 以外的错误 |

## 信号语义

| 信号 | 接收方 | 行为 |
| --- | --- | --- |
| `SIGCHLD` | 编排器 | 仅置 `CHILD_EXIT`；主循环回收并重启，最多每轮 1 次 1s 节流 |
| `SIGALRM` | 编排器 | 仅置 `ASSETS_PENDING`；主循环执行 `assets_update_run()`（见 007） |
| `SIGINT`/`SIGQUIT`/`SIGTERM` | 编排器 | 向全部子进程发送 `SIGTERM`，阻塞等待，打印 `ClearDNS exit`，退出 0 |

## 日志契约（stdout/stderr 可 grep）

- 启动：`ClearDNS server start (<VERSION>)`
- 进程就绪：`Process <Name> started (PID: <pid>)`（具体措辞以 `logger.c`/`applet` 为准）
- 子进程退出：`Process <Name> (PID: <pid>) exited` 与 `Exit code: N` / `Killed by signal: N`
- 幽灵槽位：`Process <Name> (PID: <pid>) is a ghost element`
- 重启：`Process <Name> restarted with PID: <pid>`，结束时 `restart complete`
- 退出：`Catch signal: <N>` → `ClearDNS exit`

**契约测试**：见 `quickstart.md` 的 `--version`、`--config` 缺值、杀子进程、`SIGTERM` 四组断言。