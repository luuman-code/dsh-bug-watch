# DSH Bug Watch — 2026-12-13

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 35

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
_（无）_

## 📝 仅报告 — 无人互动
- [#15361](https://github.com/deepseek-ai/deepseek-harness/discussions/15361) [Bug] A folder cannot be listed when one child cannot be resolved (symlink loop, protected folder)
- [#15359](https://github.com/deepseek-ai/deepseek-harness/discussions/15359) [Bug] web_fetch returns only the page head for pages that are mostly inline script
- [#11084](https://github.com/deepseek-ai/deepseek-harness/discussions/11084) [Bug] A workspace registered at a path later replaced by a junction can never attach a session — its cwd resolves elsewhere, permanently
- [#15414](https://github.com/deepseek-ai/deepseek-harness/discussions/15414) [Bug] 0.3.0-rc1 版本无法新建会话和进入已有会话：TypeError: scopedTools.schemas is not a function
- [#15494](https://github.com/deepseek-ai/deepseek-harness/discussions/15494) [Bug] 0.2.2-rc.5 Windows startup failure: new exe path has no inbound firewall rule, loopback connects silently dropped
- [#15493](https://github.com/deepseek-ai/deepseek-harness/discussions/15493) [Bug][Desktop 0.3.0-rc.1][Windows] DOCX 原生预览遇到 0×0 页面记录时白屏
- [#15492](https://github.com/deepseek-ai/deepseek-harness/discussions/15492) [Bug] child-env scrub strips GIT_CONFIG_KEY_n but keeps GIT_CONFIG_COUNT, so every git command in a spawned shell fails
- [#14504](https://github.com/deepseek-ai/deepseek-harness/discussions/14504) [Bug][IM] 斜杠指令在 IM 聊天中全部失效：dsh-im 的 parseCommand 未处理 normalize() 包裹的 <p> 节点
- [#15478](https://github.com/deepseek-ai/deepseek-harness/discussions/15478) [Bug] “Enable now” for plugin A can dismiss plugin B’s install dialog and hide its build approval
- [#15473](https://github.com/deepseek-ai/deepseek-harness/discussions/15473) [BUG] Malformed dsh-session: reference aborts the turn, and the failed message is re-queued at the inbox head (persistent session DoS)
- [#14414](https://github.com/deepseek-ai/deepseek-harness/discussions/14414) [Bug] /compact on a large Session: summarization bypasses the provider retry policy, and the failure text hides the cause
- [#15468](https://github.com/deepseek-ai/deepseek-harness/discussions/15468) [bug] dsh 0.3.0-rc.1 更新会删除所有安装目录下的非应用文件
- [#15467](https://github.com/deepseek-ai/deepseek-harness/discussions/15467) [Bug] Client Remote gateway rejects an omitted optional argument while the Host accepts it — listBundles() fails with "expected 1 argument(s), got 0"
- [#15463](https://github.com/deepseek-ai/deepseek-harness/discussions/15463) [Bug][Desktop 0.3.0-rc.1][Windows] 同时启用 Computer Use 与 Office 预览两个可选 bundle 后 `frame-forwarding` 行重复，插件页该行变为 unaddressable
- [#14948](https://github.com/deepseek-ai/deepseek-harness/discussions/14948) [Bug][Desktop 0.2.2-rc.5] macOS 文件预览「用 VS Code 打开」无反应
- [#9640](https://github.com/deepseek-ai/deepseek-harness/discussions/9640) [Bug] subagent_codex fails with `Product subagent failure (product: Codex; stage: turn; category: product-error)` and no diagnostic
- [#15441](https://github.com/deepseek-ai/deepseek-harness/discussions/15441) [Bug] Execution Host handshake fails between Desktop Electron and stock Node.js with the same Node version (0.3.0-rc.1)
- [#14337](https://github.com/deepseek-ai/deepseek-harness/discussions/14337) [Bug] macOS Desktop: missing UTF-8 locale corrupts Chinese Bash input and hangs commands
- [#15302](https://github.com/deepseek-ai/deepseek-harness/discussions/15302) [Bug] Transport Error (ECONNABORTED) on large context due to single fetch() payload
- [#15456](https://github.com/deepseek-ai/deepseek-harness/discussions/15456) [Bug] 在没有打开 plan 模式的情况下提示： 当前再次出现模式通道冲突：规则要求先通过计划审核，但审核工具返回“仅在计划模式可用”。请将会话先切到计划模式，再切回默认模式，然后回复“继续”，我才能进入实现与验收。
- [#15059](https://github.com/deepseek-ai/deepseek-harness/discussions/15059) [Bug] "The request body did not arrive in time" 400 is classified as INVALID_REQUEST, so a recoverable timeout ends the turn with no retry
- [#8844](https://github.com/deepseek-ai/deepseek-harness/discussions/8844) [Bug] pi-ai adapter discards the provider's stable error code, so upstream stream interruptions become non-retryable PI_AI_ERROR
- [#15451](https://github.com/deepseek-ai/deepseek-harness/discussions/15451) [Bug][UI] 窄窗口（520 DIP）下任务看板只能看到「待规划」一列，建议所有多列面板统一做窄屏适配
- [#15450](https://github.com/deepseek-ai/deepseek-harness/discussions/15450) [BUG]DeepSeek在雷霆大思考的时候一直思考The.The.The
- [#15449](https://github.com/deepseek-ai/deepseek-harness/discussions/15449) [Bug][Desktop 0.3.0-rc.1] Official side-chat bundle is removed after upgrade and requires manual reinstall
- [#15439](https://github.com/deepseek-ai/deepseek-harness/discussions/15439) [Bug] workspace-write 沙箱（Landlock）与受限 Agent 终端（HISTFILE）硬编码 /tmp，未遵循 os.tmpdir() / $TMPDIR
- [#8831](https://github.com/deepseek-ai/deepseek-harness/discussions/8831) [Bug] Opening a large Markdown file in sidebar preview appears to freeze the UI
- [#13006](https://github.com/deepseek-ai/deepseek-harness/discussions/13006) [Bug] /compact 仍使用最近一次路由的模型压缩：会话内切换模型后手动压缩不跟随当前选择
- [#15363](https://github.com/deepseek-ai/deepseek-harness/discussions/15363) [Bug] 侧边栏终端（@xterm/xterm）在移动端中文输入法输入全角“”后再输入"时，会将此前已输入内容整段重复发送
- [#10051](https://github.com/deepseek-ai/deepseek-harness/discussions/10051) [Bug][Desktop] Desktop app crashes on launch with STATUS_BREAKPOINT on Windows 11 build 26200 (Electron 44.7.0)
- [#15434](https://github.com/deepseek-ai/deepseek-harness/discussions/15434) [Bug][Web] Session feed stalls silently on a live socket: a turn shows "running" for hours, no reload involved, nothing marks the dead feed
- [#15432](https://github.com/deepseek-ai/deepseek-harness/discussions/15432) [Bug] A web_search response that stalls mid-body wedges the session for good
- [#12098](https://github.com/deepseek-ai/deepseek-harness/discussions/12098) [Bug][Desktop 0.2.1-rc.5] Startup fatal "bad port": OS-assigned host port can land on the Fetch spec's forbidden-port list
- [#15419](https://github.com/deepseek-ai/deepseek-harness/discussions/15419) [Bug] PTC: tools.job_list() without arguments fails with "binding arguments must be lossless JSON"
- [#15418](https://github.com/deepseek-ai/deepseek-harness/discussions/15418) [Bug][Web] Backspace does nothing at soft-wrap line boundaries in Firefox (Lexical Selection.modify)

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-13T11:12:35.422Z_