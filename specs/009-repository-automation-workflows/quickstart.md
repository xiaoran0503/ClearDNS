# Quickstart: 验证资源生成与版本巡检

> 优先在 GitHub Actions 手动 dispatch 验证；本地运行仅用于脚本调试（会消耗网络、不改仓库文件）。

## 1. 本地跑脚本（可选，WSL）

```bash
cd /mnt/e/缓存/ClearDNS/ClearDNS/assets
cp gfwlist.txt /tmp/gfwlist.bak; cp china-ip.txt /tmp/china-ip.bak; cp chinalist.txt /tmp/chinalist.bak
./gfwlist.py > /tmp/gfwlist.new 2> /tmp/gfwlist.err; echo "exit=$? lines=$(wc -l < /tmp/gfwlist.new)"
cat /tmp/gfwlist.err | tail -5
./china-ip.py > /tmp/china-ip.new 2> /tmp/china-ip.err; echo "exit=$? lines=$(wc -l < /tmp/china-ip.new)"
./chinalist.py > /tmp/chinalist.new 2> /tmp/chinalist.err; echo "exit=$? lines=$(wc -l < /tmp/chinalist.new)"
# 注意：脚本直接写 assets/*.txt，上面重定向不会阻止脚本写文件；跑完用 git checkout -- . 恢复
git -C .. checkout -- assets/gfwlist.txt assets/china-ip.txt assets/chinalist.txt 2>/dev/null || true
```

（`china-ip.py` 需 `python -c "import netaddr"` 可用，否则 `pip install netaddr`。）

## 2. 手动触发 Update Assets

```bash
gh workflow run "Update Assets"    # 或网页 Actions → Update Assets → Run workflow
gh run watch                      # 观察步骤：Generate / Validate / Compress / Commit / Push
```

期望：Generate 三脚本 exit 0；Validate 打印行数且满足阈值；Compress 生成 `.xz`；Commit 有变化则推送 `build: update assets YYYY-MM-DD`，无变化输出 `No changes to commit`；成功后自动出现一次 Docker Build（workflow_run）。

## 3. 验证全源失败保护（本地隔离）

```bash
cd /tmp && mkdir -p failtest && cp /mnt/e/缓存/ClearDNS/ClearDNS/assets/gfwlist.py failtest/
cd failtest && HTTPS_PROXY=http://127.0.0.1:9 ./gfwlist.py; echo "exit=$?"   # 期望 exit=1，stderr 含 refuse to write empty
ls -l gfwlist.txt 2>&1   # 期望文件不存在
```

## 4. 手动触发 Check Versions

```bash
gh workflow run "Check Versions"
gh run view --log    # 或查看 job Summary 页面
```

期望：stdout 与 job summary 出现 8 行组件对照表；若有新版本且 open issues 无当日同标题，生成一条 `[版本更新] ClearDNS 依赖有新版本 (YYYY-MM-DD)` issue（标签 `dependencies`）；重复 dispatch 同一天不再新增第二条。

## 5. 本地跑巡检脚本（只读）

```bash
cd /mnt/e/缓存/ClearDNS/ClearDNS
python3 .github/scripts/check-versions.py --repo "$PWD"
```

期望：打印表格并以 0 退出；无 `GH_TOKEN` 时不创建 issue（仅提示跳过）。

## 通过判定

对应 `spec.md` SC-001~SC-005。已知现象：AdGuardHome 若跟踪预发布 beta 线，可能出现「当前高于官方最新」提示，属已记录的条件性误报（`HANDOVER.md`），不影响其他组件判断。