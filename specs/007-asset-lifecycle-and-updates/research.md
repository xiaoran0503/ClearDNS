# Research: 分流资源生命周期（as-built）

## Decision 1: 启动时「解压缺失文件 + 追加式合并」，保留上次更新结果

- **Decision**: `/cleardns/assets/<file>` 不存在才从 `/assets.tar.xz` 解压对应成员（`tar xf /assets.tar.xz -C /cleardns/assets/ <file>`），已存在跳过；`WORK_DIR` 规则文件先写自定义列表再追加资源文件。
- **Rationale**: 容器重启后应保留上次运行期更新的新表（挂载 `/cleardns` 持久化），而非退回镜像内置旧版；自定义优先保证用户规则生效。
- **Alternatives considered**: 每次启动重新解压覆盖（丢失更新）；仅读 assets 不合并自定义（用户无法追加规则）。

## Decision 2: 两种更新触发：启动即一次 + cron 每日

- **Decision**: `main()` 在 `process_list_run` 后若 crond 存在则 `kill(getpid(), SIGALRM)`；crond 每日按 `assets.cron` 执行 `kill -14 <cleardns_pid>`。`SIGALRM` 仅置 `ASSETS_PENDING`。
- **Rationale**: 启动即更新可让重建后的镜像/重启容器尽快获得最新上游；cron 负责长期运行刷新。
- **Alternatives considered**: 仅靠 cron（首次更新要等到凌晨 5 点）；在独立线程/子进程做更新（需额外 IPC 与生命周期管理，Rust 同步调用已足够）。

## Decision 3: root crontab 直写 + 严格校验

- **Decision**: `crontab_load` 校验后写 `/var/spool/cron/crontabs/root`，内容 `<cron>\tkill -14 <pid>\n`，`chmod 0600`、`chown 0:0`。
- **Rationale**: 容器只带 Debian cron，无需 crontab 命令；直接写文件必须满足 vixie-cron 权限与末尾换行约束，否则任务被静默忽略。
- **Alternatives considered**: 调用 `crontab -` 命令（镜像没有/不可靠）；自研定时器（重复造轮子、跨天/DST处理易错）。

## Decision 4: 按资产粒度「全有或全无」，单源失败即整资产失败

- **Decision**: 一个资产配置多个来源时，任一来源抓取失败立即返回失败（不写目标文件）；全部来源成功则合并去重写出。
- **Rationale**: 多源通常是互为镜像/补充，部分成功可能导致表缺损；宁保旧表不错表。
- **Alternatives considered**: 逐源降级合并（多源残缺难察觉）；把失败来源记入状态文件（引入新状态面）。

## Decision 5: HTTP 状态码校验 + 有限重试，失败不落盘

- **Decision**: `120s` 请求超时；`backoff` 指数退避（底数 2，5s–60s），最多重试 2 次；`!status.is_success()` 视为错误；成功文本按行 trim、去空行、保序去重。
- **Rationale**: 拒绝 404/403 错误页覆盖分流表（历史真实风险）；有限重试抵御瞬时抖动。
- **Alternatives considered**: `curl -f` 子进程（额外进程、STDERR/退出码处理麻烦）；无限重试（卡死更新流程）。

## Decision 6: 原子写 + 更新后重合并 + 重启 overture

- **Decision**: 写 `<file>.tmp` 后 `rename`；三个资产更新完毕统一 `save_string_list` 重建规则文件并追加当前资源，随后 `pgrep overture | xargs -r kill`。
- **Rationale**: 避免 overture 读到半截文件；`-r` 防止无匹配时执行裸 `kill`；统一重建保证「自定义 + 最新资源」一致。
- **Alternatives considered**: 逐个资产更新即重启 overture（多次抖动）；直接发 SIGHUP（overture 无热重载）。

## Decision 7: 本地文件来源与相对路径

- **Decision**: 非 `http://`/`https://` 的源按路径处理：不以 `/` 开头相对 `ASSETS_DIR=/cleardns/assets/`，否则按绝对路径读文件。
- **Rationale**: 支持离线/内网环境用本地文件替换某资产，也支持共享卷投放。
- **Alternatives considered**: 仅支持 HTTP（内网/无外网场景不可用）；仅本地文件（无法自动更新）。

## 未决/已知事项

- 配置 `assets.update` 某资产来源为空/`null` 时，抓取 0 条成功并写出空文件，会清空该资产（没有防呆）；是否改为跳过/告警待用户决定。
- 运行期无最低行数/格式闸门，上游返回 200 但内容异常短仍会落盘。
- 更新运行在主循环中，期间子进程退出事件延后处理（001 已知行为）。