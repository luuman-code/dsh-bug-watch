# DSH Bug Watch — 2026-12-07

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 29

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#14857](https://github.com/deepseek-ai/deepseek-harness/discussions/14857) **Bug: session becomes unopenable (and vanishes from the list) if session.v4.jsonl.zstd is a single Zstandard frame**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-07
- [#13376](https://github.com/deepseek-ai/deepseek-harness/discussions/13376) **[Bug] 桌面端升级迁移会把已禁用的可选 bundle 重新启用并与依赖安装竞态，首启 sessionController 不可用、无法新建会话**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-06

## 📝 仅报告 — 无人互动
- [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) [Bug] Windows desktop: "browser time zone is unavailable" blocks chat with British Columbia Standard Time
- [#15060](https://github.com/deepseek-ai/deepseek-harness/discussions/15060) [Bug] ACP profile ignores the signed-in DeepSeek account: dsh-acp-app hardcodes provider deepseek-official → notSignedIn (0.2.2-rc.5)
- [#15059](https://github.com/deepseek-ai/deepseek-harness/discussions/15059) [Bug] "The request body did not arrive in time" 400 is classified as INVALID_REQUEST, so a recoverable timeout ends the turn with no retry
- [#15056](https://github.com/deepseek-ai/deepseek-harness/discussions/15056) [Bug] registerMessageProjection() 注册的自定义事件导致 JSONL 会话无法恢复
- [#14873](https://github.com/deepseek-ai/deepseek-harness/discussions/14873) [Bug][macOS] Stale workspace ID hides all workspaces and chat history on 0.2.2-rc.5
- [#14924](https://github.com/deepseek-ai/deepseek-harness/discussions/14924) [Bug][Desktop 0.2.2-rc.5] Windows 上可安装 macOS-only 的 dsh-cua-bundle，随后核心 storage-domain 被顶替，工作区/历史会话不可见且无法卸载
- [#15054](https://github.com/deepseek-ai/deepseek-harness/discussions/15054) [Bug] 助手消息以文件链接开头时，从开头选中无法出现「引用文本」按钮（文件链接按钮被文本投影排除）
- [#15041](https://github.com/deepseek-ai/deepseek-harness/discussions/15041) [Bug] Sidebar resize handle covers the right side of the Workspaces scrollbar
- [#15039](https://github.com/deepseek-ai/deepseek-harness/discussions/15039) [Bug] web_fetch-ingested external content can permanently brick a session — provider content-risk rejections have no classification, circuit breaker, or repair path
- [#9292](https://github.com/deepseek-ai/deepseek-harness/discussions/9292) [Bug][fs-local] Files created by the write tool are always 0600 on POSIX, ignoring umask and defeating default ACLs
- [#15027](https://github.com/deepseek-ai/deepseek-harness/discussions/15027) [BUG] Session becomes unavailable ("conversation service unavailable through the session scope") when a large local repo tree + coding-repos.json are present
- [#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) [Bug] dsh-desktop 0.2.2-rc.5 crashes on startup with uncaught ECONNRESET from internal fetch; stale processes after quit make it recurrent (Windows)
- [#15045](https://github.com/deepseek-ai/deepseek-harness/discussions/15045) [Bug] 计划模式退出后，旧 plan-mode 系统提示仍随每次请求发送——模型被判为"仍在计划模式"
- [#15040](https://github.com/deepseek-ai/deepseek-harness/discussions/15040) [Bug] Desktop 0.2.2-rc.5: experimental Inspector rejected 403 in a loop (dsh-app://app origin) and never refreshes its bootstrap token
- [#15036](https://github.com/deepseek-ai/deepseek-harness/discussions/15036) [Bug][Windows] workspace-write 沙箱在 0.2.2-rc.5 下稳定触发 Node 24 管道 spawn EPERM 与 CPython 3.12+ 0o700/pytest WinError 5（附最小复现矩阵）
- [#14958](https://github.com/deepseek-ai/deepseek-harness/discussions/14958) [Bug] Windows 沙箱：私有临时目录被删除后，整个会话的受限执行会永久失效（附根因与可用补丁）
- [#12918](https://github.com/deepseek-ai/deepseek-harness/discussions/12918) [Bug][WSL] 「打开方式」应用列表必然失败：associations.ps1 的 Linux 临时路径被原样传给 Windows powershell.exe -File
- [#15032](https://github.com/deepseek-ai/deepseek-harness/discussions/15032) [Bug] grep / glob 工具把 ripgrep exit code 2 当作彻底失败，丢弃 stdout 中已搜到的有效匹配（Windows 上被锁文件高频触发）
- [#14471](https://github.com/deepseek-ai/deepseek-harness/discussions/14471) [Bug] 压缩后回复正文开头出现 "You are a helpful assistant."（instructions 兜底值泄漏）
- [#15028](https://github.com/deepseek-ai/deepseek-harness/discussions/15028) [Bug] 0.2.2-rc.5 Desktop: session created from DSH Go remote is missing from left Workspace list after refresh
- [#8088](https://github.com/deepseek-ai/deepseek-harness/discussions/8088) [BUG] Compaction happens every few steps for no reason, context is only around 50% of maximum
- [#15009](https://github.com/deepseek-ai/deepseek-harness/discussions/15009) [Bug] Composer TPS pill reports impossible values (up to 12,700 tok/s) — ΣoutputTokens / Σ(completedTime−firstTokenTime) has no floor on the denominator
- [#14495](https://github.com/deepseek-ai/deepseek-harness/discussions/14495) [Bug][阻断性回归] npm 新版 v0.2.3-alpha.3 仍可复现：切换 worktree 后，同一 PTC 会话的 run_code 全部失败
- [#15005](https://github.com/deepseek-ai/deepseek-harness/discussions/15005) [Bug] A message injected without `role`/`id` is persisted, then every turn fails with 422 "missing field `role`" — and the session may not reopen
- [#13505](https://github.com/deepseek-ai/deepseek-harness/discussions/13505) [Bug][Plugin Manager] Refresh and local .tgz install fail after private registry provenance is lost
- [#15017](https://github.com/deepseek-ai/deepseek-harness/discussions/15017) [Bug][Windows] 桌面端冷启动偶发「fetch failed / ECONNRESET」致命错误，authenticateWebHost 的一次回环握手失败会终止整个启动
- [#15016](https://github.com/deepseek-ai/deepseek-harness/discussions/15016) [BUG] verify-node-next-types 在 typescript7 与 tsrs 下因 preserveSymlinks 路径爆炸而 OOM

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-07T05:44:39.386Z_