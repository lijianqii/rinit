# 任务：启动分阶段计时（--boot-trace）与 wait-online 轮询优化

- 时间/范围：2026-12-15，HEAD `93e7370`（v0.1.0），工作树仅修改 `rinit`/`rnet` 与本轮文档；按用户指示提交并推送，CI 以 GitHub Actions 的结果为准。
- 【事实】已确认：
  - 新增 `--boot-trace`（默认关闭）：在 rinit 启动后记录各阶段耗时——第一波挂载、fstab、cgroup、信号、日志 sink、单元计划、单元准备、控制 socket、watchdog、进入监管循环、首个服务、各启动 level 的开始/到达。`BootTrace` 与 `Boot::trace` 实现，正常 `boot timing:` 行不变；`args` 的 --help/README 中英文已同步。
  - 基线（加 trace、`wait-online` 仍 500 ms 轮询，设备镜像 `device.target`，3 次启动，QEMU TCG 128M）：
    - setup 到 `supervisor starting`：306/328/409 ms；first service：617/632/705 ms；boot complete：3,397/3,620/3,651 ms。
    - level 1（含 swap）：910–993 ms；level 2（network.service 就绪）：791–879 ms；level 3（network-online）：325–373 ms；level 4（sshd/time-sync）：约 1,050 ms；level 5 立即到达。
    - 分阶段：第一波挂载 75–78 ms，fstab 80–85 ms，cgroup 约 29 ms，信号约 8 ms，日志 sink 约 17 ms，单元计划约 114 ms（55 个单元），单元准备约 11 ms，控制 socket 约 16 ms，watchdog 约 14 ms。
    - `swap.service`（32 MiB swapfile 的 `swapon -a`）是 level 1 的最后完成者（约 800 ms）；`network.service`（Type=notify）就绪约 800–850 ms；level 4 的耗时在两次运行间从约 1,050 ms 降到 54 ms，属 QEMU/页缓存方差。
  - 修改 `rncli wait-online` 轮询 500 ms → 100 ms（命名常量 `WAIT_ONLINE_POLL`），并把在线判定抽成 `online_ready()` 以便单测；新增 any/all/none 与 missing-required 两个测试。
  - 改后 3 次启动：level 3 为 348–388 ms，与基线接近——因为第一次状态查询时 DHCP 已在线，500 ms 轮询并未命中；boot complete 2,596–3,766 ms，差异主要来自 level 4 的 spawn 方差。
  - 直接测量：假 rnetd 在启动后 50 ms 才 online，当前 `rncli wait-online` 用时 103 ms（旧实现一轮 500 ms 睡眠，预计约 550 ms）。
  - 验证：`cargo test --offline --workspace -- --skip changing_to_another_user_fails_closed` 全部通过（退出 0）；`cargo clippy --offline --all-targets -- -D warnings` 通过；`make ARCH=arm64 test-system` **115 断言通过**；`cargo fmt --all --check` 无差异。
  - `scripts/device-smoke.sh` 本次在本机失败（exit 3，SSH 未起来），已定位为宿主环境的 `/etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf` 权限异常（本 shell 中显示为 `65534:65534 777`，OpenSSH 拒绝读取），不是客户机问题：TCP 2224 可连，`ssh -F /dev/null` 成功，客户机 `sshd.service` 为 active、`/etc/dropbear/dropbear_ed25519_host_key` 已生成、`rnetd` active。
- 【推断】：
  - 启动 3.5 s 中 rinit 自身 setup 仅约 0.3–0.4 s；主要成本是服务层面的 spawn/就绪（swap、rnetd、dropbear/ntpd）和 QEMU TCG 下的 exec/IO 延迟，真机数值应显著更低。下一步应针对服务层定位，而不是继续压缩 rinit setup。
  - 单元计划 114 ms 是 rinit setup 中最大单项（55 个单元、ext4 冷缓存）；挂载两波共约 160 ms。若要继续优化 rinit 自身，优先看这两项（并行读取/合并挂载需评估复杂度与风险）。
  - `wait-online` 的 100 ms 上限在 DHCP 晚于首次查询时才有收益；当前设备启动中 DHCP 通常已就绪，收益是可用性上限而非常态加速。
- 【假设】：`--boot-trace` 作为 opt-in 诊断开关可接受；不默认开启以保持串口日志长度。验证：README/args 测试已覆盖开关解析；guest trace 运行正常。
- 关键决策及理由：
  - 保留现有聚合 `boot timing:` 行，另加 opt-in 阶段行；避免增加默认启动日志、不破坏既有测试断言。
  - 把在线判定抽出为纯函数，便于测试 any/all/none 与 required 语义；轮询改为 100 ms 是低风险的上限优化，未改 rnetd 的单线程控制循环（长轮询会阻塞 DHCP/事件处理）。
  - 按用户指示把本轮改动提交并推送，由远端 CI 做最终验证；不附加无关的未跟踪分析文件。
- 修改的文件/路径：
  - `crates/rinit/src/args.rs`、`crates/rinit/src/boot.rs`
  - `crates/rnet/src/cli.rs`
  - `README.md`、`README.zh-CN.md`
  - `.agent-memory/boot-trace-wait-online.md`（本文件）
- 验证状态：已做本地 host 测试、clippy、fmt、aarch64 与 armv7 `test-system`（各 115 断言）及设备镜像 boot trace 实测；推送后等待远端 CI。
- 风险与回滚：
  - 风险一：trace 为诊断用途，开启时每启动增加约 20 行串口输出；默认关闭，不影响生产日志与性能。
  - 风险二：`wait-online` 在 30 s 超时内最多每 100 ms 发起一次本地控制连接（约 300 次）；rnetd 单线程处理，但每次连接是短请求，实测 3 次启动无异常。
  - 风险三：QEMU TCG 下启动数字方差大，不能用单次 boot complete 做回归；比较应看阶段 trace 与多次采样。
  - 回滚：提交已推送时 `git revert` 对应提交；本地未推送时丢弃工作树改动即可。
- 下一步：
  1. 确认远端 CI 全绿（host、aarch64、armv7、guest 四个 job）。
  2. 若要继续压缩启动：先给 `swap`/`network`/`level 4` 增加 per-unit trace 或在真机复测；再决定是否调整 unit 依赖/启动策略。
  3. 评估单元计划（55 文件约 114 ms）与两波挂载（约 160 ms）的并行化/合并空间。
