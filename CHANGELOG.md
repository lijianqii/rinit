# Changelog

## 0.1.0 - 2026-12-01

First release of rinit: a systemd-like PID 1 and service manager for
resource-constrained embedded Linux, verified on aarch64 and armv7.

### What is included

- **PID 1 boot path.** First-wave mounts, the `/etc/fstab` second wave,
  `SIGCHLD`/`waitpid` reaping, the panic hook to `/dev/kmsg`, and the hardware
  watchdog: armed after the first mount wave, fed from the health checkpoint,
  and magic-closed before the final reboot.
- **Units and supervision.** Unit files under `/etc/rinit/units`, a dependency
  graph started level by level in parallel, restart policy with backoff and a
  circuit breaker, health probes, `Type=notify` readiness and `Type=forking`
  with `PIDFile=`.
- **Unit directives from plan §7.** cgroup v2 limits (CPU, memory hard and
  soft, `TasksMax`), sandboxing (`User=`, `Group=`, `NoNewPrivileges=`,
  `CapabilityBoundingSet=`, `AmbientCapabilities=`), `rctl reload`, template
  units with `%i`/`%n`/`%p`, socket dependencies (`Sockets=`,
  `NeedsSocket=`), socket activation (`SocketActivate=`, `IdleTimeoutSec=`)
  and terminals (`TTYPath=`, `TTYReset=`).
- **Control plane.** `rctl` over the control socket: `list`, `status`, `start`,
  `stop`, `restart`, `reset-failed`, `log`, `reload`, `reboot` and `poweroff`,
  with a documented exit-code contract.
- **Network manager.** `rnetd` and `rncli` for Ethernet, static IPv4, DHCPv4,
  routes, bridges, DNS management, hotplug and reload; `network.service` runs
  `rnetd` instead of `udhcpc`.
- **Tools and images.** The rinit-tools replacements, the initramfs and
  device-image pipelines, and the qemu test and soak harness.

### Verification

The full gate record is in [`docs/release.md`](docs/release.md). The shipped
Rust sources are unchanged since `21367ed`; the closeout commits touch
documentation only.

- CI run [45957942591](https://github.com/lijianqii/rinit/actions/runs/45957942591):
  the host, aarch64, armv7 and guest jobs all `success`.
- Coverage 81.97% overall (28,965 of 35,337 lines) and 98.13% in `rinit-core`.
- `test-system`: 115 assertions on aarch64 and on armv7; `tools-test`: 102
  checks on each target; `install-tools-test`: 17 passed, 0 failed.
- 24 h guest soak on `21367ed`: `SOAK OK` and `Analyzer: OK`, 8,640/8,640
  samples, 17,280/17,280 control commands, RSS drift 56 kB, FD 20-22 with zero
  invalid samples, zero zombies, one boot.
- 72 h host soak on `21367ed`: `SOAK OK`, 259,200/259,200 samples, 2,022,664
  churn restarts, 518,400/518,400 control commands, quiescent sweep clean.
- 24 h two-architecture matrix on `8304374`: `soak-matrix: OK`, 1,440/1,440
  samples and 119/119 feature probes on each architecture.
- Images: aarch64 initramfs 9.12 MiB (9,567,523 B), demo 9.13 MiB
  (9,574,402 B); armv7 9.35 MiB (9,805,292 B) and 9.36 MiB (9,812,558 B); the
  ext4 `run-disk` images are about 80-81 MiB logical size.

### Known deviations

- Plan §0.1's boot and idle-memory goals are not met: 3,520 ms to the first
  service (395 ms of it rinit) and 2,704 kB idle. The deviation is accepted in
  the README because it is dominated by kernel/runtime structure and no safe
  local optimisation closes it.
- `rnet` v1 is IPv4 only. IPv6, VLAN, bonding, Wi-Fi and PPPoE are explicitly
  out of scope for this release and are documented as later work.
