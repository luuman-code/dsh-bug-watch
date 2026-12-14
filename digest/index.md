# DSH Bug Watch — 2026-12-14

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 55

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
_（无）_

## 📝 仅报告 — 无人互动
- [#15614](https://github.com/deepseek-ai/deepseek-harness/discussions/15614) [Bug] 0.3: apply_patch (now on by default) makes Anthropic refuse every request — stop_reason refusal / reasoning_extraction
- [#15607](https://github.com/deepseek-ai/deepseek-harness/discussions/15607) [bug] Windows desktop 0.3.0-rc.1 startup aborts: inactive row imported (dsh-cua-macos) + duplicate root tool registry (tool-registry-ptc)
- [#15611](https://github.com/deepseek-ai/deepseek-harness/discussions/15611) [Bug] First session/new on a fresh dsh --profile acp process omits llm-pi-ai providers
- [#8653](https://github.com/deepseek-ai/deepseek-harness/discussions/8653) Bug: 模型输出空 id 的 tool-call 会导致会话永久卡死（format v4 tool/result ... requires toolCallId matching its tool source）
- [#14123](https://github.com/deepseek-ai/deepseek-harness/discussions/14123) [Bug] 桌面端应用内更新反复失败：第三方进程持有安装目录内句柄致 MoveFileExW 报 error 5
- [#9314](https://github.com/deepseek-ai/deepseek-harness/discussions/9314) [BUG] Workspace-write provisioning leaves a persistent Low integrity label on the workspace root — executables built in the workspace run at Low IL and fail all writes outside the sandbox
- [#15598](https://github.com/deepseek-ai/deepseek-harness/discussions/15598) [Bug] Forge shows "Status updates stopped" in subagent sessions even outside Git repositories
- [#15597](https://github.com/deepseek-ai/deepseek-harness/discussions/15597) [bug] cua-windows: window capture fails on themes with an invisible resize border (root cause + fix)
- [#11441](https://github.com/deepseek-ai/deepseek-harness/discussions/11441) [Bug] 20–90 s blackout after the first Web UI load: sync process.report.getReport() in the flock libc probe (0.2.1-rc.2, WSL2 + Clash DNS)
- [#14886](https://github.com/deepseek-ai/deepseek-harness/discussions/14886) [Bug] Token usage totals omit compaction summarization calls
- [#14883](https://github.com/deepseek-ai/deepseek-harness/discussions/14883) [Bug] Anthropic streamed tool_use input provided only in content_block_start is wiped to {}
- [#15586](https://github.com/deepseek-ai/deepseek-harness/discussions/15586) [Bug][Web] Composer caret parked on the editor root: typed text arrives reversed
- [#14882](https://github.com/deepseek-ai/deepseek-harness/discussions/14882) [Bug] Anthropic HTTP 429 auto-retry ignores Retry-After header and retries after ~500ms
- [#15584](https://github.com/deepseek-ai/deepseek-harness/discussions/15584) [Bug] 升级到 0.3.0-rc.1 后，profile 里旧版官方实验 bundle 无法通过插件管理器升级，也无法移除
- [#14877](https://github.com/deepseek-ai/deepseek-harness/discussions/14877) [Bug] Queued next-turn inbox messages are stranded forever if the active turn fails with an error
- [#14876](https://github.com/deepseek-ai/deepseek-harness/discussions/14876) [Bug] Burst of small SSE deltas starves the Node.js event loop and stalls the web server for 2.5s+
- [#15583](https://github.com/deepseek-ai/deepseek-harness/discussions/15583) [Bug] iOS Safari：已登录页面中 /api/remote.mux 握手不带 SameSite=Strict Cookie，WebSocket 恒 401 并无限重连（0.3.0-rc.1）
- [#14875](https://github.com/deepseek-ai/deepseek-harness/discussions/14875) [Bug] Near-full context clamps max_completion_tokens to 1 while still sending reasoning_effort: "high"
- [#15581](https://github.com/deepseek-ai/deepseek-harness/discussions/15581) [Bug] IM 斜杠命令全部失效：parseCommand() 与 normalize() 不兼容（dsh-im 0.3.0-rc.1）
- [#14874](https://github.com/deepseek-ai/deepseek-harness/discussions/14874) [Bug] Compaction leaves consecutive user messages when the retained tail starts on a user turn
- [#13898](https://github.com/deepseek-ai/deepseek-harness/discussions/13898) [Bug][Desktop] deepseek-flash 回复越界续写：assistant 尾部混入模型自编的下一轮 user 假回合与 DSML 闭合标签
- [#14871](https://github.com/deepseek-ai/deepseek-harness/discussions/14871) [Bug] Raising provider.timeoutMs does not raise the default streamIdleTimeoutMs ceiling (300s)
- [#14868](https://github.com/deepseek-ai/deepseek-harness/discussions/14868) [Bug] Context overflow compaction waits out a lingering SSE connection instead of cancelling the stream
- [#14859](https://github.com/deepseek-ai/deepseek-harness/discussions/14859) [Bug] MiniMax-M3 sends thinking: disabled by default and fails with EMPTY_RESPONSE after exhausting retries
- [#14856](https://github.com/deepseek-ai/deepseek-harness/discussions/14856) [Bug] opencode-go Kimi route still replays per-message reasoning_content when reasoningEfforts is false
- [#14853](https://github.com/deepseek-ai/deepseek-harness/discussions/14853) [Bug] OpenRouter openai-completions route replays non-standard reasoning_details on Anthropic assistant messages
- [#15577](https://github.com/deepseek-ai/deepseek-harness/discussions/15577) [Bug] Windows Desktop 0.3.0-rc.1：随包文档对 agent 三重不可达——asar 无法枚举、随包 locate-docs 配方失效、pwsh 每次调用带误导性报错
- [#14848](https://github.com/deepseek-ai/deepseek-harness/discussions/14848) [Bug] Duplicate native Kimi tool_call_id values across turns are replayed without deduplication on moonshotai
- [#14826](https://github.com/deepseek-ai/deepseek-harness/discussions/14826) [Bug] Replaying signed Anthropic thinking blocks strips lone surrogates and invalidates the signature
- [#15574](https://github.com/deepseek-ai/deepseek-harness/discussions/15574) [Bug] bwrap 沙箱的 /tmp 语义：静默丢数据、后端不一致、跨平台不一致、顺序依赖
- [#14819](https://github.com/deepseek-ai/deepseek-harness/discussions/14819) [Bug] Visible reply is truncated when reasoning_content straddles an open inline code backtick
- [#14818](https://github.com/deepseek-ai/deepseek-harness/discussions/14818) [Bug] Chat Completions fails on array delta.content and drops refusal-only deltas as EMPTY_RESPONSE
- [#14816](https://github.com/deepseek-ai/deepseek-harness/discussions/14816) [Bug] Responses API native image_generation_call items are ignored and fail with EMPTY_RESPONSE
- [#15569](https://github.com/deepseek-ai/deepseek-harness/discussions/15569) Bug report: CUA getScreenshot() always fails with WINDOW_CHANGED on Windows 10 22H2
- [#14813](https://github.com/deepseek-ai/deepseek-harness/discussions/14813) [Bug] Responses API duplicates message text when receiving cumulative snapshots with the same item ID
- [#14811](https://github.com/deepseek-ai/deepseek-harness/discussions/14811) [Bug] Unescaped Windows paths in streamed tool arguments get mangled into control characters
- [#15564](https://github.com/deepseek-ai/deepseek-harness/discussions/15564) [Bug] Desktop 0.3.0-rc.1「账号与余额 → 查询用量」内嵌页无鉴权，消费金额/请求次数/tokens 恒为 0
- [#14803](https://github.com/deepseek-ai/deepseek-harness/discussions/14803) [Bug] Context compaction sends private reasoning blocks from prior turns to the summarizer
- [#14800](https://github.com/deepseek-ai/deepseek-harness/discussions/14800) [Bug] Approval card and tool card render raw Unicode bidi control characters (U+202E) and zero-width spaces
- [#14796](https://github.com/deepseek-ai/deepseek-harness/discussions/14796) [Bug] workflow bypasses child model route validation and reports "completed" when a child fails with UNKNOWN_MODEL
- [#15559](https://github.com/deepseek-ai/deepseek-harness/discussions/15559) [Bug][Windows Desktop 0.3.0-rc.1] 卸载本地插件后 Junction 残留，改装同名 npm 包提示「没有写入权限」
- [#15527](https://github.com/deepseek-ai/deepseek-harness/discussions/15527) [Bug] auto-review rejects a correct decision when an anthropic-messages gateway appends a zero-length thinking block
- [#15552](https://github.com/deepseek-ai/deepseek-harness/discussions/15552) [Bug] Windows Desktop 的 desktop 配置目录被附加持久沙箱权限，影响其中程序运行（0.3.0-rc.1）
- [#14388](https://github.com/deepseek-ai/deepseek-harness/discussions/14388) [Bug][Desktop][Linux] Host crashes with SIGTRAP in libuv-worker after GLib-GObject assertion storm from sharp/libvips in Electron Node mode
- [#15542](https://github.com/deepseek-ai/deepseek-harness/discussions/15542) [Bug] permission-presets: no settled signal, and two small defects
- [#15537](https://github.com/deepseek-ai/deepseek-harness/discussions/15537) Bug: agent/disposed listener throws TypeError on subagent disposal
- [#15520](https://github.com/deepseek-ai/deepseek-harness/discussions/15520) [Bug][0.3.0-rc.1] 设置页面下拉列表渲染位置不对
- [#12641](https://github.com/deepseek-ai/deepseek-harness/discussions/12641) [BUG] 超大会话日志导致 dsh 宿主 OOM（exit 134），打开即崩
- [#15516](https://github.com/deepseek-ai/deepseek-harness/discussions/15516) [Bug][Windows][Desktop 0.2.2-rc.5] Markdown 文件卡片未识别系统默认应用 Typedown，误选 Notion
- [#15515](https://github.com/deepseek-ai/deepseek-harness/discussions/15515) [Bug] 助手消息被上下文组装重放为“用户消息”
- [#9220](https://github.com/deepseek-ai/deepseek-harness/discussions/9220) [Bug] Linux: empty systemd scopes keep polling and stall the Web UI for over 100 seconds
- [#15510](https://github.com/deepseek-ai/deepseek-harness/discussions/15510) [bug] Sidebar terminals never answer fish 4.x terminal probes — 10 s startup freeze and warning
- [#441](https://github.com/deepseek-ai/deepseek-harness/discussions/441) [Bug] Profile `cordis.yml` is rewritten non-atomically on every boot, so concurrent launches intermittently fail to load
- [#12798](https://github.com/deepseek-ai/deepseek-harness/discussions/12798) [Bug]: 压缩过于频繁，没有达到上下文的一半
- [#11011](https://github.com/deepseek-ai/deepseek-harness/discussions/11011) [bug] To-dos list won't update

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-14T12:01:05.282Z_