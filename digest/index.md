# DSH Bug Watch — 2026-12-17

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 128

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#15564](https://github.com/deepseek-ai/deepseek-harness/discussions/15564) **[Bug] Desktop 0.3.0-rc.1「账号与余额 → 查询用量」内嵌页无鉴权，消费金额/请求次数/tokens 恒为 0**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-15

## 📝 仅报告 — 无人互动
- [#15150](https://github.com/deepseek-ai/deepseek-harness/discussions/15150) [Bug] User steering during multi-tool execution does not stop unstarted subsequent tools in the same step
- [#14099](https://github.com/deepseek-ai/deepseek-harness/discussions/14099) [Bug] 0.2.2-rc.5 冷启动从 ~9s 回归到 ~31–36s：约 20 秒纯 CPU 耗在 ESM 模块解析（Windows）
- [#15147](https://github.com/deepseek-ai/deepseek-harness/discussions/15147) [Bug] Token meter ignores provider-reported usage below its 4-chars/token estimate and compacts prematurely
- [#15146](https://github.com/deepseek-ai/deepseek-harness/discussions/15146) [Bug] Stream reader hangs after terminal completion events (response.completed / finish_reason: stop) when the server keeps the connection open
- [#15144](https://github.com/deepseek-ai/deepseek-harness/discussions/15144) [Bug] SSE keepalive comments, Anthropic pings, and Responses progress events do not reset the stream idle watchdog
- [#15141](https://github.com/deepseek-ai/deepseek-harness/discussions/15141) [Bug] github-copilot route replays Claude thinking blocks and GPT encrypted_content, causing 400 errors on follow-up turns
- [#15892](https://github.com/deepseek-ai/deepseek-harness/discussions/15892) [Bug] DeepSeek Harness + deepseek-flash 在返回最终 JSON 前反复调用 pwsh，单轮连续 2,034 次无效打印
- [#15890](https://github.com/deepseek-ai/deepseek-harness/discussions/15890) [Bug][macOS][Desktop 0.3.0-rc.3] 恢复约 40 万字符的未发送草稿后窗口反复无响应，主线程卡在辅助功能查询
- [#15138](https://github.com/deepseek-ai/deepseek-harness/discussions/15138) [Bug] OpenAI Responses replays overlong call_id and reasoning item IDs (>64 chars) verbatim
- [#15887](https://github.com/deepseek-ai/deepseek-harness/discussions/15887) [Bug][Desktop] 在线更新插件后 preset 导入旧嵌套依赖路径 ENOENT（HMR 解析缓存未失效）
- [#15137](https://github.com/deepseek-ai/deepseek-harness/discussions/15137) [Bug] Anthropic requests still replay historical thinking blocks after switching reasoningEffort to off
- [#15134](https://github.com/deepseek-ai/deepseek-harness/discussions/15134) [Bug] Gemini stream crashes on trailing [DONE] marker and misreports mid-stream 429 errors as incomplete JSON
- [#15132](https://github.com/deepseek-ai/deepseek-harness/discussions/15132) [Bug] Responses API parser ignores terminal-only items in response.completed and aborts on missing output_item.done
- [#15884](https://github.com/deepseek-ai/deepseek-harness/discussions/15884) [BUG]pasted (unsent) image attachments are lost when switching sessions, without warning
- [#15879](https://github.com/deepseek-ai/deepseek-harness/discussions/15879) [Bug] macOS 桌面端升级到 v0.3.0-rc.3 后启动失败（cordis.patch.yml 校验）
- [#15883](https://github.com/deepseek-ai/deepseek-harness/discussions/15883) [BUG]session log writer produces multi-line first frame that its own validator rejects — sessions silently filtered from workspace
- [#15882](https://github.com/deepseek-ai/deepseek-harness/discussions/15882) [Bug] Desktop 0.3.0-rc.3: 内嵌 Inspector DevTools 与 Client ingest 在 dsh-app://app 下均连不上（CSP 拦截 ws://app 与 /ingest 403）
- [#15131](https://github.com/deepseek-ai/deepseek-harness/discussions/15131) [Bug] OpenAI-compatible streamed tool calls drop later function.name chunks on same ID
- [#15128](https://github.com/deepseek-ai/deepseek-harness/discussions/15128) [Bug] Responses API done snapshot unconditionally overwrites streamed tool call arguments
- [#15418](https://github.com/deepseek-ai/deepseek-harness/discussions/15418) [Bug][Web] Backspace does nothing at soft-wrap line boundaries in Firefox (Lexical Selection.modify)
- [#15756](https://github.com/deepseek-ai/deepseek-harness/discussions/15756) [Bug] 0.3.0-rc.2 Windows 桌面版：创建任意工作区后桌面窗口的全部 API 请求失败（Failed to fetch），必须重启应用
- [#15187](https://github.com/deepseek-ai/deepseek-harness/discussions/15187) [bug]请求体在孤立 UTF-16 代理字符处静默截断，导致会话无法继续
- [#15864](https://github.com/deepseek-ai/deepseek-harness/discussions/15864) [Bug] Markdown image references in assistant messages render alt text instead of the image
- [#15866](https://github.com/deepseek-ai/deepseek-harness/discussions/15866) [Bug][Windows] workspace-write 沙箱从实现根上就是坏的：拿“每条命令前改写目标目录 DACL+SACL”当硬前置，默认目录必死 Win32 5，失败后还引导逐条 danger-full-access 让用户点审批点到手抽筋
- [#15865](https://github.com/deepseek-ai/deepseek-harness/discussions/15865) [BUG] CUA 在安装了 AMD 显卡驱动的 Windows 系统截图失败，错误码 0xC000000D
- [#15859](https://github.com/deepseek-ai/deepseek-harness/discussions/15859) [Bug] Computer Use native build fails on Xcode 26 / Swift 6.2 (SendingRisksDataRace in AXWorker, WindowShow)
- [#15858](https://github.com/deepseek-ai/deepseek-harness/discussions/15858) [BUG] [0.3.0 rc3] DSH桌面端触摸键盘弹出后输入框不跟随上移
- [#15857](https://github.com/deepseek-ai/deepseek-harness/discussions/15857) [Bug] Subagent runaway loop: no per-turn step/token budget + interrupt_agent disabled by default (1.1B tokens consumed)
- [#13257](https://github.com/deepseek-ai/deepseek-harness/discussions/13257) [Bug] workflow agent() does not consult the subagent model-selection policy
- [#6454](https://github.com/deepseek-ai/deepseek-harness/discussions/6454) [Bug] dsh-llm-pi-ai: discoverModels 对目录内置 provider 直接短路，"获取可用模型"永远拿不到新模型（opencode-go / deepseek-v4.1-flash 为例）
- [#15854](https://github.com/deepseek-ai/deepseek-harness/discussions/15854) [Bug] present hardcodes “at most 4” regardless of maxFiles and can omit requested files
- [#15851](https://github.com/deepseek-ai/deepseek-harness/discussions/15851) [Bug] CUA cleanup deletes referenced attachments and breaks the conversation with TRANSPORT errors
- [#15845](https://github.com/deepseek-ai/deepseek-harness/discussions/15845) [Bug] Restart makes sessions with explicit reasoningEffort unreadable; messages lost
- [#15843](https://github.com/deepseek-ai/deepseek-harness/discussions/15843) [Bug] Windows: exited Godot/dotnet child processes remain as zero-thread process objects (suspected handle retention)
- [#15839](https://github.com/deepseek-ai/deepseek-harness/discussions/15839) [Bug] 持久 pwsh 启动 preamble 反复回显，把 terminal scrollback 撑到 1~2MB（0.3.0-rc.3，Windows，第三方插件已禁用）
- [#7915](https://github.com/deepseek-ai/deepseek-harness/discussions/7915) [Bug] 工作区常驻 Low 完整性标签导致资源管理器把所有文件显示为"来自其他计算机"，且"解除锁定"显示找不到该文件必然失败，移动文件时警告"这些文件可能对你的计算机有害 你的Internet安全设置阻止打开一个或多个文件"
- [#15835](https://github.com/deepseek-ai/deepseek-harness/discussions/15835) [Bug] Windows 插件详情页的组件描述使用了错误的等宽字体
- [#15833](https://github.com/deepseek-ai/deepseek-harness/discussions/15833) [Bug][Web] 0.3.0-rc.2：输入 `@` 时选择器严重卡顿，选中后输入持续卡顿 / Severe `@` picker lag and persistent typing lag after selection
- [#15830](https://github.com/deepseek-ai/deepseek-harness/discussions/15830) [Bug][Safari/WebKit] 顶部「显示会话面板」按钮被折叠态的 activity island 撑宽到约 434px（grid-template-columns: 0fr 在 WebKit 下不收缩 flex item 宽度）
- [#15802](https://github.com/deepseek-ai/deepseek-harness/discussions/15802) [Bug] Windows: workspace-changes git probe leaves an idle subprocess runner alive; session stuck running, Stop has no effect
- [#6714](https://github.com/deepseek-ai/deepseek-harness/discussions/6714) [Bug][Windows] Confined grandchildren with piped stdio fail with `EACCES` and raise a desktop `0xC0000142` hard-error dialog
- [#15750](https://github.com/deepseek-ai/deepseek-harness/discussions/15750) [Bug][Windows] 缺 glab 时「代码评审」页常驻「读取 gitlab.com 的列表失败：<乱码>」，且 GitLab provider 默认注册
- [#13524](https://github.com/deepseek-ai/deepseek-harness/discussions/13524) [Bug] Model-switch compaction asks the unavailable previous model for the summary and drops the user's input
- [#1859](https://github.com/deepseek-ai/deepseek-harness/discussions/1859) Bug: session search crashes with `RangeError: Invalid string length` on large sessions (root cause + fix)
- [#15829](https://github.com/deepseek-ai/deepseek-harness/discussions/15829) [Bug][Desktop] 升级后打开 DSH 出现整机严重卡顿，疑似内存泄漏
- [#7877](https://github.com/deepseek-ai/deepseek-harness/discussions/7877) [Bug][Windows] MSYS2/Git Bash 无法在 ACL 沙箱下运行：couldn't create signal pipe, Win32 error 5（cmd/pwsh 同沙箱正常）
- [#15307](https://github.com/deepseek-ai/deepseek-harness/discussions/15307) [Bug] TRANSPORT error on every request (Windows Desktop, clean install, API key never used)
- [#15819](https://github.com/deepseek-ai/deepseek-harness/discussions/15819) [Bug] Long session loops on reconnect through a tunnel/proxy: a single 10.95 MB item:snapshot frame; permessage-deflate brings it to 5.36 MB (0.3.0-rc.2)
- [#15687](https://github.com/deepseek-ai/deepseek-harness/discussions/15687) [Bug][Desktop] 执行主机（exec-host）连不上：Electron 宿主与远端受管 Node 24.22.3 的 v8 序列化格式不兼容（16 vs 15）
- [#15813](https://github.com/deepseek-ai/deepseek-harness/discussions/15813) [Bug][Web][Windows] dsh web 主 host node 内存暴涨至 41.7GB（0.3.0-rc.2，多次发生，强杀后整个 DSH 退出）
- [#14605](https://github.com/deepseek-ai/deepseek-harness/discussions/14605) [Bug][0.2.3-alpha.3] ui-primitives Menu: dependency-less effect calls setExternalAnchor every render → React 19 error #185 during streaming turns
- [#15811](https://github.com/deepseek-ai/deepseek-harness/discussions/15811) [Bug] [0.3.0-rc.2] 卡顿严重，无法自行恢复
- [#15810](https://github.com/deepseek-ai/deepseek-harness/discussions/15810) [Bug] [0.3.0-rc.2] subagent_fork 不继承父会话已加载的延迟 MCP 工具（如 load_tools），导致高上下文并发 fork 连续两轮 0% 缓存命中
- [#15809](https://github.com/deepseek-ai/deepseek-harness/discussions/15809) [Bug] [0.3.0-rc.2] 长时间推理后切换会话导致界面卡死，ui-trajectory 存在近似 O(n²) 的性能问题
- [#15807](https://github.com/deepseek-ai/deepseek-harness/discussions/15807) [Bug] Workspace paths containing "$" are corrupted by String.replace(All) in Open in App and profile resolution
- [#15805](https://github.com/deepseek-ai/deepseek-harness/discussions/15805) [Bug] Compaction fails on tiny auto-selected ranges: retention is priced on the message surface while pressure uses the usage baseline, and shrink failures are not retried
- [#15803](https://github.com/deepseek-ai/deepseek-harness/discussions/15803) [Bug][Web 0.3.0-rc.2] 点击「更新」后插件消失：pnpm 已移除旧包再报 ERR_PNPM_IGNORED_BUILDS，DSH 未恢复旧版
- [#15801](https://github.com/deepseek-ai/deepseek-harness/discussions/15801) [Bug][Windows] CUA helper exits before readiness: NATIVE_STARTUP lifetime Job could not be created (Win32 error 1314)
- [#15793](https://github.com/deepseek-ai/deepseek-harness/discussions/15793) [Bug][0.3.0-rc.2] A price followed by a shell command in the same paragraph is rendered as inline math ($10, then run $(...))
- [#15788](https://github.com/deepseek-ai/deepseek-harness/discussions/15788) [Bug][Windows] 自动升级失败：安装目录被进程 CWD 占用导致 MoveFileExW error 32（0.2.2-rc.5 → 0.3.0-rc.2）
- [#15784](https://github.com/deepseek-ai/deepseek-harness/discussions/15784) [Bug] Windows Desktop: desktop host exits 0xFFFF7003 (Crashpad "not connected") during long sessions — no minidump, seen on 0.2.2-rc.5 and 0.3.0-rc.2
- [#10806](https://github.com/deepseek-ai/deepseek-harness/discussions/10806) [Bug] session_search fails intermittently on large histories: `persistence observation did not stabilize after one retry`
- [#15781](https://github.com/deepseek-ai/deepseek-harness/discussions/15781) [Bug][Windows][0.3.0-rc.2] workspace-write denies all file writes when the workspace path crosses a junction / volume mount point
- [#15773](https://github.com/deepseek-ai/deepseek-harness/discussions/15773) Bug: 新建会话首条消息前切换权限预设，每次点击都会排队一条策略变更通知 / Permission preset flips before the first message queue a switch notice per click
- [#15725](https://github.com/deepseek-ai/deepseek-harness/discussions/15725) [Bug] agent-team 的 defaultEnabled 对 Web「新会话」不生效：空白 Session 复用走 resume，被 source===startup 挡住
- [#15769](https://github.com/deepseek-ai/deepseek-harness/discussions/15769) [Bug] Desktop 0.3.0-rc.2：profile cordis.patch.yml 出现重复 YAML key 后 Desktop 启动直接 fatal，且导致已失败的会话无法继续（附崩溃日志与最小修复建议）
- [#15768](https://github.com/deepseek-ai/deepseek-harness/discussions/15768) [Bug] Desktop 0.3.0-rc.2：profile cordis.patch.yml 出现重复 YAML key 后 Desktop 启动直接 fatal，且导致已失败的会话无法继续（附崩溃日志与最小修复建议）
- [#15766](https://github.com/deepseek-ai/deepseek-harness/discussions/15766) [Bug] send_message 向已完成的子代理发送消息时，应明确「续做」或返回 AGENT_TERMINATED（0.3.0-rc.2，附补丁）
- [#15765](https://github.com/deepseek-ai/deepseek-harness/discussions/15765) [Bug] subagent 先发进度 send_message 后，内容不同的最终报告仍被 omitClosingText 静默省略（0.3.0-rc.2，附补丁）
- [#15630](https://github.com/deepseek-ai/deepseek-harness/discussions/15630) [Bug][Desktop][Windows] 下载完成后最小化主窗口导致「安装并重启」永久转圈（0.2.2-rc.5 / 0.3.0-rc.2）
- [#15758](https://github.com/deepseek-ai/deepseek-harness/discussions/15758) [Bug][WIndows] Low integrity label from workspace-write sandbox leaks to user executables inside the workspace and breaks them
- [#10830](https://github.com/deepseek-ai/deepseek-harness/discussions/10830) [Bug] 桌面端启动不可恢复：每次启动铸一枚 30 天 dsh-auth-* cookie，约 70 次后 Cookie 头越 16 KB → 431 → "desktop welcome: Web authentication failed"
- [#15743](https://github.com/deepseek-ai/deepseek-harness/discussions/15743) [Bug] 上下文压缩后重进会话，对话视图少显示一段消息
- [#15751](https://github.com/deepseek-ai/deepseek-harness/discussions/15751) [Bug] plugin_manager 禁用需重启的插件时返回 overridden（实际是重启后生效）
- [#15749](https://github.com/deepseek-ai/deepseek-harness/discussions/15749) [Bug][Windows] 安装目录父目录不可写（如 D:\Program Files）导致 0.3.0 更新/安装静默失败，无提示无日志
- [#7905](https://github.com/deepseek-ai/deepseek-harness/discussions/7905) [Bug] 切会话或刷新后，输入区里粘贴的图永久消失：`session/attachment` 拒绝返回未被会话日志引用的图片（根因已定位，附绕过方案） / Pasted-but-unsent images vanish forever after a session switch or a reload: `session/attachment` refuses images the session log never referenced (root cause located, workaround included)
- [#15737](https://github.com/deepseek-ai/deepseek-harness/discussions/15737) [Bug] macOS: linked plugin manifest read spins under TCC denial, exhausts tccd 512-thread limit and wedges the whole system (0.3.0-rc.2)
- [#15640](https://github.com/deepseek-ai/deepseek-harness/discussions/15640) [Bug] 单条会话 header.cwd 与文件路径不一致时抛裸 Error，阻塞 WorkspaceRegistry 初始化并连带全部工作区/会话管理服务不可用
- [#15731](https://github.com/deepseek-ai/deepseek-harness/discussions/15731) [Bug][Linux] 0.3.0-rc.2 开发模式 Desktop Host 读取图片时崩溃：sharp 原生后端与 Electron GLib 冲突
- [#15729](https://github.com/deepseek-ai/deepseek-harness/discussions/15729) [Bug][Windows] 0.3.0-rc.2 更新失败的两个连环根因：PATH 中的 resources\runtime\cli\bin 被 VS Code 自动监听致 MoveFileExW 报 Error 5；及 ELECTRON_RUN_AS_NODE 子进程致静默更新 11s 后无提示退出
- [#7138](https://github.com/deepseek-ai/deepseek-harness/discussions/7138) [Bug] Turn changed-files card attributes a concurrent writer's changes to this session (workspace-wide git snapshot, no per-session attribution)
- [#15095](https://github.com/deepseek-ai/deepseek-harness/discussions/15095) [Bug] Steering/interrupt failures are silent: client drops session/steer-unavailable and session/queue-item-not-found
- [#14989](https://github.com/deepseek-ai/deepseek-harness/discussions/14989) [Bug] agent.followup() can be silently dropped when the agent is running — the message exists only in agent/inbox/spliced, never as a user/message
- [#14877](https://github.com/deepseek-ai/deepseek-harness/discussions/14877) [Bug] Queued next-turn inbox messages are stranded forever if the active turn fails with an error
- [#14795](https://github.com/deepseek-ai/deepseek-harness/discussions/14795) [BUG] Reasoning-only responses are silently treated as completed turns (empty reply)
- [#15331](https://github.com/deepseek-ai/deepseek-harness/discussions/15331) Bug: dsh-subagent 将 subagent:delegation 上下文注册进父窗 global 层，root 会话被误标为子代理
- [#15722](https://github.com/deepseek-ai/deepseek-harness/discussions/15722) [Bug] Empty provider tool-call id wedges the V4 session log (pi-ai adapter)
- [#15727](https://github.com/deepseek-ai/deepseek-harness/discussions/15727) [Bug] Malformed tool call (empty id/name) is persisted as-is: later turns fail and the session won't load (0.2.1-rc.5; same code path in 0.3.0-rc.2)
- [#15703](https://github.com/deepseek-ai/deepseek-harness/discussions/15703) [Bug] 等待提问答复时 dsh-timeline 每分钟重试同一超窗快照：7 小时 368 次失败仍记用量 / dsh-timeline retries one over-window snapshot every minute during ask_user_question wait: 368 failures in 7h with usage recorded (0.3.0-rc.2)
- [#7438](https://github.com/deepseek-ai/deepseek-harness/discussions/7438) [BUG] @deepseek-ai/dsh@0.1.5-rc.2 fails to install: ETARGET for @deepseek-ai/dsh-client-ui-sidebar-documentpreview@^0.1.5-rc.3
- [#15441](https://github.com/deepseek-ai/deepseek-harness/discussions/15441) [Bug] Execution Host handshake fails between Desktop Electron and stock Node.js with the same Node version (0.3.0-rc.1)
- [#15716](https://github.com/deepseek-ai/deepseek-harness/discussions/15716) [Bug] 0.3.0-rc.2 Desktop Windows: forking a large session (108 MB zstd / ~376 MB decoded / 90,924 events) crashes host with V8 heap OOM (exit 134) before child log is written
- [#14370](https://github.com/deepseek-ai/deepseek-harness/discussions/14370) [Bug][macOS][Computer Use] Native helper fails to compile on Xcode 26.3 / Swift 6.2.4 (SendingRisksDataRace in AXWorker.swift) — provider never activates
- [#14006](https://github.com/deepseek-ai/deepseek-harness/discussions/14006) [Bug] Host process repeatedly crashes with V8 heap OOM (exit 134): heap dominated by ~8M string objects; skill-catalog system-reminder duplicated into Session.messages every turn
- [#14871](https://github.com/deepseek-ai/deepseek-harness/discussions/14871) [Bug] Raising provider.timeoutMs does not raise the default streamIdleTimeoutMs ceiling (300s)
- [#15706](https://github.com/deepseek-ai/deepseek-harness/discussions/15706) [Bug][Web][DockKit] 右侧栏缩窄后选中的文档标签完全不可见，恢复宽屏也不一定回到可视区
- [#15700](https://github.com/deepseek-ai/deepseek-harness/discussions/15700) [Bug][Web][0.3.0-alpha.1] 侧边栏终端打开/切换时单帧卡顿 3.5–4.3 秒：xterm DOM renderer 逐字符测量触发强制布局
- [#14963](https://github.com/deepseek-ai/deepseek-harness/discussions/14963) [Bug] 安装时选了自定义安装位置，自动更新会在默认目录再装一套：两套并存、版本分裂、插件被误判「异常」
- [#15702](https://github.com/deepseek-ai/deepseek-harness/discussions/15702) [Bug][Windows Desktop 0.3.0-rc.2] NodeJS 诊断的 ws://app 连接被 CSP 拦截，Host CPU 采样显示「无法读取采样」
- [#15704](https://github.com/deepseek-ai/deepseek-harness/discussions/15704) [Bug][Web] 0.3.0-rc.2 首次启动的「预览版说明」仍显示 0.2（八种语言的 welcomeBody）
- [#15695](https://github.com/deepseek-ai/deepseek-harness/discussions/15695) [Bug][macOS][Computer Use] macOS 12.7.6 开启后 helper 启动即崩溃（缺少 Foundation 符号），界面只报 NATIVE_IO
- [#15694](https://github.com/deepseek-ai/deepseek-harness/discussions/15694) [Bug][Windows] CUA helper fails from pnpm global install: .NET assembly path hits 260-char MAX_PATH (NATIVE_IO)
- [#15688](https://github.com/deepseek-ai/deepseek-harness/discussions/15688) [bug] Web UI over HTTP: question option cards render but Submit is silently ignored (canSubmit=false)
- [#11523](https://github.com/deepseek-ai/deepseek-harness/discussions/11523) [Bug] Windows ACL sandbox: MSYS binaries die at NtCreateDirectoryObject(\BaseNamedObjects\...) with 0xC0000022 — git push misreports it as a remote error
- [#14399](https://github.com/deepseek-ai/deepseek-harness/discussions/14399) [Bug] Windows 10：computer-use 所有窗口截图失败，报 WINDOW_CHANGED
- [#15682](https://github.com/deepseek-ai/deepseek-harness/discussions/15682) [Bug][Windows] Markdown file link opens as /C:/... and preview reports the file missing
- [#15681](https://github.com/deepseek-ai/deepseek-harness/discussions/15681) [Bug] 大量 write 数据导致会话无法打开 / Large write payloads push session history past V8’s string limit (0.3.0-rc.2)
- [#15679](https://github.com/deepseek-ai/deepseek-harness/discussions/15679) [Bug] Stale plan-review card after a WebSocket reconnect is answered with the old clientId and rejected: "Remote event result belongs to another Peer" (0.3.0-rc.2)
- [#15676](https://github.com/deepseek-ai/deepseek-harness/discussions/15676) [Bug] DeepSeek Flash burns all 256K output tokens on reasoning (0 answer text) then Desktop freezes and repeatedly reconnects
- [#11441](https://github.com/deepseek-ai/deepseek-harness/discussions/11441) [Bug] 20–90 s blackout after the first Web UI load: sync process.report.getReport() in the flock libc probe (0.2.1-rc.2, WSL2 + Clash DNS)
- [#6441](https://github.com/deepseek-ai/deepseek-harness/discussions/6441) [Bug][WSL2] dsh web freeze: sync reverse DNS in flock libc probe (missing excludeNetwork)
- [#15569](https://github.com/deepseek-ai/deepseek-harness/discussions/15569) Bug report: CUA getScreenshot() always fails with WINDOW_CHANGED on Windows 10 22H2
- [#4276](https://github.com/deepseek-ai/deepseek-harness/discussions/4276) Bug: acp permission requests carry only toolCallId, so no client can describe what it is approving
- [#15649](https://github.com/deepseek-ai/deepseek-harness/discussions/15649) [Bug][Safety] 0.3.0-rc.2 (Windows): PowerShell $home 只读变量赋值失败后继续执行 Remove-Item，误删用户主目录
- [#15648](https://github.com/deepseek-ai/deepseek-harness/discussions/15648) [Bug][macOS] 0.3.0-rc.2 主进程 Chrome_IOThread 触发 PartitionAlloc 虚拟地址池耗尽崩溃（EXC_BREAKPOINT / va_size，Memory Tag 253 分裂至 286,288 regions）
- [#15646](https://github.com/deepseek-ai/deepseek-harness/discussions/15646) [Bug][Windows][CUA] typeText 丢失换行：\n / \r\n 都变成无换行，Notepad 中读回 AB（0.3.0-rc.2）
- [#15644](https://github.com/deepseek-ai/deepseek-harness/discussions/15644) [Bug] 0.3.0-rc.2: v3->v4 migration fails ~1 in 3 with "current session generation changed during verification": the identity check trips on its own fsynced stage file, reported as stored-log corruption
- [#15352](https://github.com/deepseek-ai/deepseek-harness/discussions/15352) [Bug] Windows: "Show file location" fails with spawn ENOENT when PATH lacks %SystemRoot%
- [#11561](https://github.com/deepseek-ai/deepseek-harness/discussions/11561) [Bug] ask_user_question renders TeX literally in the question title and option labels — only question.detail is wired to MarkdownText
- [#9325](https://github.com/deepseek-ai/deepseek-harness/discussions/9325) [Bug] browser-auth 会话 cookie 硬编码 SameSite=Strict：跨站发起的入口导航（含 OAuth 登录回跳）必现 401、刷新才恢复
- [#15642](https://github.com/deepseek-ai/deepseek-harness/discussions/15642) Bug: hot-changing a permission preset to approval: ask in a live session locks all writes (DSHA_DESTRUCTIVE_BLOCKED: No usable one-time approval channel)
- [#15641](https://github.com/deepseek-ai/deepseek-harness/discussions/15641) [Bug][Plugin Manager] Discover 将 npm 依赖的 404 误报为 GitHub 不可达，重试时无法更换安装源
- [#15635](https://github.com/deepseek-ai/deepseek-harness/discussions/15635) [Bug] 0.3.0-rc.2: `system/message` persistence fails with "carries non-JSON-serializable data" when a plugin adds a system-prompt section without `order`
- [#15133](https://github.com/deepseek-ai/deepseek-harness/discussions/15133) [Bug] DSH Host 因内置 undici 的 HTTP/2 孤儿流未捕获错误而退出（InformationalError: socket idle timeout）
- [#15632](https://github.com/deepseek-ai/deepseek-harness/discussions/15632) [Bug] Windows桌面版 0.3.0-rc.1 启动崩溃：ECONNRESET 与 fs-sandbox 服务冲突
- [#15624](https://github.com/deepseek-ai/deepseek-harness/discussions/15624) [Bug][Windows Desktop] RDP 远程桌面会话下 window.getScreenshot() 恒报 WINDOW_CHANGED
- [#15581](https://github.com/deepseek-ai/deepseek-harness/discussions/15581) [Bug] IM 斜杠命令全部失效：parseCommand() 与 normalize() 不兼容（dsh-im 0.3.0-rc.1）

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-17T04:18:11.427Z_