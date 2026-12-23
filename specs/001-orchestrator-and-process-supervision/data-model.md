# Data Model: 编排器启动与进程监督

## Entity: Settings（启动设置）

| 字段 | 类型 | 默认 | 约束/来源 |
| --- | --- | --- | --- |
| config | string | `cleardns.yml` | `--config` > `CONFIG` > 默认；相对路径基于 `EXPOSE_DIR` |
| debug | bool | false | `--debug` 或 `DEBUG=TRUE` |
| verbose | bool | false | `--verbose` 或 `VERBOSE=TRUE` |

## Entity: Process（受管进程槽位）

| 字段 | 类型 | 约束 |
| --- | --- | --- |
| name | string | `Domestic` / `Foreign` / `Overture` / `Crontab` / `AdGuardHome` |
| bin | string | 二进制名，经 `execvpe` 搜索 `PATH` |
| pid | pid_t | 0 表示未启动；重启前清空/覆盖 |
| argv | string[] | 以 `bin` 开头的以 NULL 结尾参数列表 |
| envp | string[] | 只允许 `PATH=?`、`HOME=?`、`TZ=?`、`LANG=?` 四类 |
| dir | string | 固定 `WORK_DIR=/etc/cleardns/` |

**关系**：全局静态表 `PROCESSES[]`，长度固定；`process_list_*` 操作整表。

**状态转换**：

```text
[未登记] --process_init--> [已登记 pid=0]
[已登记 pid=0] --fork/execvpe 成功--> [运行中]
[运行中] --子进程退出(SIGCHLD 标志)--> waitpid(pid,WNOHANG)
    ├─ 返回 pid：记录 Exit code / Killed by signal → [已登记 pid=0] → 重新拉起
    ├─ 返回 -1/ECHILD：记录警告 → [已登记 pid=0] → 重新拉起
    └─ 返回 -1/其他 errno：整服务 exit(3)
[任意] --SIGINT/SIGQUIT/SIGTERM--> EXITING 置位 → kill(SIGTERM) 全部 → 阻塞 waitpid → exit(0)
[任意] --fork 失败--> exit(1)；execvpe 失败 --> 子进程 exit(2)
```

## Entity: 进程表运行标志

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| CHILD_EXIT | `volatile sig_atomic_t` | `SIGCHLD` 到达 |
| ASSETS_PENDING | `volatile sig_atomic_t` | `SIGALRM` 到达，待执行资源更新 |
| EXITING | `volatile sig_atomic_t` | 正在优雅退出，屏蔽重复退出 |
| EXITED | `volatile sig_atomic_t` | 已发退出流程，主循环不再处理退出事件 |
| RESTARTED | bool（局部） | 本轮扫描是否重启过子进程，决定是否节流 1s |

## 校验/行为规则

- 信号编号：`SIGINT=2`、`SIGQUIT=3`、`SIGTERM=15`、`SIGCHLD=17`、`SIGALRM=14` 由系统提供；退出日志打印信号编号。
- 退出码：0 正常/优雅退出；1 启动致命（配置、fork、chdir 等）；2 子进程 exec 失败；3 `waitpid` 异常。
- 子进程工作目录必须是 `WORK_DIR`，否则相对路径生成配置无法解析。
- 启动顺序由 `main()` 固定调用顺序决定：`domestic_load → foreign_load → overture_load → crontab_load → adguard_load → process_list_run`。