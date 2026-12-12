# DSH Bug Watch — 2026-12-12

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 75

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#14381](https://github.com/deepseek-ai/deepseek-harness/discussions/14381) **[Bug] Reusing a blank Session keeps a replaced preset definition: the new conversation runs the previous tool surface**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-11
- [#15335](https://github.com/deepseek-ai/deepseek-harness/discussions/15335) **[Bug] 高刷屏（240Hz）：spinner 的 SVG 动画导致每帧完整布局重算，渲染进程单核饱和，输入法打字卡顿**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-11

## 📝 仅报告 — 无人互动
- [#15414](https://github.com/deepseek-ai/deepseek-harness/discussions/15414) [Bug] 0.3.0-rc1 版本无法新建会话和进入已有会话：TypeError: scopedTools.schemas is not a function
- [#12547](https://github.com/deepseek-ai/deepseek-harness/discussions/12547) [Bug] [0.2.2-rc.1] 侧边栏终端在 VTE 环境下每条命令回显内部 PS0 采样文本（bash）
- [#14141](https://github.com/deepseek-ai/deepseek-harness/discussions/14141) [Bug] dsh-http-proxy 下发给子进程的 NO_PROXY 含非标准条目 [::1]，导致 httpx 等按 URI 规则解析的客户端在构造阶段直接崩溃
- [#14514](https://github.com/deepseek-ai/deepseek-harness/discussions/14514) [Bug] NO_PROXY loopback injection writes "[::1]", crashing Python httpx 0.28+ (breaks httpx-based MCP servers)
- [#15413](https://github.com/deepseek-ai/deepseek-harness/discussions/15413) [Bug] 手机浏览器/PWA 弹出软键盘时输入框被遮挡，不随键盘上移
- [#14808](https://github.com/deepseek-ai/deepseek-harness/discussions/14808) [Bug] Tool call arguments with integers larger than Number.MAX_SAFE_INTEGER silently lose precision
- [#15180](https://github.com/deepseek-ai/deepseek-harness/discussions/15180) [Bug] Action tooltips stay pinned on screen after scrolling (fixed bubble, no scroll listener)
- [#15385](https://github.com/deepseek-ai/deepseek-harness/discussions/15385) [Bug][Web 0.2.2-rc.5] Deselected bundle keeps running and blocks uninstall: profile edit not applied to a long-lived host
- [#15401](https://github.com/deepseek-ai/deepseek-harness/discussions/15401) [Bug] Agent session search costs scale with hits, not with the page: 13-28 s for common queries after the index is built
- [#6098](https://github.com/deepseek-ai/deepseek-harness/discussions/6098) [bug][http-proxy] 导出给子进程的 NO_PROXY 携带方括号条目 [::1],Python httpx 直接拒收整个变量(0.1.5-rc.1 复现)
- [#15395](https://github.com/deepseek-ai/deepseek-harness/discussions/15395) [Bug] Synchronous client HMR polling can stall all desktop host requests on slow filesystem metadata reads
- [#14605](https://github.com/deepseek-ai/deepseek-harness/discussions/14605) [Bug][0.2.3-alpha.3] ui-primitives Menu: dependency-less effect calls setExternalAnchor every render → React 19 error #185 during streaming turns
- [#15394](https://github.com/deepseek-ai/deepseek-harness/discussions/15394) [Bug] profile 的 package.json 带 UTF-8 BOM 时启动直接崩溃（Unexpected token '\uFEFF'，readProfileManifest）
- [#15392](https://github.com/deepseek-ai/deepseek-harness/discussions/15392) [Bug] Windows Desktop v0.2.2-rc.5：右侧「任务管理」面板遮挡对话，无法拖拽调整宽度
- [#11826](https://github.com/deepseek-ai/deepseek-harness/discussions/11826) [Bug] pwsh rejects a repeated sandbox mode with a blank justification, while bash and fs accept it
- [#15388](https://github.com/deepseek-ai/deepseek-harness/discussions/15388) [Bug][Desktop][macOS arm64] inspector Worker ECONNRESET 后 Host source is closed 导致 Host 退出
- [#14388](https://github.com/deepseek-ai/deepseek-harness/discussions/14388) [Bug][Desktop][Linux] Host crashes with SIGTRAP in libuv-worker after GLib-GObject assertion storm from sharp/libvips in Electron Node mode
- [#15381](https://github.com/deepseek-ai/deepseek-harness/discussions/15381) [Bug] Per-agent workspace file index causes repeated full-tree scans; CPU scales with number of open conversations
- [#14370](https://github.com/deepseek-ai/deepseek-harness/discussions/14370) [Bug][macOS][Computer Use] Native helper fails to compile on Xcode 26.3 / Swift 6.2.4 (SendingRisksDataRace in AXWorker.swift) — provider never activates
- [#15361](https://github.com/deepseek-ai/deepseek-harness/discussions/15361) [Bug] A folder cannot be listed when one child cannot be resolved (symlink loop, protected folder)
- [#11084](https://github.com/deepseek-ai/deepseek-harness/discussions/11084) [Bug] A workspace registered at a path later replaced by a junction can never attach a session — its cwd resolves elsewhere, permanently
- [#9640](https://github.com/deepseek-ai/deepseek-harness/discussions/9640) [Bug] subagent_codex fails with `Product subagent failure (product: Codex; stage: turn; category: product-error)` and no diagnostic
- [#14414](https://github.com/deepseek-ai/deepseek-harness/discussions/14414) [Bug] /compact on a large Session: summarization bypasses the provider retry policy, and the failure text hides the cause
- [#274](https://github.com/deepseek-ai/deepseek-harness/discussions/274) [Bug] Follow-up can remain indefinitely queued during driver retirement
- [#15185](https://github.com/deepseek-ai/deepseek-harness/discussions/15185) [Bug] 切换到不声明推理档位的模型后，历史残留的 reasoningEffort 让会话永久不可用
- [#15027](https://github.com/deepseek-ai/deepseek-harness/discussions/15027) [BUG] Session becomes unavailable ("conversation service unavailable through the session scope") when a large local repo tree + coding-repos.json are present
- [#15369](https://github.com/deepseek-ai/deepseek-harness/discussions/15369) [Bug] A callback left by a disposed plugin throws "cannot get required service ... in inactive context", and `installFailLoud` turns it into a host exit
- [#15368](https://github.com/deepseek-ai/deepseek-harness/discussions/15368) [Bug] skill-filesystem adds one `watchFile` listener per missing skill root, so many roots under one parent trigger MaxListenersExceededWarning
- [#15366](https://github.com/deepseek-ai/deepseek-harness/discussions/15366) [Bug] A Claude Code subagent whose login expired, or that hit a usage limit, fails as an empty `invalid-result`
- [#15365](https://github.com/deepseek-ai/deepseek-harness/discussions/15365) [bug] Plugin Market experimental bundle fails silently on DSH 0.2.2-rc.5 Desktop
- [#15364](https://github.com/deepseek-ai/deepseek-harness/discussions/15364) [Bug] The web app manifest is fetched without cookies, so behind a sign-in proxy it fails with "Manifest: Line 1, column 1, Syntax error"
- [#15363](https://github.com/deepseek-ai/deepseek-harness/discussions/15363) [Bug] 侧边栏终端（@xterm/xterm）在移动端中文输入法输入全角“”后再输入"时，会将此前已输入内容整段重复发送
- [#15362](https://github.com/deepseek-ai/deepseek-harness/discussions/15362) [Bug] A workspace whose stored directory later became a link loses all its sessions
- [#15360](https://github.com/deepseek-ai/deepseek-harness/discussions/15360) [Bug] web_fetch omits a page as "unable to convert safely" when inline tags are left open
- [#15359](https://github.com/deepseek-ai/deepseek-harness/discussions/15359) [Bug] web_fetch returns only the page head for pages that are mostly inline script
- [#15358](https://github.com/deepseek-ai/deepseek-harness/discussions/15358) [Bug] "Sign in with ChatGPT" is withheld on the `openai` route because nothing supplies `LoginOptions.getDeviceId`
- [#15356](https://github.com/deepseek-ai/deepseek-harness/discussions/15356) [Bug] A restart during a manual `/compact` leaves the compaction open forever
- [#15355](https://github.com/deepseek-ai/deepseek-harness/discussions/15355) [Bug] A step gate that keeps refusing a turn makes schedule recovery wake the Agent again and again
- [#15354](https://github.com/deepseek-ai/deepseek-harness/discussions/15354) [Bug] A write to a child's stdin after the child closed it ends the host process (uncaught EPIPE)
- [#15352](https://github.com/deepseek-ai/deepseek-harness/discussions/15352) [Bug] Windows: "Show file location" fails with spawn ENOENT when PATH lacks %SystemRoot%
- [#9028](https://github.com/deepseek-ai/deepseek-harness/discussions/9028) [Bug] Desktop: after background reconnect every sidebar session title flashes to "未命名" (untitled) — projection stores cleared before refresh backfills (0.2.0-rc.2)
- [#15304](https://github.com/deepseek-ai/deepseek-harness/discussions/15304) [Bug] dsh-acp stdio (0.2.2-rc.5): one top-level JSON-RPC batch line wedges the server; session/new does not validate cwd or mcpServers
- [#11254](https://github.com/deepseek-ai/deepseek-harness/discussions/11254) [Bug] 冷启动时未实体化草稿会话误标为 blank: false 导致每次重启/重载重复堆叠孤立空会话 (附修复分支及单测)
- [#15331](https://github.com/deepseek-ai/deepseek-harness/discussions/15331) Bug: dsh-subagent 将 subagent:delegation 上下文注册进父窗 global 层，root 会话被误标为子代理
- [#15036](https://github.com/deepseek-ai/deepseek-harness/discussions/15036) [Bug][Windows] workspace-write 沙箱在 0.2.2-rc.5 下稳定触发 Node 24 管道 spawn EPERM 与 CPython 3.12+ 0o700/pytest WinError 5（附最小复现矩阵）
- [#9575](https://github.com/deepseek-ai/deepseek-harness/discussions/9575) [Bug Report] storage-json: writeAtomic 的 rename 在 Windows 上因目标文件被占用返回 EPERM，且失败即 fatal 终止宿主
- [#15305](https://github.com/deepseek-ai/deepseek-harness/discussions/15305) [Bug] open-in-app cannot launch Electron editors: ELECTRON_RUN_AS_NODE leaks from the desktop Host into spawned apps
- [#15344](https://github.com/deepseek-ai/deepseek-harness/discussions/15344) [Bug] Host 热重载触发 gateway/service-unavailable 后，workspace/follow 等客户端状态流永久断连，导致新建会话输入框置灰并提示「选择工作区」
- [#15343](https://github.com/deepseek-ai/deepseek-harness/discussions/15343) [Bug] Session deadlocks with INVALID_REQUEST: truncated tool result leaves a broken `\u` hex escape in history
- [#9710](https://github.com/deepseek-ai/deepseek-harness/discussions/9710) [Bug][Desktop/Win] 启动后约 80 秒单核满载 + 约 900 MB 读取：dsh-settings describe() 每次调用都重算整个 profile 组合
- [#15342](https://github.com/deepseek-ai/deepseek-harness/discussions/15342) [Bug] Markdown preview breaks entire rest of document on multi-line $$...$$ with same-line delimiters
- [#13223](https://github.com/deepseek-ai/deepseek-harness/discussions/13223) [Bug] 0.2.2-rc.3：session-search 在旧 v0 会话上必然失败——一条不可读日志仍会拖垮整个索引（已二分定位）
- [#11223](https://github.com/deepseek-ai/deepseek-harness/discussions/11223) [Bug] Windows workspace-write: 0xC0000142 comes from the token default DACL naming a non-restricting capability SID (corrected; follow-up to #8991 / #8067)
- [#15334](https://github.com/deepseek-ai/deepseek-harness/discussions/15334) [Bug] dsh-timeline persists full model requests; 96-97% of large session logs, drives host heap OOM (0.2.3-alpha.4)
- [#15307](https://github.com/deepseek-ai/deepseek-harness/discussions/15307) [Bug] TRANSPORT error on every request (Windows Desktop, clean install, API key never used)
- [#2593](https://github.com/deepseek-ai/deepseek-harness/discussions/2593) [Bug]Windows：Agent 用 Remove-Item $home 会清空用户主目录（$HOME 只读导致赋值失败）
- [#15314](https://github.com/deepseek-ai/deepseek-harness/discussions/15314) [Bug][macOS][Computer Use] cua paste 必然失败：AX 菜单树遍历无容错（AXChildren -25200）
- [#9589](https://github.com/deepseek-ai/deepseek-harness/discussions/9589) [Bug] dsh-llm-pi-ai: Codex outages classified PI_AI_ERROR, never retried
- [#9599](https://github.com/deepseek-ai/deepseek-harness/discussions/9599) [Bug] 桌面版「在编辑器中打开」对 Electron 系编辑器必然失败 —— ELECTRON_RUN_AS_NODE 泄漏到子进程
- [#15312](https://github.com/deepseek-ai/deepseek-harness/discussions/15312) [Bug] Watching a file outside the workspace enumerates its whole parent directory → unbounded fs backlog (0.2.2-rc.5, Windows)
- [#10834](https://github.com/deepseek-ai/deepseek-harness/discussions/10834) [Bug] DeepSeek DSML 标记泄漏进文本块（闭合标签与 think 标记）
- [#15302](https://github.com/deepseek-ai/deepseek-harness/discussions/15302) [Bug] Transport Error (ECONNABORTED) on large context due to single fetch() payload
- [#13902](https://github.com/deepseek-ai/deepseek-harness/discussions/13902) [Bug] Compaction overflow recovery deadlocks when the compacted span itself exceeds the model's context window
- [#13524](https://github.com/deepseek-ai/deepseek-harness/discussions/13524) [Bug] Model-switch compaction asks the unavailable previous model for the summary and drops the user's input
- [#15303](https://github.com/deepseek-ai/deepseek-harness/discussions/15303) [BUG] 桌面端启动：退出后子进程残留占满 CPU + locale 引导单次失败即判死（0.2.2-rc.5 / Windows 10）
- [#15301](https://github.com/deepseek-ai/deepseek-harness/discussions/15301) [Bug][macOS] shell.overlay 座位没有从窗口拖拽区让开：覆盖会话页头的插件浮层会整条丢点击
- [#15300](https://github.com/deepseek-ai/deepseek-harness/discussions/15300) [BUG][Desktop] 受限权限会话会把工作区根打上 Low 完整性标签；工作区是 ~/.dsh 时会连带废掉自带 python/node
- [#15273](https://github.com/deepseek-ai/deepseek-harness/discussions/15273) [Bug] a reasoning-only stop is accepted as success, so a degenerate provider completion ends the turn silently instead of raising EMPTY_RESPONSE
- [#15259](https://github.com/deepseek-ai/deepseek-harness/discussions/15259) [Bug] ctx.web.search()/fetch() let a provider's plain Error escape, so the tool result keeps failureCode: null
- [#15298](https://github.com/deepseek-ai/deepseek-harness/discussions/15298) [Bug] headless exits 1 with reason: null when the agent creates a goal and ends its turn (0.2.2-rc.5)
- [#15297](https://github.com/deepseek-ai/deepseek-harness/discussions/15297) [Bug][macOS] 搜狗多行自定义短语上屏失败：beforeinput 携带完整 data， 但 DOM 未写入，compositionend 后文本框反而缩短
- [#15296](https://github.com/deepseek-ai/deepseek-harness/discussions/15296) [Bug] Web: Markdown 链接以 file:// 开头时被当成外部 URL，点击静默无响应
- [#15290](https://github.com/deepseek-ai/deepseek-harness/discussions/15290) [Bug] Windows x64 桌面端 0.2.2-rc.3：workspace create failed, workspaceController unavailable（rc.5/rc.2/10-14 旧版均复现）

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-12T13:21:27.655Z_