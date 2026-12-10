# DSH Bug Watch — 2026-12-10

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 106

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#15067](https://github.com/deepseek-ai/deepseek-harness/discussions/15067) **[Bug] 插件安装会把 @deepseek-ai/*-alpha 写进 profile 并遮蔽 app.asar，导致客户端无法启动 (core-package version drift is unchecked)**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-08

## 📝 仅报告 — 无人互动
- [#10834](https://github.com/deepseek-ai/deepseek-harness/discussions/10834) [Bug] DeepSeek DSML 标记泄漏进文本块（闭合标签与 think 标记）
- [#15290](https://github.com/deepseek-ai/deepseek-harness/discussions/15290) [Bug] Windows x64 桌面端 0.2.2-rc.3：workspace create failed, workspaceController unavailable（rc.5/rc.2/10-14 旧版均复现）
- [#15180](https://github.com/deepseek-ai/deepseek-harness/discussions/15180) [Bug] Action tooltips stay pinned on screen after scrolling (fixed bubble, no scroll listener)
- [#15270](https://github.com/deepseek-ai/deepseek-harness/discussions/15270) [Bug] /model and /permission popup search settles or closes on IME composition keys (Enter/Esc/arrows)
- [#15185](https://github.com/deepseek-ai/deepseek-harness/discussions/15185) [Bug] 切换到不声明推理档位的模型后，历史残留的 reasoningEffort 让会话永久不可用
- [#6184](https://github.com/deepseek-ai/deepseek-harness/discussions/6184) [Bug] /compact reports transport failures as "could not produce a useful summary"
- [#12098](https://github.com/deepseek-ai/deepseek-harness/discussions/12098) [Bug][Desktop 0.2.1-rc.5] Startup fatal "bad port": OS-assigned host port can land on the Fetch spec's forbidden-port list
- [#2449](https://github.com/deepseek-ai/deepseek-harness/discussions/2449) [Bug] 审批策略 never 时工具报错 "the user rejected tool X" 误导——实为策略自动拒绝，用户无任何可操作 UI
- [#15283](https://github.com/deepseek-ai/deepseek-harness/discussions/15283) [Bug] A tool call persisted with an empty id permanently bricks the session — resume synthesizes a tool/result closer that the format rejects
- [#15276](https://github.com/deepseek-ai/deepseek-harness/discussions/15276) [Bug] Pasting an image copied from WeChat fails: clipboard declares image/png but the bytes are BMP
- [#15273](https://github.com/deepseek-ai/deepseek-harness/discussions/15273) [Bug] a reasoning-only stop is accepted as success, so a degenerate provider completion ends the turn silently instead of raising EMPTY_RESPONSE
- [#15262](https://github.com/deepseek-ai/deepseek-harness/discussions/15262) [Bug] System prompt section updates stack full copies in history (~24K tokens each), inflating long-session context
- [#15213](https://github.com/deepseek-ai/deepseek-harness/discussions/15213) [Bug][Desktop/Windows] Detached dsh-cua-windows.exe stays alive 10 min after quit, blocking MoveFileExW and silently rolling back auto-updates
- [#15261](https://github.com/deepseek-ai/deepseek-harness/discussions/15261) [bug] DeepSeek Harness Desktop 0.2.0.5 fails to start on Windows 11 24H2 — std::string_view::substr length_error in startup path
- [#15260](https://github.com/deepseek-ai/deepseek-harness/discussions/15260) [Bug] mountPreset() rejects with plain Error, so the subagent tool result keeps failureCode: null
- [#15259](https://github.com/deepseek-ai/deepseek-harness/discussions/15259) [Bug] ctx.web.search()/fetch() let a provider's plain Error escape, so the tool result keeps failureCode: null
- [#15257](https://github.com/deepseek-ai/deepseek-harness/discussions/15257) [Bug] One untrimmed schedule prompt silently disables every automation task
- [#15256](https://github.com/deepseek-ai/deepseek-harness/discussions/15256) [Bug] IM bot "workspace" binding is persisted as cwd only — bot sessions always land in Ungrouped and cannot be re-grouped
- [#15255](https://github.com/deepseek-ai/deepseek-harness/discussions/15255) [Bug]Sandbox Write-Escape Report [High]
- [#15246](https://github.com/deepseek-ai/deepseek-harness/discussions/15246) [Bug] Seeded session copy in another workspace keeps the source id and a stale cwd → `corrupt session log` aborts dsh-workspace
- [#15247](https://github.com/deepseek-ai/deepseek-harness/discussions/15247) [Bug] dsh-hmr: "restart required" log drops the ResolutionRestartRequired message and package name
- [#11826](https://github.com/deepseek-ai/deepseek-harness/discussions/11826) [Bug] pwsh rejects a repeated sandbox mode with a blank justification, while bash and fs accept it
- [#15242](https://github.com/deepseek-ai/deepseek-harness/discussions/15242) [Bug] AI generates infinite unhelpful repetitions (useless words or emojis) with no built-in stop limit
- [#15240](https://github.com/deepseek-ai/deepseek-harness/discussions/15240) Bug: Desktop profile 插件升级必失败 — carrier 硬编码内置 pnpm，与 profile 既有 pnpm 版本/store 不匹配（ERR_PNPM_UNEXPECTED_STORE）
- [#15238](https://github.com/deepseek-ai/deepseek-harness/discussions/15238) [Bug] Desktop app quits at startup when its local host is unreachable (10 s connect timeout, no retry, empty session list)
- [#15232](https://github.com/deepseek-ai/deepseek-harness/discussions/15232) [BUG] Desktop main process: uncaught "setTypeOfService EINVAL" from bundled undici H1 writer
- [#15230](https://github.com/deepseek-ai/deepseek-harness/discussions/15230) [BUG] Desktop: the sidebar's Workspaces section disappears after a live plugin reload until the app restarts
- [#15151](https://github.com/deepseek-ai/deepseek-harness/discussions/15151) [Bug] Whitespace-only assistant replies complete silently instead of triggering EMPTY_RESPONSE
- [#15228](https://github.com/deepseek-ai/deepseek-harness/discussions/15228) [BUG] Rename session dialog treats IME composition-confirm Enter as submit
- [#11590](https://github.com/deepseek-ai/deepseek-harness/discussions/11590) [BUG] DSH 桌面版启动失败（Web authentication failed）：认证 cookie 无界累积撑爆请求头，30 天内约 70 次启动后触发
- [#15178](https://github.com/deepseek-ai/deepseek-harness/discussions/15178) [Bug] Turn end stalls 20–30 s when the session cwd sits inside a large git repo (workspace-changes runs `git add -A` every turn)
- [#11601](https://github.com/deepseek-ai/deepseek-harness/discussions/11601) [Bug] dsh account: GET /auth-api/v0/users/current returns 403 (CloudFront WAF) for the official client's default User-Agent - profile reads fail silently
- [#15215](https://github.com/deepseek-ai/deepseek-harness/discussions/15215) [Bug] Missing icon for "Open in external browser" in URL context menu
- [#15027](https://github.com/deepseek-ai/deepseek-harness/discussions/15027) [BUG] Session becomes unavailable ("conversation service unavailable through the session scope") when a large local repo tree + coding-repos.json are present
- [#8610](https://github.com/deepseek-ai/deepseek-harness/discussions/8610) [Bug] 桌面端侧栏：冷会话（未打开过）的标题一律显示"未命名"，投影缓存里的 title 行不被采用（0.2.0-rc.2）
- [#15203](https://github.com/deepseek-ai/deepseek-harness/discussions/15203) [Bug] Windows 新建会话后约 3 秒 renderer 崩溃（dsh-desktop 0.2.2-rc.5）
- [#15114](https://github.com/deepseek-ai/deepseek-harness/discussions/15114) [Bug] dsh-desktop 0.2.2-rc.5（Windows）启动偶发失败：主进程 fetch 收到 ECONNRESET 后被当成致命错误退出
- [#15183](https://github.com/deepseek-ai/deepseek-harness/discussions/15183) [Bug][0.2.3-alpha.4] vendor/http 的 file:/data: handler 大小写敏感比较 method，http.get() 读本地文件恒 405，im_send_file 在所有 IM adapter 上失败
- [#4615](https://github.com/deepseek-ai/deepseek-harness/discussions/4615) [Bug] dsh-llm-pi-ai sends non png/jpeg/gif images as-is; LM Studio rejects webp with 400 "'url' field must be a base64 encoded image."
- [#9718](https://github.com/deepseek-ai/deepseek-harness/discussions/9718) [Bug] Windows desktop: "browser time zone is unavailable" blocks chat with British Columbia Standard Time
- [#15135](https://github.com/deepseek-ai/deepseek-harness/discussions/15135) [Bug] Gemini tool call replay drops sibling-part thoughtSignature and fails with 400 on -latest aliases
- [#15187](https://github.com/deepseek-ai/deepseek-harness/discussions/15187) [bug]请求体在孤立 UTF-16 代理字符处静默截断，导致会话无法继续
- [#15186](https://github.com/deepseek-ai/deepseek-harness/discussions/15186) [Bug] 桌面版 0.2.2-rc.5：外壳对本地 Host 的第一个回环请求被 RST 后零重试直接退出（phase: running / fetch failed / ECONNRESET）
- [#15181](https://github.com/deepseek-ai/deepseek-harness/discussions/15181) [BUG]EPERM: operation not permitted, open file failed
- [#15165](https://github.com/deepseek-ai/deepseek-harness/discussions/15165) [BUG] Goal 执行中 edit 后，已接纳 turn 的后续 step 仍执行旧目标（DSH 0.2.2-rc.5）
- [#12012](https://github.com/deepseek-ai/deepseek-harness/discussions/12012) [BUG] documentpreview 打包的 pdfjs-dist 6.3.289 缺失 getOrInsertComputed polyfill，.pdf/.docx/.pptx 预览全量崩溃
- [#15161](https://github.com/deepseek-ai/deepseek-harness/discussions/15161) [Bug] Cancelled resume can crash the host with an unhandled rejection from abandoned SessionData close()
- [#15127](https://github.com/deepseek-ai/deepseek-harness/discussions/15127) [Bug] Reflected API keys in 401 errors are written to session.jsonl in plaintext and passed back to the model by web_search
- [#12275](https://github.com/deepseek-ai/deepseek-harness/discussions/12275) [Bug] Microsoft Store 版 PowerShell 7 无法出现在终端 shell 菜单（App Execution Alias 的 `stat()` 抛 `EACCES`）
- [#15169](https://github.com/deepseek-ai/deepseek-harness/discussions/15169) [Bug] 附件上传在 exfat 上必然失败：硬链接要求未检测，错误提示却让人重试
- [#15162](https://github.com/deepseek-ai/deepseek-harness/discussions/15162) [Bug] JSONL: a directory fsync failure after the first-write link() wedges the session handle (every later flush fails with "a log already exists on disk")
- [#15159](https://github.com/deepseek-ai/deepseek-harness/discussions/15159) [Bug] DeepSeek Harness 启动崩溃，提示 timeout-policy / mcp-manager 等模块错误
- [#15155](https://github.com/deepseek-ai/deepseek-harness/discussions/15155) [Bug] 请求体积超网关上限时无法自救：图片预算只管图片，/compact 又复用同一前缀，长会话永久卡死在 413
- [#15154](https://github.com/deepseek-ai/deepseek-harness/discussions/15154) [Bug] Windows：沙箱给工作区目录打 Low 完整性标签且永不回收，导致该目录内所有可执行文件以受限身份运行（安装包报「错误 5：拒绝访问」）
- [#15150](https://github.com/deepseek-ai/deepseek-harness/discussions/15150) [Bug] User steering during multi-tool execution does not stop unstarted subsequent tools in the same step
- [#15148](https://github.com/deepseek-ai/deepseek-harness/discussions/15148) [Bug] dsh 0.2.3-alpha.4 上下文压缩遇到模型端报错后整个会话被卡住
- [#15147](https://github.com/deepseek-ai/deepseek-harness/discussions/15147) [Bug] Token meter ignores provider-reported usage below its 4-chars/token estimate and compacts prematurely
- [#15146](https://github.com/deepseek-ai/deepseek-harness/discussions/15146) [Bug] Stream reader hangs after terminal completion events (response.completed / finish_reason: stop) when the server keeps the connection open
- [#15005](https://github.com/deepseek-ai/deepseek-harness/discussions/15005) [Bug] A message injected without `role`/`id` is persisted, then every turn fails with 422 "missing field `role`" — and the session may not reopen
- [#15144](https://github.com/deepseek-ai/deepseek-harness/discussions/15144) [Bug] SSE keepalive comments, Anthropic pings, and Responses progress events do not reset the stream idle watchdog
- [#15141](https://github.com/deepseek-ai/deepseek-harness/discussions/15141) [Bug] github-copilot route replays Claude thinking blocks and GPT encrypted_content, causing 400 errors on follow-up turns
- [#15124](https://github.com/deepseek-ai/deepseek-harness/discussions/15124) [Bug] MCP tool structuredContent is dropped when rendering tool results for the model
- [#15138](https://github.com/deepseek-ai/deepseek-harness/discussions/15138) [Bug] OpenAI Responses replays overlong call_id and reasoning item IDs (>64 chars) verbatim
- [#15137](https://github.com/deepseek-ai/deepseek-harness/discussions/15137) [Bug] Anthropic requests still replay historical thinking blocks after switching reasoningEffort to off
- [#15136](https://github.com/deepseek-ai/deepseek-harness/discussions/15136) [Bug] Windows 无名 Shell handler 导致 open-in-app 应用列表整体失败（E_FAIL / 0x80004005）
- [#13730](https://github.com/deepseek-ai/deepseek-harness/discussions/13730) [Bug] 0.2.2-rc.5 desktop auto-update leaves official optional bundles at rc.3 — preflight disables session-query-sqlite, sessionController unavailable
- [#15134](https://github.com/deepseek-ai/deepseek-harness/discussions/15134) [Bug] Gemini stream crashes on trailing [DONE] marker and misreports mid-stream 429 errors as incomplete JSON
- [#15133](https://github.com/deepseek-ai/deepseek-harness/discussions/15133) [Bug] DSH Host 因内置 undici 的 HTTP/2 孤儿流未捕获错误而退出（InformationalError: socket idle timeout）
- [#15132](https://github.com/deepseek-ai/deepseek-harness/discussions/15132) [Bug] Responses API parser ignores terminal-only items in response.completed and aborts on missing output_item.done
- [#15131](https://github.com/deepseek-ai/deepseek-harness/discussions/15131) [Bug] OpenAI-compatible streamed tool calls drop later function.name chunks on same ID
- [#15129](https://github.com/deepseek-ai/deepseek-harness/discussions/15129) [Bug] Browser lane fails on Chrome 152: --remote-debugging-pipe rejected, new-tab gets EPERM - no port fallback
- [#15128](https://github.com/deepseek-ai/deepseek-harness/discussions/15128) [Bug] Responses API done snapshot unconditionally overwrites streamed tool call arguments
- [#14795](https://github.com/deepseek-ai/deepseek-harness/discussions/14795) [BUG] Reasoning-only responses are silently treated as completed turns (empty reply)
- [#15126](https://github.com/deepseek-ai/deepseek-harness/discussions/15126) [Bug] 0.2.2-rc.5 CSS 打包缺陷：多余的 } 使消息操作按钮样式失效（复制/分享渲染成浏览器默认样式）
- [#9545](https://github.com/deepseek-ai/deepseek-harness/discussions/9545) [Bug] 大会话把会话卡死：运行时 OOM 退出 134、改小后历史加载静默失败、上下文超出模型窗口时压缩死循环
- [#15082](https://github.com/deepseek-ai/deepseek-harness/discussions/15082) [Bug][Windows] 0.2.2-rc.5 默认 workspace-write 打开桌面即静默写入 Low 标签，导致 exe 完整性降级（NSIS 安装失败）且修复后持续复发
- [#14229](https://github.com/deepseek-ai/deepseek-harness/discussions/14229) [Bug][Windows] workspace 授权递归写入 Low 完整性标签，导致目录被判为 Internet 区并弹「打开文件 - 安全警告」 | Workspace grant recursively applies a Low-integrity mandatory label → Internet Zone mapping → "Open File - Security Warning"
- [#15106](https://github.com/deepseek-ai/deepseek-harness/discussions/15106) [Bug] 会话内调用 install_bundle 触发宿主死锁：HMR 独占事务与发起会话互锁，全链零超时，只能强杀进程恢复（Desktop 0.2.2-rc.5 + IM QQ 渠道）
- [#15105](https://github.com/deepseek-ai/deepseek-harness/discussions/15105) [Bug][Desktop][Windows] 选中文字后前端假死：能滚动但点击/键盘/F12 全部无效，渲染进程卡在 drag-and-drop 状态（0.2.2-rc.5）
- [#14863](https://github.com/deepseek-ai/deepseek-harness/discussions/14863) [Bug] Historical calls to removed MCP tools are still replayed as native tool_use blocks after restart
- [#14728](https://github.com/deepseek-ai/deepseek-harness/discussions/14728) [Bug] openai-completions: empty tool-call id/name bricks session load (writer/loader asymmetry; fix in #10732 still unmerged)
- [#15098](https://github.com/deepseek-ai/deepseek-harness/discussions/15098) [Bug] 插件依赖重载后出现 inflate 非函数错误 / Plugin dependency reload fails with `inflate is not a function`
- [#4276](https://github.com/deepseek-ai/deepseek-harness/discussions/4276) Bug: acp permission requests carry only toolCallId, so no client can describe what it is approving
- [#15095](https://github.com/deepseek-ai/deepseek-harness/discussions/15095) [Bug] Steering/interrupt failures are silent: client drops session/steer-unavailable and session/queue-item-not-found
- [#15059](https://github.com/deepseek-ai/deepseek-harness/discussions/15059) [Bug] "The request body did not arrive in time" 400 is classified as INVALID_REQUEST, so a recoverable timeout ends the turn with no retry
- [#15093](https://github.com/deepseek-ai/deepseek-harness/discussions/15093) [Bug] 同一轮内重复的 PTC 子调用 ID 可使其他工作区的会话全文搜索失败
- [#14775](https://github.com/deepseek-ai/deepseek-harness/discussions/14775) [Bug] Image budget counts raw bytes while base64 goes on the wire — requests hit the 32 MiB cost band with 413
- [#441](https://github.com/deepseek-ai/deepseek-harness/discussions/441) [Bug] Profile `cordis.yml` is rewritten non-atomically on every boot, so concurrent launches intermittently fail to load
- [#14838](https://github.com/deepseek-ai/deepseek-harness/discussions/14838) [Bug][Desktop/Windows] 0.2.2-rc.5 host/renderer repeated OOM: V8 heap exhausted after long sessions; installer ships no crashpad_handler.exe
- [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) [Bug] 长会话把 host 顶到 V8 堆上限后 SIGABRT（exit 134）
- [#12641](https://github.com/deepseek-ai/deepseek-harness/discussions/12641) [BUG] 超大会话日志导致 dsh 宿主 OOM（exit 134），打开即崩
- [#11830](https://github.com/deepseek-ai/deepseek-harness/discussions/11830) [Bug] Desktop host aborts with "JavaScript heap out of memory" (~2.9 GB) and the 4 GB heap cap cannot be raised from outside
- [#11380](https://github.com/deepseek-ai/deepseek-harness/discussions/11380) [Bug] Desktop Host aborts with SIGABRT (exit 134) at the ~4 GB V8 heap ceiling; restored long sessions reach it during startup
- [#14948](https://github.com/deepseek-ai/deepseek-harness/discussions/14948) [Bug][Desktop 0.2.2-rc.5] macOS 文件预览「用 VS Code 打开」无反应
- [#356](https://github.com/deepseek-ai/deepseek-harness/discussions/356) [Bug] Image upload rejected with "current model does not support images" even after switching to a non-DeepSeek model — custom pi-ai provider models silently default to text-only input
- [#15060](https://github.com/deepseek-ai/deepseek-harness/discussions/15060) [Bug] ACP profile ignores the signed-in DeepSeek account: dsh-acp-app hardcodes provider deepseek-official → notSignedIn (0.2.2-rc.5)
- [#14369](https://github.com/deepseek-ai/deepseek-harness/discussions/14369) [Bug] Session permanently unusable after image + literal `<|image_pad|>` in history; Trajectory view hides the failure report
- [#15081](https://github.com/deepseek-ai/deepseek-harness/discussions/15081) [Bug] 种子头 session.v4.jsonl 与 .zstd 并存导致 storage 全挂（rc.5 仍全 root 硬失败）
- [#15075](https://github.com/deepseek-ai/deepseek-harness/discussions/15075) [Bug] All turns fail instantly with "tools?.schemas is not a function" — dsh-genui 0.17.0 incompatible with 0.2.3-alpha.3
- [#15039](https://github.com/deepseek-ai/deepseek-harness/discussions/15039) [Bug] web_fetch-ingested external content can permanently brick a session — provider content-risk rejections have no classification, circuit breaker, or repair path
- [#14959](https://github.com/deepseek-ai/deepseek-harness/discussions/14959) [Bug] 第三方插件加载抛错会让 Host 直接退出，并进入崩溃重启循环；恢复流程会备份整个 profile patch
- [#15071](https://github.com/deepseek-ai/deepseek-harness/discussions/15071) [Bug] `refusal` stop reason is turned into MALFORMED_RESPONSE, so a model refusal looks like an app crash
- [#15068](https://github.com/deepseek-ai/deepseek-harness/discussions/15068) [Bug] Markdown 预览器打开后无法退出，整个右侧边栏消失，只能重启应用
- [#8123](https://github.com/deepseek-ai/deepseek-harness/discussions/8123) [bug] Auto review 在 step-5-preview 下 reviewer 返回正文加 tool_call 标记而非 JSON，导致会话所有工具调用被拒（与 #7773 同后果、不同根因）
- [#15063](https://github.com/deepseek-ai/deepseek-harness/discussions/15063) [bug]设置 → 模型（llm-pi-ai）在存在高层 patch 时完全无法保存，且错误信息不给任何出路

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-10T12:33:22.180Z_