# DSH Bug Watch — 2026-12-25

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 131

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#16414](https://github.com/deepseek-ai/deepseek-harness/discussions/16414) **[BUG]CUA 截图意见反馈：dsh0.3.0-rc.5 Windows 10 专业版 x64，build 19045 上 window.getScreenshot() 必定报 WINDOW_CHANGED**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-24

## 📝 仅报告 — 无人互动
- [#15183](https://github.com/deepseek-ai/deepseek-harness/discussions/15183) [Bug][0.2.3-alpha.4] vendor/http 的 file:/data: handler 大小写敏感比较 method，http.get() 读本地文件恒 405，im_send_file 在所有 IM adapter 上失败
- [#16548](https://github.com/deepseek-ai/deepseek-harness/discussions/16548) [Bug] Every translation failure collapses into one opaque error code
- [#16546](https://github.com/deepseek-ai/deepseek-harness/discussions/16546) [Bug] A single failed fragment reverts the whole reasoning block to the original, and streaming never retries
- [#16544](https://github.com/deepseek-ai/deepseek-harness/discussions/16544) [Bug] One malformed translator record permanently breaks reasoning translation for the whole Session
- [#16535](https://github.com/deepseek-ai/deepseek-harness/discussions/16535) [Bug][数据丢失] DSH 0.3.0-rc.4→rc.5 更新删除安装目录内的用户工作区
- [#16541](https://github.com/deepseek-ai/deepseek-harness/discussions/16541) [Bug][Windows] MP3 默认应用为「媒体播放器」时，打开菜单把网易云音乐标成默认并调用它
- [#14401](https://github.com/deepseek-ai/deepseek-harness/discussions/14401) [Bug] 归档会话不释放 persistent PTC 运行时进程：宿主连续运行 5 天累积 44 个闲置 Node 进程
- [#16536](https://github.com/deepseek-ai/deepseek-harness/discussions/16536) [Bug] 大 session 库下 session.list 同步全量扫描阻塞宿主事件循环 → WebSocket 被心跳踢断 → 重连再次全量刷新（0.3.0-rc.2, dsh web / WSL）
- [#15857](https://github.com/deepseek-ai/deepseek-harness/discussions/15857) [Bug] Subagent runaway loop: no per-turn step/token budget + interrupt_agent disabled by default (1.1B tokens consumed)
- [#16533](https://github.com/deepseek-ai/deepseek-harness/discussions/16533) [Bug][Desktop][Windows] 长时运行与超长会话恢复触发 Host V8 堆 OOM（exit 134）：全量历史常驻 + 无空闲回收 + timeline 每分钟重试风暴 + 崩溃弹窗截断丢失 FATAL 行
- [#16532](https://github.com/deepseek-ai/deepseek-harness/discussions/16532) [Bug] 0.4.0-alpha.1: run_code slice(-2000) splits 🐳 into lone surrogate U+DC33 → every request fails 400 "lone leading surrogate in hex escape"
- [#13902](https://github.com/deepseek-ai/deepseek-harness/discussions/13902) [Bug] Compaction overflow recovery deadlocks when the compacted span itself exceeds the model's context window
- [#16497](https://github.com/deepseek-ai/deepseek-harness/discussions/16497) [Bug] ToolResultPruner.pruneSession() truncates unread tool results during pressure compaction, contradicting keepUnread
- [#9552](https://github.com/deepseek-ai/deepseek-harness/discussions/9552) [Bug] 回归：0.2.0-rc.2 起，删除子代理会话目录不再从 UI 清除该条目
- [#9793](https://github.com/deepseek-ai/deepseek-harness/discussions/9793) [Bug] 工具调用被误输出为纯文本时完全静默：assistant 消息零 tool-call block，UI 仍显示「已完成」
- [#16410](https://github.com/deepseek-ai/deepseek-harness/discussions/16410) [Bug] 官方实验性插件 Claude Code / Codex 子智能体的说明文档未显示中文翻译（dsh-v0.4.0-alpha.1）
- [#16529](https://github.com/deepseek-ai/deepseek-harness/discussions/16529) [Bug][Windows] workspace-write labels only the existing root Low; pre-existing descendants stay Medium
- [#14241](https://github.com/deepseek-ai/deepseek-harness/discussions/14241) [Bug] Windows SSH 工作区新建会话失败，绑定时使用本地规则校验远端 cwd
- [#16526](https://github.com/deepseek-ai/deepseek-harness/discussions/16526) [Bug][Timeline] 深色主题下任务树下拉选项白底白字不可见 / White-on-white task-tree select options in dark theme
- [#16524](https://github.com/deepseek-ai/deepseek-harness/discussions/16524) [Bug][Windows Desktop 0.4.0-alpha.1] 插件安装失败后，下一次更新可能连带降级另一个独立插件
- [#11678](https://github.com/deepseek-ai/deepseek-harness/discussions/11678) [Bug] Anthropic Messages: reasoningEffort=max is silently clamped to high (budget_tokens=16384)
- [#16495](https://github.com/deepseek-ai/deepseek-harness/discussions/16495) [bug] Desktop SSH execution host unusable: Electron V8 15.2 protocol frames undecodable by standalone-Node daemons — root cause analyzed, fix proposed
- [#9064](https://github.com/deepseek-ai/deepseek-harness/discussions/9064) [Bug] session-query-sqlite: CJK substrings are not searchable, and one unreadable Session fails every search
- [#16516](https://github.com/deepseek-ai/deepseek-harness/discussions/16516) [Bug][0.4.0-alpha.1] ImActivityTracker closes the active turn early when compaction/prune replays a tool/result with an older turn number
- [#16510](https://github.com/deepseek-ai/deepseek-harness/discussions/16510) [Bug] installed PWA / cross-site top-level navigation gets 403 "forbidden" (Sec-Fetch-Site: cross-site)
- [#11441](https://github.com/deepseek-ai/deepseek-harness/discussions/11441) [Bug] 20–90 s blackout after the first Web UI load: sync process.report.getReport() in the flock libc probe (0.2.1-rc.2, WSL2 + Clash DNS)
- [#16508](https://github.com/deepseek-ai/deepseek-harness/discussions/16508) [Bug] Todo 面板结束后仍转圈，Goal 完成后仍显示「进行中的目标」
- [#15273](https://github.com/deepseek-ai/deepseek-harness/discussions/15273) [Bug] a reasoning-only stop is accepted as success, so a degenerate provider completion ends the turn silently instead of raising EMPTY_RESPONSE
- [#16503](https://github.com/deepseek-ai/deepseek-harness/discussions/16503) [Bug] 主题插件已选 DeepSeek 配色，桌面端启动加载页仍先显示宿主默认深色
- [#16502](https://github.com/deepseek-ai/deepseek-harness/discussions/16502) [bug]：请求优化影响使用体验：/goal设计缺陷，会触发持续刷新的循环报错
- [#16393](https://github.com/deepseek-ai/deepseek-harness/discussions/16393) [Bug] C++ 文件预览卡死 ~56 秒：cpp 语法前缀断言在 Shiki JS 正则引擎下指数级回溯（附修复与实测数据）
- [#13187](https://github.com/deepseek-ai/deepseek-harness/discussions/13187) [Bug] dsh-auth-* cookie overflow spans four releases (0.2.1-alpha.4 → 0.2.2-rc.1): measured evidence, why it stays unfixed, and a temporary janitor plugin (EN + 中文全文)
- [#16175](https://github.com/deepseek-ai/deepseek-harness/discussions/16175) [Bug][macOS 27.3][Computer Use] 辅助功能授权仍引导“拖入列表”，但 macOS 27.3 已改为“系统与 App 保护覆盖”且不接受拖放
- [#16498](https://github.com/deepseek-ai/deepseek-harness/discussions/16498) [Bug] ReactLoopAgent.turn() exits turn if a next-step message arrives while preStep() is awaiting
- [#16465](https://github.com/deepseek-ai/deepseek-harness/discussions/16465) [bug] workspace create failed: gateway/service-unavailable: typert gateway: workspace/create: active Service "workspaceController" is unavailable
- [#16488](https://github.com/deepseek-ai/deepseek-harness/discussions/16488) [Bug] 0.3.0-rc.4 / master：新会话首轮前执行输出型斜杠命令无任何界面反馈（chatViewDefinition.isActive 一刀切排除了 command 节点）
- [#16282](https://github.com/deepseek-ai/deepseek-harness/discussions/16282) [Bug] 侧边栏取消固定的面板在重启 DSH 后复位（pin 状态仅存内存，未持久化）
- [#16484](https://github.com/deepseek-ai/deepseek-harness/discussions/16484) [Bug] 0.4.0-alpha.1 原生 exec-host 远程工作区：右侧文件树/预览和终端仍使用本地占位目录
- [#423](https://github.com/deepseek-ai/deepseek-harness/discussions/423) [Bug Report] Windows 工作区：连接后外部创建/移入的子目录永远无法写入（capability ACE 永不补授）
- [#16472](https://github.com/deepseek-ai/deepseek-harness/discussions/16472) [Bug][DSH Next] 新会话首轮读取图片后触发 nginx 413，自动压缩和重试也失败
- [#16377](https://github.com/deepseek-ai/deepseek-harness/discussions/16377) [Bug][macOS CUA] One app with PID -1 can break listApps() and top-level getState()
- [#16463](https://github.com/deepseek-ai/deepseek-harness/discussions/16463) [bug] auto-review: a user-cancelled turn is reported as AutoReviewFailedError instead of cancel
- [#16247](https://github.com/deepseek-ai/deepseek-harness/discussions/16247) [Bug][Desktop/Windows] 更新卡在「安装并重启」转圈：下载完成后 windowShown() 等 show，最小化后从任务栏恢复只发 restore（0.3.0-rc.4 仍在）
- [#13350](https://github.com/deepseek-ai/deepseek-harness/discussions/13350) [Bug] attachment-local: read_image fails on a confined service with EACCES: permission denied, open "/"
- [#16457](https://github.com/deepseek-ai/deepseek-harness/discussions/16457) [Bug] 定时提醒遇断网（TRANSPORT/TIMEOUT）失败后不会补跑，网络恢复也不重试
- [#16401](https://github.com/deepseek-ai/deepseek-harness/discussions/16401) [Bug] Any stray .jsonl at the top level of a workspace folder under ~/.dsh/sessions blanks the whole workspace list
- [#16243](https://github.com/deepseek-ai/deepseek-harness/discussions/16243) [Bug] 会话运行中 session.v4.jsonl.zstd 被截断（133 KB → 6.5 KB），会话从列表消失且无法恢复
- [#16250](https://github.com/deepseek-ai/deepseek-harness/discussions/16250) [Bug][Windows 桌面端] 覆盖升级会清空位于安装目录内的 DSH_HOME 与工作区，导致全部会话、插件和用户文件丢失
- [#16409](https://github.com/deepseek-ai/deepseek-harness/discussions/16409) [Bug] mcp-manager drops maxInstructionBytes — official OpenAlex MCP never connects (50,862-byte instructions > 32,768; dsh 0.3.0-rc.5)
- [#16445](https://github.com/deepseek-ai/deepseek-harness/discussions/16445) [Bug][Linux] document_render 首次初始化 LibreOffice Kit 时，同步 DNS 反查阻塞主线程 269 秒
- [#16444](https://github.com/deepseek-ai/deepseek-harness/discussions/16444) [BUG] 部分 Node Package Registry 的 packument 省略自定义字段时，DSH 会以“declares no dsh.bundle”拒绝安装插件
- [#16441](https://github.com/deepseek-ai/deepseek-harness/discussions/16441) [Bug][Windows][CUA] One application that stops responding blocks the operations of all other applications
- [#16440](https://github.com/deepseek-ai/deepseek-harness/discussions/16440) [Bug][Windows][CUA] Applications opened through the helper are killed when the host exits or updates
- [#16439](https://github.com/deepseek-ai/deepseek-harness/discussions/16439) [Bug][Windows][CUA] Input for a dialog goes to its first field, or to the window behind it
- [#16438](https://github.com/deepseek-ai/deepseek-harness/discussions/16438) [Bug][Windows][CUA] Reading the accessibility tree takes the keyboard focus if the window has a classic edit control
- [#15866](https://github.com/deepseek-ai/deepseek-harness/discussions/15866) [Bug][Windows] workspace-write 沙箱从实现根上就是坏的：拿“每条命令前改写目标目录 DACL+SACL”当硬前置，默认目录必死 Win32 5，失败后还引导逐条 danger-full-access 让用户点审批点到手抽筋
- [#16431](https://github.com/deepseek-ai/deepseek-harness/discussions/16431) [Bug][Windows] 0.3.0-rc.5：关闭「自动电脑操作」后再打开，提示「设置未保存，请重试」
- [#6082](https://github.com/deepseek-ai/deepseek-harness/discussions/6082) [Bug] 0.1.5-alpha.2: published dsh-client-store omits Zustand/Immer runtime dependencies
- [#16425](https://github.com/deepseek-ai/deepseek-harness/discussions/16425) [Bug] DSH Desktop 0.3.0-rc.5 升级后官方飞书连接器仍停在 rc.4 被版本兼容检查禁用，每次升级都要手动重装
- [#16423](https://github.com/deepseek-ai/deepseek-harness/discussions/16423) [Bug][Security] 模型虚构“用户请求”并在无授权下新建项目、联网（DSH 0.3.0-rc.4，附日志与根因分析）
- [#16421](https://github.com/deepseek-ai/deepseek-harness/discussions/16421) Bug report: CUA window screenshot consistently reports WINDOW_CHANGED (static Win32 window, 100% scaling)
- [#16289](https://github.com/deepseek-ai/deepseek-harness/discussions/16289) [bug] host-authentication-token：device-credentials 记录无限膨胀（2.5 万条 / 4.2MB），每次写凭据都把整份 YAML 重解析一遍，打满一个 CPU 核
- [#16133](https://github.com/deepseek-ai/deepseek-harness/discussions/16133) [Bug] cua-mcp maintenance sessions pollute the Desktop history list and always fail to load (tool/ptc-dispatch-start is outside an open turn)
- [#9178](https://github.com/deepseek-ai/deepseek-harness/discussions/9178) [BUG] 插件管理器裸包名安装受 pnpm 11 minimumReleaseAge 默认值影响：新版本发布 24 小时内静默降级到上一版并被判不兼容
- [#16159](https://github.com/deepseek-ai/deepseek-harness/discussions/16159) [Bug][Windows] 桌面版装在 workspace 目录内时，workspace-write 会话打完 Low 完整性标签后桌面版永久无法启动（0x80000003 / renderer launch-failed）
- [#16415](https://github.com/deepseek-ai/deepseek-harness/discussions/16415) [Bug][Windows][桌面端] 应用内点更新后安装器已启动但 DSH 长时间不退出，必须手动结束进程才能装完（0.3.0-rc.4 → rc.5）
- [#1550](https://github.com/deepseek-ai/deepseek-harness/discussions/1550) [Bug] Cold history loading fully materializes large/corrupt logs and can stall the entire Web server
- [#10548](https://github.com/deepseek-ai/deepseek-harness/discussions/10548) [Bug] dsh-mcp-client: server instructions over 32 KB never connect, and the real error is only in ctx.logger
- [#15187](https://github.com/deepseek-ai/deepseek-harness/discussions/15187) [bug]请求体在孤立 UTF-16 代理字符处静默截断，导致会话无法继续
- [#16404](https://github.com/deepseek-ai/deepseek-harness/discussions/16404) [Bug] session-title-all-prompts-llm: 标题更新后变成残句/元解释（"根据对话内容，建议将会话标题更新为："），且侧栏只显示开头一段
- [#6454](https://github.com/deepseek-ai/deepseek-harness/discussions/6454) [Bug] dsh-llm-pi-ai: discoverModels 对目录内置 provider 直接短路，"获取可用模型"永远拿不到新模型（opencode-go / deepseek-v4.1-flash 为例）
- [#16397](https://github.com/deepseek-ai/deepseek-harness/discussions/16397) [Bug] DSH 0.3.0-rc.4 / rc.5: workflow can stay pending after GC during Atomics.waitAsync
- [#16392](https://github.com/deepseek-ai/deepseek-harness/discussions/16392) [Bug] 对话输入框无法正确处理跨平台剪贴板中的 CR 换行符
- [#15355](https://github.com/deepseek-ai/deepseek-harness/discussions/15355) [Bug] A step gate that keeps refusing a turn makes schedule recovery wake the Agent again and again
- [#16358](https://github.com/deepseek-ai/deepseek-harness/discussions/16358) [Bug] IM dispatcher sessions stay untitled (未命名): dsh-im never writes a session title and session-title ignores source.kind "im"
- [#16349](https://github.com/deepseek-ai/deepseek-harness/discussions/16349) [Bug] An empty tool-call id from a provider gets persisted, and the whole session becomes permanently unloadable
- [#16386](https://github.com/deepseek-ai/deepseek-harness/discussions/16386) [BUG] Windows 上 Python SDK 自带 runtime exe 加载 koffi 原生模块失败（0.2.1rc2 及以后全部不可用，0.1.5rc1 正常）
- [#16384](https://github.com/deepseek-ai/deepseek-harness/discussions/16384) [Bug] `read_image` fails with EPERM in sandboxed environments because attachment storage requires access to ancestor directories
- [#16382](https://github.com/deepseek-ai/deepseek-harness/discussions/16382) [Bug] 桌面版 2.0.29-next 聊天里的 computer:/// 本地文件链接点击无反应（系统提示要求用 computer://，但 Markdown 渲染器不支持）
- [#16034](https://github.com/deepseek-ai/deepseek-harness/discussions/16034) [bug] Ask-question card rebuilt from the session projection greys out Submit on the last question (channel=none deadlock)
- [#16367](https://github.com/deepseek-ai/deepseek-harness/discussions/16367) [bug] 鼠标在工作区或者输入框移动时，手型会不停来回切换（箭头和手指来回切换）
- [#16378](https://github.com/deepseek-ai/deepseek-harness/discussions/16378) [Bug] readEvent 走 snapshotLive 全量 structuredClone：切会话/打开交付物时 Host 主线程卡 2–3.5 秒（0.3.0-rc.4 Desktop Windows）
- [#16308](https://github.com/deepseek-ai/deepseek-harness/discussions/16308) [Bug] Linux 首次获取会话锁时 process.report.getReport() 同步阻塞主线程 50–67S dsh web 启动后 HTTP 无响应
- [#15552](https://github.com/deepseek-ai/deepseek-harness/discussions/15552) [Bug] Windows Desktop 的 desktop 配置目录被附加持久沙箱权限，影响其中程序运行（0.3.0-rc.1）
- [#16371](https://github.com/deepseek-ai/deepseek-harness/discussions/16371) [Bug][macOS] Interactive controls in shell.overlay panels (e.g. dsh-knowledge) are not exempted from the window-drag region, so real clicks are swallowed
- [#16215](https://github.com/deepseek-ai/deepseek-harness/discussions/16215) [Bug] SQLite session search can miss a stored message when a live session attaches and detaches during listing
- [#15450](https://github.com/deepseek-ai/deepseek-harness/discussions/15450) [BUG]DeepSeek在雷霆大思考的时候一直思考The.The.The
- [#16320](https://github.com/deepseek-ai/deepseek-harness/discussions/16320) [Bug] fs-patch: editing a file that ends in a blank line removes that blank line
- [#3375](https://github.com/deepseek-ai/deepseek-harness/discussions/3375) [Bug] 重启后侧栏所有会话标题显示为工作区文件夹名，点开会话后才恢复
- [#15700](https://github.com/deepseek-ai/deepseek-harness/discussions/15700) [Bug][Web][0.3.0-alpha.1] 侧边栏终端打开/切换时单帧卡顿 3.5–4.3 秒：xterm DOM renderer 逐字符测量触发强制布局
- [#16366](https://github.com/deepseek-ai/deepseek-harness/discussions/16366) [Bug] 退役旧的世界通知会原地改写历史，顶断前缀缓存（一步重算 32 万 token）
- [#16364](https://github.com/deepseek-ai/deepseek-harness/discussions/16364) [Bug] Fetch API 对特定域名持续返回 404，同一服务器、同一份网页更换域名后正常，附 DNS 交叉实验
- [#16363](https://github.com/deepseek-ai/deepseek-harness/discussions/16363) [Bug][macOS] Desktop host 每发一次 tool/call 就 +1.4GB native 内存（App-Specific Tag 14），13–15GB 后 EXC_BREAKPOINT 连崩 3 次（0.3.0-rc.4）
- [#16337](https://github.com/deepseek-ai/deepseek-harness/discussions/16337) [Bug] IM dispatcher sessions stay Ungrouped even when dispatch.cwd matches a registered workspace
- [#16361](https://github.com/deepseek-ai/deepseek-harness/discussions/16361) Bug: stale draft attachments fail with FILE_NOT_STAGED after Host restart / reconnect (confirmed on 0.3.0-rc.4)
- [#16360](https://github.com/deepseek-ai/deepseek-harness/discussions/16360) [Bug] 侧栏 PDF 翻过多页后，聊天框打字触发每页文字层重排，滚动和输入一起卡顿
- [#16359](https://github.com/deepseek-ai/deepseek-harness/discussions/16359) [BUG] DSH 0.3.0-rc.4 切换 /permission 导致运行中的 PTC worker 失效后，run_code 持续报 write EPIPE 且整会话不可恢复
- [#16353](https://github.com/deepseek-ai/deepseek-harness/discussions/16353) [Bug][macOS] 点击「+」新建会话后，输入框要等几秒才出现
- [#15305](https://github.com/deepseek-ai/deepseek-harness/discussions/15305) [Bug] open-in-app cannot launch Electron editors: ELECTRON_RUN_AS_NODE leaks from the desktop Host into spawned apps
- [#16348](https://github.com/deepseek-ai/deepseek-harness/discussions/16348) [Bug] Plugin update build-script approval fails or never triggers (restore prunes undecided allowBuilds, ANSI escapes break parser, restore omits update registry)
- [#1944](https://github.com/deepseek-ai/deepseek-harness/discussions/1944) [Bug] Compaction request misses provider prefix cache entirely — summarizer doesn't inherit reasoningEffort / adds maxTokens
- [#16187](https://github.com/deepseek-ai/deepseek-harness/discussions/16187) [Bug] llm-pi-ai caps replies at 1 token near the context window, before compaction starts
- [#16328](https://github.com/deepseek-ai/deepseek-harness/discussions/16328) [Bug] Changed-files cards vanish permanently for past turns: workspace-changes summary is memory-only and 404 is cached forever (0.3.0-rc.4)
- [#10155](https://github.com/deepseek-ai/deepseek-harness/discussions/10155) [Bug] Command hooks run under the deployment sandbox policy, not the calling session's: in danger-full-access a hook still cannot write the session workspace
- [#16271](https://github.com/deepseek-ai/deepseek-harness/discussions/16271) [Bug] Windows 10 截图失败：WINDOW_CHANGED（GraphicsCaptureItem.Size 与 frame.ContentSize 不一致）
- [#16077](https://github.com/deepseek-ai/deepseek-harness/discussions/16077) [Bug][macOS][Computer Use] window.click(elementId) routes Office popup items to the main window; selection is dismissed without being applied
- [#16127](https://github.com/deepseek-ai/deepseek-harness/discussions/16127) Bug: assistant text block after tool_use (from another provider) makes DeepSeek /anthropic reject every request with 400
- [#16309](https://github.com/deepseek-ai/deepseek-harness/discussions/16309) [Bug] Context meter and auto-compaction trust an implausible provider usage sample: 100% occupancy and a no-progress compaction loop
- [#16307](https://github.com/deepseek-ai/deepseek-harness/discussions/16307) [BUG] 排队 模式下手动点击队列中的内容发出 插话 不会立即插话
- [#16305](https://github.com/deepseek-ai/deepseek-harness/discussions/16305) [Bug][Windows][Desktop 0.3.0-rc.4] Adding workspace and chat both fail with Failed to fetch (gateway/internal)
- [#16295](https://github.com/deepseek-ai/deepseek-harness/discussions/16295) [BUG]Persistent terminal plugin: 持久终端win插件桌面版打不开/pwsh路径问题 comprehensive patch for Windows (MSIX pwsh alias discovery + Electron ConPTY sandbox runner)
- [#15413](https://github.com/deepseek-ai/deepseek-harness/discussions/15413) [Bug] 手机浏览器/PWA 弹出软键盘时输入框被遮挡，不随键盘上移
- [#15583](https://github.com/deepseek-ai/deepseek-harness/discussions/15583) [Bug] iOS Safari：已登录页面中 /api/remote.mux 握手不带 SameSite=Strict Cookie，WebSocket 恒 401 并无限重连（0.3.0-rc.1）
- [#16300](https://github.com/deepseek-ai/deepseek-harness/discussions/16300) [Bug] Linux: dsh-subprocess-local children inherit Node's ignored SIGPIPE/SIGXFSZ, so early-closing pipelines print "Broken pipe"
- [#16293](https://github.com/deepseek-ai/deepseek-harness/discussions/16293) [Bug][Desktop] 普通退出需要可核实的 Host 清理完成回执（插件维护）
- [#15441](https://github.com/deepseek-ai/deepseek-harness/discussions/15441) [Bug] Execution Host handshake fails between Desktop Electron and stock Node.js with the same Node version (0.3.0-rc.1)
- [#16292](https://github.com/deepseek-ai/deepseek-harness/discussions/16292) [Bug] 0.3.0-rc.4 desktop host OOM during session_search: observeLive deep-clones and stringifies every live session on each search (rc.4 OOM evidence + verified local fix)
- [#9028](https://github.com/deepseek-ai/deepseek-harness/discussions/9028) [Bug] Desktop: after background reconnect every sidebar session title flashes to "未命名" (untitled) — projection stores cleared before refresh backfills (0.2.0-rc.2)
- [#15082](https://github.com/deepseek-ai/deepseek-harness/discussions/15082) [Bug][Windows] 0.2.2-rc.5 默认 workspace-write 打开桌面即静默写入 Low 标签，导致 exe 完整性降级（NSIS 安装失败）且修复后持续复发
- [#16288](https://github.com/deepseek-ai/deepseek-harness/discussions/16288) [Bug] compatibility-preflight 对 cordis:include 先取 extname 再解析 URL，带 ? 或 # 参数的 YAML 文件会跳过兼容性预检
- [#16286](https://github.com/deepseek-ai/deepseek-harness/discussions/16286) [Bug][Windows] client-ui-forge 只读 Git 探测沿用 workspace-write 沙箱策略，大仓库下易触发 10s 超时
- [#16285](https://github.com/deepseek-ai/deepseek-harness/discussions/16285) [Bug] Late agent-instructions can leave a completed subagent waiting forever after turn/end
- [#16284](https://github.com/deepseek-ai/deepseek-harness/discussions/16284) [Bug] 运行中的会话日志被外部清空或删除后，appendLines 会静默重建并续写无 header 的事件，重启后无法加载
- [#15039](https://github.com/deepseek-ai/deepseek-harness/discussions/15039) [Bug] web_fetch-ingested external content can permanently brick a session — provider content-risk rejections have no classification, circuit breaker, or repair path
- [#16276](https://github.com/deepseek-ai/deepseek-harness/discussions/16276) [Bug] 删除旧模型提供商后，所有旧会话因上下文压缩失败而无法切换模型
- [#9181](https://github.com/deepseek-ai/deepseek-harness/discussions/9181) [Bug][Windows] 被删除重建的目录让一个 fs.watch 句柄无限空转，dsh-desktop-host 空闲时常驻烧掉 ~2.2 核（附最小复现）
- [#16280](https://github.com/deepseek-ai/deepseek-harness/discussions/16280) [Bug] Windows: opening a file in an external Electron app from a file card leaks ELECTRON_RUN_AS_NODE=1 (WorkBuddy shows RepairApp)
- [#16279](https://github.com/deepseek-ai/deepseek-harness/discussions/16279) [Bug] A failing lazy chunk removes previously loaded styles for the entire plugin
- [#16278](https://github.com/deepseek-ai/deepseek-harness/discussions/16278) [Bug] PDF preview fails on Safari 18.3 when JavaScript Iterator is unavailable
- [#13065](https://github.com/deepseek-ai/deepseek-harness/discussions/13065) [Bug][Responses/pi-ai] NanoGPT mirrored reasoning deltas double the live thinking preview, then collapse on completion

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-25T04:14:18.843Z_