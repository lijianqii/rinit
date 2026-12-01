# 任务：rinit 0.1.0 发布收尾

- 时间/范围：2026-12-01，从 `cc280c7`（2026-11-27，CI 全绿）出发，完成 0.1.0 发布前的文档、门禁记录与 tag 准备。
- 【事实】已确认：
  - 发布门禁在 `cc280c7` 上全部通过：CI run 45957942591 四个 job 全绿；覆盖率 81.97%/98.13%；双架构 `test-system` 各 115 条断言、`tools-test` 各 102 项、`install-tools-test` 17/17；24h guest（`21367ed`）、72h host（`21367ed`）、24h 双架构矩阵（`8304374`）均通过。
  - 24h/72h 运行之后只改过 soak 工具（`d6222ec`、`8304374`）与文档/记忆提交；`crates/` 运行时源码未变，`8304374` 的矩阵覆盖了工具改动。
  - 本机 agent shell 的 `make check` 仅在 `syscall::cred::tests::changing_to_another_user_fails_closed` 失败：shell 处于单 UID 映射的 user namespace（`/proc/self/uid_map` 为 `1000 0 1`），`setuid(0)` 返回 `EINVAL(22)` 而非 `EPERM(1)`；同一提交的 CI host job 通过该测试。其余测试、fmt、clippy 和两个 soak 脚本自测均通过。
  - 仓库此前没有任何 tag/release；workspace 版本为 `0.1.0`。
  - 本轮收尾提交之后本地工作树干净；`.commandcode/` 已加入 `.gitignore`，文件仍保留在本地磁盘。
  - 本地 annotated tag `v0.1.0` 指向本轮收尾提交；未推送。
- 【推断】：推送后远端 CI 会在收尾提交上重跑；因收尾提交只改文档/忽略规则，预计仍全绿。
- 【假设】：发布版本号采用 `v0.1.0`（用户未反对建议中的 tag）；`.commandcode/` 采用忽略而非删除（保留本地工具状态）。
- 关键决策及理由：
  - `.commandcode/` 是 CommandCode agent 的本地状态，不属于项目；忽略可让 `git status` 干净且不丢数据。
  - README/README.zh-CN/rnet-design 的"仍需新 24h/72h"表述已与实测矛盾，按实际通过的运行修正；`docs/release.md` 逐项勾选已满足的门禁。
  - `docs/release.md` 的 `HEAD ... pushed` 与发布（publish）保留未勾选，因为未推送/未发布；tag 已创建但不推送。
  - 新增 `CHANGELOG.md` 作为 0.1.0 发布说明；README 两种语言均链接它。
- 修改的文件/路径：
  - `.gitignore`
  - `README.md`
  - `README.zh-CN.md`
  - `docs/rnet-design.md`
  - `docs/release.md`
  - `CHANGELOG.md`（新增）
  - `.agent-memory/soak-24h-72h.md`
  - `.agent-memory/release-0.1.0.md`
- 验证状态：已验证文档改动与 `.gitignore`；未改动 Rust 代码。`cargo fmt --all --check`、clippy、`soak-analyze-test.sh`、`soak-verdict-test.sh` 通过；workspace 测试除上述 user namespace 相关用例外全部通过。未推送，故收尾提交尚无远端 CI 结果。
- 风险与回滚：
  - 风险一：tag 指向未推送的提交；若推送后 CI 失败，需要追加修复提交并移动本地 tag（`git tag -d v0.1.0` 后重建）。
  - 风险二：`docs/release.md` 的 24h/72h 证据来自 `21367ed`，与收尾提交差 soak 工具/文档；已在文档中写明，严格审阅时需接受这一口径。
  - 风险三：`CHANGELOG.md` 仅有英文版；如需中文发布说明需另加。
  - 回滚：未推送前 `git reset --soft cc280c7` 并 `git tag -d v0.1.0`；已推送则回滚提交并删除远端 tag。
- 下一步：
  1. 推送 `main` 与 `v0.1.0`（需要用户明确授权），然后确认远端 CI 全绿。
  2. 创建 GitHub Release，附四个镜像尺寸与测试/覆盖率数字，并保留 24h CSV/serial log。
  3. 可选：修正单 UID user namespace 下 `cred` 测试的 `EINVAL`/`EPERM` 差异；提供中文发布说明。
