# DSH Bug Watch — 2026-11-30

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 23

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#13273](https://github.com/deepseek-ai/deepseek-harness/discussions/13273) **[Bug][Windows][HMR] 共享依赖目录迁移使已启用插件更新被 package-moved / bundle-in-use 阻塞**<br/>  分类：Q&A · 标签：— · 最近更新：2026-11-30

## 📝 仅报告 — 无人互动
- [#14528](https://github.com/deepseek-ai/deepseek-harness/discussions/14528) [BUG][Windows][0.2.2-rc.5] Sidebar rows re-render 166/s: renderer pinned at 117-157% of one core with identical DOM output
- [#14584](https://github.com/deepseek-ai/deepseek-harness/discussions/14584) [Bug] read_image admits a corrupt JPEG with decoder warnings, causing persistent vision-request failures
- [#14578](https://github.com/deepseek-ai/deepseek-harness/discussions/14578) [Bug] Write path keeps the file extension, read path demands the bare sha — one renamed object bricks the session
- [#14574](https://github.com/deepseek-ai/deepseek-harness/discussions/14574) [Bug] bundle 级开关不清理 profile 补丁层的 disabled 覆盖行：插件页显示已启用，插件实际不加载
- [#14514](https://github.com/deepseek-ai/deepseek-harness/discussions/14514) [Bug] NO_PROXY loopback injection writes "[::1]", crashing Python httpx 0.28+ (breaks httpx-based MCP servers)
- [#9314](https://github.com/deepseek-ai/deepseek-harness/discussions/9314) [BUG] Workspace-write provisioning leaves a persistent Low integrity label on the workspace root — executables built in the workspace run at Low IL and fail all writes outside the sandbox
- [#14570](https://github.com/deepseek-ai/deepseek-harness/discussions/14570) [Bug] 插件原地更新被中断后既不回滚也不对账：bundle 被移出 dsh.profile.bundles，插件彻底消失
- [#14506](https://github.com/deepseek-ai/deepseek-harness/discussions/14506) [Bug] A schedule bound to one Session goes permanently dark after a CONTENT_REFUSED turn, and its target cannot be rebound from another Session
- [#14562](https://github.com/deepseek-ai/deepseek-harness/discussions/14562) [Bug] Session history fails with "Remote stream item is not JSON serializable" once the log passes V8's string limit (timeline request records are unbounded)
- [#12182](https://github.com/deepseek-ai/deepseek-harness/discussions/12182) [Bug] DSH Desktop (Windows) — 每次工具调用弹出可见控制台窗口
- [#14560](https://github.com/deepseek-ai/deepseek-harness/discussions/14560) [Bug] 归档确认对话框被过长的活动名称撑爆：标题与操作按钮被裁到视口外
- [#14558](https://github.com/deepseek-ai/deepseek-harness/discussions/14558) [Bug] Context-pressure meter over-reports after compaction (176K shown vs 28K real): calibrated-delta fix + 38-compaction measurement
- [#13524](https://github.com/deepseek-ai/deepseek-harness/discussions/13524) [Bug] Model-switch compaction asks the unavailable previous model for the summary and drops the user's input
- [#13191](https://github.com/deepseek-ai/deepseek-harness/discussions/13191) [Bug] Host process burns ~150% CPU indefinitely: chokidar watcher left on a deleted directory (Windows)
- [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) [Bug] 长会话把 host 顶到 V8 堆上限后 SIGABRT（exit 134）
- [#14552](https://github.com/deepseek-ai/deepseek-harness/discussions/14552) [Bug] 侧边栏「手动排序」下新建会话沉底，不会插到顶部
- [#14538](https://github.com/deepseek-ai/deepseek-harness/discussions/14538) [Bug] updateBundle 失败回滚不完整：bundle-in-use 误报把 bundle 永久挤出 dsh.profile.bundles
- [#14529](https://github.com/deepseek-ai/deepseek-harness/discussions/14529) [BUG] provider 返回空 tool-call id/name 时，写入端接受、读取端拒绝，导致整份会话日志永久损坏
- [#14525](https://github.com/deepseek-ai/deepseek-harness/discussions/14525) [Bug] 冷启动后选择工作区：chip 停在「选择工作区」，composer 保持禁用（无报错、无法恢复）
- [#11935](https://github.com/deepseek-ai/deepseek-harness/discussions/11935) [Bug]Windows + UNC session workspace: every shell tool call wedges and kills the session (TOOL_OUTCOME_UNKNOWN, no launch timeout)
- [#14426](https://github.com/deepseek-ai/deepseek-harness/discussions/14426) [Bug] workspace-write on a WSL UNC workspace root fails with a misleading ACL permission error — coded diagnosis proposed
- [#9415](https://github.com/deepseek-ai/deepseek-harness/discussions/9415) [Bug] 测试函数首行的删除作用于错误的目录：目标识别错误未被审批拦下

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-11-30T05:42:16.680Z_