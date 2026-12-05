# DSH Bug Watch — 2026-12-05

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 135

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#14738](https://github.com/deepseek-ai/deepseek-harness/discussions/14738) **[Bug] 排队消息的「发送中…」回显不会被回收，且 pending 期间按钮全禁用导致无法自愈**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-05
- [#13503](https://github.com/deepseek-ai/deepseek-harness/discussions/13503) **[Bug] Anthropic 工具 schema 丢失 Draft 7 声明导致兼容端点 400：最小复现与本机修复验证**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-01

## 📝 仅报告 — 无人互动
- [#14934](https://github.com/deepseek-ai/deepseek-harness/discussions/14934) [Bug][Desktop 0.2.2-rc.5] host 因一次 TLS 连接重置（ECONNRESET）直接退出，空闲运行中每周复现
- [#14723](https://github.com/deepseek-ai/deepseek-harness/discussions/14723) [Bug] DSH Desktop 0.2.2-rc.5 启动必崩：因 Windows Defender 扫描导致首个请求超时，引发 undici 连接池污染 | DSH Desktop 0.2.2-rc.5 Fatal Crash on Startup: Windows Defender Scan Causes First Request Timeout and undici Connection Pool Poisoning
- [#14229](https://github.com/deepseek-ai/deepseek-harness/discussions/14229) [Bug][Windows] workspace 授权递归写入 Low 完整性标签，导致目录被判为 Internet 区并弹「打开文件 - 安全警告」 | Workspace grant recursively applies a Low-integrity mandatory label → Internet Zone mapping → "Open File - Security Warning"
- [#14691](https://github.com/deepseek-ai/deepseek-harness/discussions/14691) [Bug] 手动排序下「在新对话中分支」产生的新会话被追加到会话列表末尾，且最终落点不确定
- [#7794](https://github.com/deepseek-ai/deepseek-harness/discussions/7794) [Bug] Compaction drops reasoning effort and busts KV cache; idle watchdog cancels active prefill / 压缩丢失推理强度并破坏 KV 缓存
- [#5673](https://github.com/deepseek-ai/deepseek-harness/discussions/5673) Bug: LLM requests die at ~302s with `terminated` when a provider needs >5min silent prefill
- [#13848](https://github.com/deepseek-ai/deepseek-harness/discussions/13848) [Bug][PTC] 完全权限下 run_code 连续 45 次因提权参数被拒，0.2.2-rc.5 仍可复现校验错误
- [#14925](https://github.com/deepseek-ai/deepseek-harness/discussions/14925) [Bug] 工具调用参数重复输出近 15 分钟后断流 / Tool-call argument stream loops for nearly 15 minutes
- [#14930](https://github.com/deepseek-ai/deepseek-harness/discussions/14930) [Bug] workspace-changes: whole-home snapshot (repo root = $HOME) can exhaust tmpfs/RAM and wedge a local desktop
- [#2821](https://github.com/deepseek-ai/deepseek-harness/discussions/2821) [BUG] ReactLoopAgent.turn() step loop has no upper bound — a stalled model can burn ~1M tokens in a single turn
- [#14879](https://github.com/deepseek-ai/deepseek-harness/discussions/14879) [Bug] OpenAI-compatible reasoning deltas are still rendered when reasoningEfforts is set to false
- [#14924](https://github.com/deepseek-ai/deepseek-harness/discussions/14924) [Bug][Desktop 0.2.2-rc.5] Windows 上可安装 macOS-only 的 dsh-cua-bundle，随后核心 storage-domain 被顶替，工作区/历史会话不可见且无法卸载
- [#10382](https://github.com/deepseek-ai/deepseek-harness/discussions/10382) [Bug] Second copy of @deepseek-ai/dsh-scope / dsh-system-prompt in the profile node_modules blocks every new & resumed session (agent-preset/invalid, "deployment:persona-prefix" already registered)
- [#14923](https://github.com/deepseek-ai/deepseek-harness/discussions/14923) [Bug] token-meter：未计量的 surface replace 按 0 增量折叠，上下文水位永久虚高
- [#14922](https://github.com/deepseek-ai/deepseek-harness/discussions/14922) [Bug] compaction-basic：混合 provider 实测与启发式估价，导致压不到阈值以下并每步反复压缩
- [#14918](https://github.com/deepseek-ai/deepseek-harness/discussions/14918) [Bug] Windows CUA：连接清理未收到应答时报 NATIVE_CLEANUP，并把整份 FirstChanceException 诊断日志（64 KB）贴进面板
- [#14916](https://github.com/deepseek-ai/deepseek-harness/discussions/14916) [Bug] Windows 未安装 glab 时，GitLab 主机状态显示 cmd 的 GBK 乱码而不是"缺少 CLI"
- [#13897](https://github.com/deepseek-ai/deepseek-harness/discussions/13897) [Bug] @deepseek-ai/dsh-web declares no zod dependency → typert contributor never registers (ERR_MODULE_NOT_FOUND, rc.3–rc.5)
- [#8559](https://github.com/deepseek-ai/deepseek-harness/discussions/8559) [Bug] 同一工作目录下多个 Session 的「已更改文件」卡片互相认领对方的改动（附修复分支）
- [#14901](https://github.com/deepseek-ai/deepseek-harness/discussions/14901) [Bug] 自动审核发送不支持的参数 / Auto review sends unsupported parameters (reasoning.effort "none", temperature)
- [#14903](https://github.com/deepseek-ai/deepseek-harness/discussions/14903) [Bug] 手机端（PWA）执行 /compact 经常失败：压缩被绑在了 HTTP 连接的生命期上
- [#14885](https://github.com/deepseek-ai/deepseek-harness/discussions/14885) [Bug] 段落内出现两个 $ 时被当作行内公式解析，货币金额从渲染结果中消失
- [#13333](https://github.com/deepseek-ai/deepseek-harness/discussions/13333) [BUG] DSH Desktop 0.2.2-rc.3 启动崩溃分析报告
- [#14897](https://github.com/deepseek-ai/deepseek-harness/discussions/14897) [Bug] ask_user_question 在会话没有可见正文时弹卡，用户只能翻思考过程
- [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) [Bug] 长会话把 host 顶到 V8 堆上限后 SIGABRT（exit 134）
- [#14777](https://github.com/deepseek-ai/deepseek-harness/discussions/14777) [Bug] 启动耗时随会话历史增长：会话列表头缓存只在进程内，每次启动全量重扫（179 会话 / 153MB → boot ~21s）
- [#14884](https://github.com/deepseek-ai/deepseek-harness/discussions/14884) [Bug] Host 与预设同时挂载 tool-skill 时，一次 /技能名 注入两份相同正文
- [#14886](https://github.com/deepseek-ai/deepseek-harness/discussions/14886) [Bug] Token usage totals omit compaction summarization calls
- [#14883](https://github.com/deepseek-ai/deepseek-harness/discussions/14883) [Bug] Anthropic streamed tool_use input provided only in content_block_start is wiped to {}
- [#14882](https://github.com/deepseek-ai/deepseek-harness/discussions/14882) [Bug] Anthropic HTTP 429 auto-retry ignores Retry-After header and retries after ~500ms
- [#14764](https://github.com/deepseek-ai/deepseek-harness/discussions/14764) BUG: web_fetch rejects application/javascript as unsupported content type
- [#14877](https://github.com/deepseek-ai/deepseek-harness/discussions/14877) [Bug] Queued next-turn inbox messages are stranded forever if the active turn fails with an error
- [#14876](https://github.com/deepseek-ai/deepseek-harness/discussions/14876) [Bug] Burst of small SSE deltas starves the Node.js event loop and stalls the web server for 2.5s+
- [#14875](https://github.com/deepseek-ai/deepseek-harness/discussions/14875) [Bug] Near-full context clamps max_completion_tokens to 1 while still sending reasoning_effort: "high"
- [#14866](https://github.com/deepseek-ai/deepseek-harness/discussions/14866) [Bug] SSE keepalive frames (comment lines and event-only frames) abort healthy streams
- [#14874](https://github.com/deepseek-ai/deepseek-harness/discussions/14874) [Bug] Compaction leaves consecutive user messages when the retained tail starts on a user turn
- [#14873](https://github.com/deepseek-ai/deepseek-harness/discussions/14873) [Bug][macOS] Stale workspace ID hides all workspaces and chat history on 0.2.2-rc.5
- [#14871](https://github.com/deepseek-ai/deepseek-harness/discussions/14871) [Bug] Raising provider.timeoutMs does not raise the default streamIdleTimeoutMs ceiling (300s)
- [#14868](https://github.com/deepseek-ai/deepseek-harness/discussions/14868) [Bug] Context overflow compaction waits out a lingering SSE connection instead of cancelling the stream
- [#14857](https://github.com/deepseek-ai/deepseek-harness/discussions/14857) Bug: session becomes unopenable (and vanishes from the list) if session.v4.jsonl.zstd is a single Zstandard frame
- [#14865](https://github.com/deepseek-ai/deepseek-harness/discussions/14865) [BUG] close() does not clean up the processes the runtime started — MCP stdio servers are left as unreaped zombies
- [#14863](https://github.com/deepseek-ai/deepseek-harness/discussions/14863) [Bug] Historical calls to removed MCP tools are still replayed as native tool_use blocks after restart
- [#14859](https://github.com/deepseek-ai/deepseek-harness/discussions/14859) [Bug] MiniMax-M3 sends thinking: disabled by default and fails with EMPTY_RESPONSE after exhausting retries
- [#14856](https://github.com/deepseek-ai/deepseek-harness/discussions/14856) [Bug] opencode-go Kimi route still replays per-message reasoning_content when reasoningEfforts is false
- [#14854](https://github.com/deepseek-ai/deepseek-harness/discussions/14854) [Bug][Desktop/Electron] 0.2.2-rc.5 会话分页每次 observation 全量 structuredClone：大会话上翻 20–30 条即撞 2.87GB 宿主堆（0.2.1 无此调用）
- [#14853](https://github.com/deepseek-ai/deepseek-harness/discussions/14853) [Bug] OpenRouter openai-completions route replays non-standard reasoning_details on Anthropic assistant messages
- [#14820](https://github.com/deepseek-ai/deepseek-harness/discussions/14820) [Bug] Parallel Gemini 2.x tool calls with an image result split functionResponse parts across separate user turns
- [#14849](https://github.com/deepseek-ai/deepseek-harness/discussions/14849) [Bug] Plugin install rejects with a misleading "unexpected-package" error whenever pnpm rewrites an unrelated package's package.json
- [#14848](https://github.com/deepseek-ai/deepseek-harness/discussions/14848) [Bug] Duplicate native Kimi tool_call_id values across turns are replayed without deduplication on moonshotai
- [#14847](https://github.com/deepseek-ai/deepseek-harness/discussions/14847) [Bug] OpenAI Responses replays assistant item IDs while sending store: false
- [#14824](https://github.com/deepseek-ai/deepseek-harness/discussions/14824) [Bug] Google HTTP 400 invalid API key errors are classified as INVALID_REQUEST instead of AUTH
- [#14782](https://github.com/deepseek-ai/deepseek-harness/discussions/14782) [Bug] dsh_session_log is capped in bytes (8 MiB) but charged in tokens — one oversized pending upload can permanently exceed the window
- [#14795](https://github.com/deepseek-ai/deepseek-harness/discussions/14795) [BUG] Reasoning-only responses are silently treated as completed turns (empty reply)
- [#14839](https://github.com/deepseek-ai/deepseek-harness/discussions/14839) [Bug] deep-PTC run_code 永不结算：worker 退出观测丢失时连 120s 超时结果一起丢失，回合卡死
- [#14814](https://github.com/deepseek-ai/deepseek-harness/discussions/14814) [Bug] Responses API response.incomplete without response.status is recorded as normal completed
- [#14838](https://github.com/deepseek-ai/deepseek-harness/discussions/14838) [Bug][Desktop/Windows] 0.2.2-rc.5 host/renderer repeated OOM: V8 heap exhausted after long sessions; installer ships no crashpad_handler.exe
- [#14837](https://github.com/deepseek-ai/deepseek-harness/discussions/14837) [BUG] Declaring reasoningEfforts on a custom OpenAI-compatible provider (Alibaba Model Studio Token Plan, Singapore) sends the system prompt as developer, which most gateways reject with 400
- [#14807](https://github.com/deepseek-ai/deepseek-harness/discussions/14807) [Bug] Responses API stream crashes with TypeError when function_call_arguments.done omits arguments
- [#14810](https://github.com/deepseek-ai/deepseek-harness/discussions/14810) [Bug] Spurious tool_call deltas in a finish_reason: "stop" response are still executed
- [#13223](https://github.com/deepseek-ai/deepseek-harness/discussions/13223) [Bug] 0.2.2-rc.3：session-search 在旧 v0 会话上必然失败——一条不可读日志仍会拖垮整个索引（已二分定位）
- [#14834](https://github.com/deepseek-ai/deepseek-harness/discussions/14834) [Bug] PTC resume/fork drops Office tool registration; office_* calls fail with a bare tool-not-found instead of a reload hint
- [#14833](https://github.com/deepseek-ai/deepseek-harness/discussions/14833) [Bug][macOS] 桌面版 SSH 无法访问局域网：缺少本地网络用途声明，且与 ZCode 的可执行文件 UUID 冲突
- [#14823](https://github.com/deepseek-ai/deepseek-harness/discussions/14823) [Bug] Prefixed Gemini 2.x model IDs (google/gemini-2.5-flash) serialize image tool results in Gemini 3 format
- [#11268](https://github.com/deepseek-ai/deepseek-harness/discussions/11268) [Bug] 附件对象缺失被误报为 "DeepSeek Messages transport failed"，并被当作可重试错误使会话永久失败
- [#14826](https://github.com/deepseek-ai/deepseek-harness/discussions/14826) [Bug] Replaying signed Anthropic thinking blocks strips lone surrogates and invalidates the signature
- [#7877](https://github.com/deepseek-ai/deepseek-harness/discussions/7877) [Bug][Windows] MSYS2/Git Bash 无法在 ACL 沙箱下运行：couldn't create signal pipe, Win32 error 5（cmd/pwsh 同沙箱正常）
- [#14819](https://github.com/deepseek-ai/deepseek-harness/discussions/14819) [Bug] Visible reply is truncated when reasoning_content straddles an open inline code backtick
- [#14818](https://github.com/deepseek-ai/deepseek-harness/discussions/14818) [Bug] Chat Completions fails on array delta.content and drops refusal-only deltas as EMPTY_RESPONSE
- [#14793](https://github.com/deepseek-ai/deepseek-harness/discussions/14793) [Bug] edit tool rewrites line endings on untouched lines in mixed CRLF/LF files
- [#14816](https://github.com/deepseek-ai/deepseek-harness/discussions/14816) [Bug] Responses API native image_generation_call items are ignored and fail with EMPTY_RESPONSE
- [#14815](https://github.com/deepseek-ai/deepseek-harness/discussions/14815) [Bug][Windows][0.2.2-rc.5] dsh-subprocess-local Windows Job runner hangs forever under Electron hosts (runnerEnvironment omits ELECTRON_RUN_AS_NODE=1)
- [#14813](https://github.com/deepseek-ai/deepseek-harness/discussions/14813) [Bug] Responses API duplicates message text when receiving cumulative snapshots with the same item ID
- [#14811](https://github.com/deepseek-ai/deepseek-harness/discussions/14811) [Bug] Unescaped Windows paths in streamed tool arguments get mangled into control characters
- [#14808](https://github.com/deepseek-ai/deepseek-harness/discussions/14808) [Bug] Tool call arguments with integers larger than Number.MAX_SAFE_INTEGER silently lose precision
- [#14803](https://github.com/deepseek-ai/deepseek-harness/discussions/14803) [Bug] Context compaction sends private reasoning blocks from prior turns to the summarizer
- [#14800](https://github.com/deepseek-ai/deepseek-harness/discussions/14800) [Bug] Approval card and tool card render raw Unicode bidi control characters (U+202E) and zero-width spaces
- [#14796](https://github.com/deepseek-ai/deepseek-harness/discussions/14796) [Bug] workflow bypasses child model route validation and reports "completed" when a child fails with UNKNOWN_MODEL
- [#14794](https://github.com/deepseek-ai/deepseek-harness/discussions/14794) [Bug] 发送消息后短暂出现两个相同的用户气泡（数据只有一条，刷新即恢复）
- [#14785](https://github.com/deepseek-ai/deepseek-harness/discussions/14785) [Bug][Windows Desktop] 左侧栏「取消固定」状态在重启后丢失
- [#14763](https://github.com/deepseek-ai/deepseek-harness/discussions/14763) BUG: grep/glob lose all results when one directory is unreadable (ripgrep exit 2 treated as whole-search failure)
- [#14781](https://github.com/deepseek-ai/deepseek-harness/discussions/14781) [Bug] PTC preset duplicates the `tool-skill` plugin, so the `<available_skills>` catalog is never injected
- [#7212](https://github.com/deepseek-ai/deepseek-harness/discussions/7212) [Bug] Compaction selects its own previous checkpoint as the whole span, so a long session never converges (59/79 attempts rejected, 44.6 min burned)
- [#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) [Bug] dsh-desktop 0.2.2-rc.5 crashes on startup with uncaught ECONNRESET from internal fetch; stale processes after quit make it recurrent (Windows)
- [#14775](https://github.com/deepseek-ai/deepseek-harness/discussions/14775) [Bug] Image budget counts raw bytes while base64 goes on the wire — requests hit the 32 MiB cost band with 413
- [#14773](https://github.com/deepseek-ai/deepseek-harness/discussions/14773) [Bug] Windows desktop: terminal tools always fail in sandboxed modes ("The terminal shell exited during startup"), work in full-access
- [#7123](https://github.com/deepseek-ai/deepseek-harness/discussions/7123) [bug]「只有 reasoning、无可见正文也无工具调用」的响应被判为成功 ⇒ 静默空回复
- [#11608](https://github.com/deepseek-ai/deepseek-harness/discussions/11608) [Bug] Eager projection-cache load dominates `dsh web` startup: 969 records / 209 MB → 5.3 s of validation (26%)
- [#14751](https://github.com/deepseek-ai/deepseek-harness/discussions/14751) [Bug] 会话因进程退出中断后不出现「继续生成」：continuation 投影只认 error 失败码，漏掉 reason.kind=interrupted
- [#14724](https://github.com/deepseek-ai/deepseek-harness/discussions/14724) [Bug] 自动授权审查固定发送 temperature，导致部分模型的工具调用失败
- [#14750](https://github.com/deepseek-ai/deepseek-harness/discussions/14750) [Bug] 桌面端 0.2.2-rc.5：新会话页跨工作区选择静默失败，且每次点击留下一个空会话（都是DS自己写的）
- [#14745](https://github.com/deepseek-ai/deepseek-harness/discussions/14745) [Bug] Terminal session publishes before its line editor reads: a first command sent right after spawn is echoed and then dropped
- [#14639](https://github.com/deepseek-ai/deepseek-harness/discussions/14639) [Bug] 0.2.3-alpha.3: sidebar Cmd+K search silently drops content-search failures and the placeholder says "session names"
- [#201](https://github.com/deepseek-ai/deepseek-harness/discussions/201) [BUG] spamming Error: sandbox escalation to "workspace-write" is not strictly wider than this call's current "danger-full-access" mode
- [#14737](https://github.com/deepseek-ai/deepseek-harness/discussions/14737) [Bug] 启动卡死在 host-boot（146s → finalOutcome=failed，无阶段级 watchdog）；孤立实例与 %TEMP% 均无回收
- [#14729](https://github.com/deepseek-ai/deepseek-harness/discussions/14729) [Bug] Renderer heap grows ~3.3 MB/s and main thread pegs at 98% during long streaming turns with retries (0.2.2-rc.5)
- [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) [Bug] Windows desktop: "browser time zone is unavailable" blocks chat with British Columbia Standard Time
- [#14714](https://github.com/deepseek-ai/deepseek-harness/discussions/14714) [Bug] 429 rate limit misclassified as CONTEXT_WINDOW_EXCEEDED: /request_too_large/ matches the JSON field "single_request_too_large": false
- [#14728](https://github.com/deepseek-ai/deepseek-harness/discussions/14728) [Bug] openai-completions: empty tool-call id/name bricks session load (writer/loader asymmetry; fix in #10732 still unmerged)
- [#8007](https://github.com/deepseek-ai/deepseek-harness/discussions/8007) [Bug Report] Windows：工作区所在卷无法写完整性标签时，workspace-write 在首次授权就 fail-closed（grantWrite → SetNamedSecurityInfoW Win32 5，shell 完全不可用）
- [#9984](https://github.com/deepseek-ai/deepseek-harness/discussions/9984) [Bug] 0.2.1-rc.2 desktop: workspaceController unavailable — cannot add workspace (storage-domain disabled)
- [#14726](https://github.com/deepseek-ai/deepseek-harness/discussions/14726) [Bug] Subagent escalation denial says "the user rejected" when no user was asked
- [#423](https://github.com/deepseek-ai/deepseek-harness/discussions/423) [Bug Report] Windows 工作区：连接后外部创建/移入的子目录永远无法写入（capability ACE 永不补授）
- [#14718](https://github.com/deepseek-ai/deepseek-harness/discussions/14718) [Bug] Composer anchored menus misplace inside display: contents slots — CSS anchor() fails even where the browser supports it (Chromium 134)
- [#11835](https://github.com/deepseek-ai/deepseek-harness/discussions/11835) [Bug][Windows][附候选修复] 工作区 Low 完整性标签影响正常工具链（#7709 / #9086 / #9560 后续）
- [#13203](https://github.com/deepseek-ai/deepseek-harness/discussions/13203) [Bug][Desktop] 在空闲会话切换完全权限后，退出App时误报「当前正在运行的任务将会中断」
- [#14711](https://github.com/deepseek-ai/deepseek-harness/discussions/14711) [Bug][Desktop/Electron] renderer RSS 单调增长且 reload 无效：PartitionAlloc 未归还 OS（Win 11 / 0.2.2-rc.5），附 --enable-features=PartitionAllocMemoryReclaimer 实测
- [#10204](https://github.com/deepseek-ai/deepseek-harness/discussions/10204) [Bug] 桌面版更新被永久拒绝：Host 已确认 shutdown-complete，却因 10 秒内未退出被 SIGTERM（0.2.0-rc.2 → 0.2.1-rc.2）
- [#14683](https://github.com/deepseek-ai/deepseek-harness/discussions/14683) [Bug][0.2.3-alpha.3] Menu.module.css 与 ApprovalPanel.module.css 等组件仍保留非线性 max(..., anchor())，导致在 Chromium/Electron 下随消息滚动漂移
- [#14528](https://github.com/deepseek-ai/deepseek-harness/discussions/14528) [BUG][Windows][0.2.2-rc.5] Sidebar rows re-render 166/s: renderer pinned at 117-157% of one core with identical DOM output
- [#13580](https://github.com/deepseek-ai/deepseek-harness/discussions/13580) [Bug] Desktop Host crashes during profile-resolution Worker startup
- [#14678](https://github.com/deepseek-ai/deepseek-harness/discussions/14678) [Bug] Electron 45.5.0 下 dsh-app-boot 启动失败：resolver 无条件调用 node-addon-require-builtin 且未优先使用 --expose-internals（DSH 0.2.3-alpha.3）
- [#14673](https://github.com/deepseek-ai/deepseek-harness/discussions/14673) [Bug]输入框中拖动选中中文文字并覆盖，选区后面的文字也会被删除
- [#14650](https://github.com/deepseek-ai/deepseek-harness/discussions/14650) [Bug] 「设置 → 模型」修改上下文窗口后 20–30 秒被静默回滚，自定义模型无法声明 contextWindow（macOS / 0.2.2-rc.5）
- [#14662](https://github.com/deepseek-ai/deepseek-harness/discussions/14662) [Bug]输入框中拖动选中中文文字并覆盖，选区后面的文字也会被删除
- [#10603](https://github.com/deepseek-ai/deepseek-harness/discussions/10603) [Bug] 桌面端内嵌 webview 里「消息复制」静默失败：宿主租约 session 拒绝 clipboard 权限 + writeClipboard 缺少 execCommand 兜底
- [#14654](https://github.com/deepseek-ai/deepseek-harness/discussions/14654) [Bug] dsh-scope uses Symbol() instead of Symbol.for() — duplicate copies break agent preset binding, session.create fails (0.2.2-rc.5 + 0.2.3-alpha.3, macOS)
- [#14596](https://github.com/deepseek-ai/deepseek-harness/discussions/14596) [Bug][0.2.3-alpha.3 / master] package-moved 后更新已启用插件会因 removeBundle 不回滚，导致重启重更后自动变为关闭状态
- [#11601](https://github.com/deepseek-ai/deepseek-harness/discussions/11601) [Bug] dsh account: GET /auth-api/v0/users/current returns 403 (CloudFront WAF) for the official client's default User-Agent - profile reads fail silently
- [#3021](https://github.com/deepseek-ai/deepseek-harness/discussions/3021) [Bug] rc.7: reasoning (thinking) intermittently stored and rendered as text blocks - thinking leaks into the visible transcript
- [#14640](https://github.com/deepseek-ai/deepseek-harness/discussions/14640) [Bug] Todo dock hides the running row below the fold once the plan outgrows the 180px list
- [#14600](https://github.com/deepseek-ai/deepseek-harness/discussions/14600) [Bug] ACP：凭据服务就绪前创建的会话，模型列表永久只剩当前模型（0.2.2-rc.5）
- [#14623](https://github.com/deepseek-ai/deepseek-harness/discussions/14623) [Bug][Windows][Desktop 0.2.2-rc.5] Sandbox fails at startup when the workspace root lacks WRITE_OWNER, with a non-actionable error; the bundled ACL diagnosis skill leaves a stale locator
- [#14605](https://github.com/deepseek-ai/deepseek-harness/discussions/14605) [Bug][0.2.3-alpha.3] ui-primitives Menu: dependency-less effect calls setExternalAnchor every render → React 19 error #185 during streaming turns
- [#14574](https://github.com/deepseek-ai/deepseek-harness/discussions/14574) [Bug] bundle 级开关不清理 profile 补丁层的 disabled 覆盖行：插件页显示已启用，插件实际不加载
- [#14612](https://github.com/deepseek-ai/deepseek-harness/discussions/14612) [Bug] dsh-atomic-write: a lock left by a crashed PID 1 is never taken over, so dsh in a container cannot boot
- [#14616](https://github.com/deepseek-ai/deepseek-harness/discussions/14616) [Bug]核心投影缓存的写入链在长驻进程内失效
- [#14592](https://github.com/deepseek-ai/deepseek-harness/discussions/14592) [Bug] Windows 内置 WinuxCmd 的 ls -t 对文件操作数不排序(静默返回参数第一个文件)
- [#12723](https://github.com/deepseek-ai/deepseek-harness/discussions/12723) [Bug] Assistant stream can stay silent indefinitely before the first content block — no first-token deadline, SSE heartbeats keep the idle watchdog alive
- [#14591](https://github.com/deepseek-ai/deepseek-harness/discussions/14591) [Bug] PTC 预设下 forge 收不到变更请求：run_code 里跑 gh pr create / git push 都不会被绑定
- [#14341](https://github.com/deepseek-ai/deepseek-harness/discussions/14341) [Bug Report]seeded (forked) session re-uploads its whole inherited log on every request
- [#13158](https://github.com/deepseek-ai/deepseek-harness/discussions/13158) [Bug] 会话包含 NUL（U+0000）字符时，复制为 Markdown 会静默截断剪贴板内容
- [#5322](https://github.com/deepseek-ai/deepseek-harness/discussions/5322) [Bug] dsh-browser: browser_open/browser_act crashes the dsh web process (CDP WebSocket has no error fallback); session resumes with "tool outcome unknown"
- [#1859](https://github.com/deepseek-ai/deepseek-harness/discussions/1859) Bug: session search crashes with `RangeError: Invalid string length` on large sessions (root cause + fix)

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-05T05:40:53.748Z_