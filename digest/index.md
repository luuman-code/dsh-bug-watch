# DSH Bug Watch — 2026-12-20

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 31

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
_（无）_

## 📝 仅报告 — 无人互动
- [#16133](https://github.com/deepseek-ai/deepseek-harness/discussions/16133) [Bug] cua-mcp maintenance sessions pollute the Desktop history list and always fail to load (tool/ptc-dispatch-start is outside an open turn)
- [#16127](https://github.com/deepseek-ai/deepseek-harness/discussions/16127) Bug: assistant text block after tool_use (from another provider) makes DeepSeek /anthropic reject every request with 400
- [#16124](https://github.com/deepseek-ai/deepseek-harness/discussions/16124) Bug: llm-pi-ai replays assistants with zero usage, so max_tokens is clamped from a char estimate (~2.7x too high) and replies truncate at 32768
- [#16122](https://github.com/deepseek-ai/deepseek-harness/discussions/16122) [Bug] lake cannot executing lean in Workspace Write mode
- [#16118](https://github.com/deepseek-ai/deepseek-harness/discussions/16118) Bug: crash during compaction leaves the session log unreadable (turn/end crosses an open compaction)
- [#16117](https://github.com/deepseek-ai/deepseek-harness/discussions/16117) [Bug] credentials-local modifyRecord accepts a malformed record key, which bricks DSH boot
- [#16116](https://github.com/deepseek-ai/deepseek-harness/discussions/16116) [Bug] Active schedule loses its timer forever after EPERM writing schedule.json
- [#16115](https://github.com/deepseek-ai/deepseek-harness/discussions/16115) [Bug] Stale opencode-go catalog in DSH 0.3.0-rc.4: deepseek-v4.1-flash labeled "Flash 1017" and Fast variant missing
- [#16106](https://github.com/deepseek-ai/deepseek-harness/discussions/16106) [Bug] 0.3.0-rc.4：连续 12 步在 49-token 候选上压缩失败，跨轮次累计等待 234 秒 / Repeated pre-step compaction after shrink rejection
- [#16100](https://github.com/deepseek-ai/deepseek-harness/discussions/16100) [Bug][Windows][CUA] activate() fails with FOREGROUND_DENIED: Windows.Activate() uses a bare SetForegroundWindow(), blocking system input for apps that ignore posted messages
- [#16099](https://github.com/deepseek-ai/deepseek-harness/discussions/16099) [Bug] 内置 Computer Use（Windows）窗口截图一律失败：WINDOW_CHANGED
- [#16098](https://github.com/deepseek-ai/deepseek-harness/discussions/16098) Bug: /compact 后 profile package.json 与 cordis.patch.yml 被 initProfile() 覆盖（附 gist 全量报告）
- [#6218](https://github.com/deepseek-ai/deepseek-harness/discussions/6218) Bug: reasoning-only completions are reported as successful - the EMPTY_RESPONSE guard tests order.length, which counts the reasoning block
- [#14422](https://github.com/deepseek-ai/deepseek-harness/discussions/14422) [Bug] Auto review: the reviewer request drops the session reasoningEffort, so thinking-only routes block every reviewed tool
- [#16095](https://github.com/deepseek-ai/deepseek-harness/discussions/16095) [Bug] Windows 桌面端：右栏空白处滚轮会滚动整个文档——侧栏/对话/右栏整体位移，fixed 标题栏不动（附帧差分证据与一行修复建议）
- [#15334](https://github.com/deepseek-ai/deepseek-harness/discussions/15334) [Bug] dsh-timeline persists full model requests; 96-97% of large session logs, drives host heap OOM (0.2.3-alpha.4)
- [#16091](https://github.com/deepseek-ai/deepseek-harness/discussions/16091) [Bug][Windows Desktop] In-app update fails during Authenticode verification — Suggestion to offer "Save installer…" and a non-sandboxed launch location
- [#15228](https://github.com/deepseek-ai/deepseek-harness/discussions/15228) [BUG] Rename session dialog treats IME composition-confirm Enter as submit
- [#15725](https://github.com/deepseek-ai/deepseek-harness/discussions/15725) [Bug] agent-team 的 defaultEnabled 对 Web「新会话」不生效：空白 Session 复用走 resume，被 source===startup 挡住
- [#9434](https://github.com/deepseek-ai/deepseek-harness/discussions/9434) [Bug] opencode-go/deepseek-v4.1-flash: prompt_tokens + max_tokens > 2^20 时上游 400，错误体被截成 31 字节（UI 显示 "400 status code (no body)"），可用上下文只剩 63%
- [#16085](https://github.com/deepseek-ai/deepseek-harness/discussions/16085) [Bug] Windows 桌面版 0.3.0-rc.4 远程执行主机握手失败：Electron 宿主与独立 Node daemon 的 V8 序列化帧版本不兼容
- [#15581](https://github.com/deepseek-ai/deepseek-harness/discussions/15581) [Bug] IM 斜杠命令全部失效：parseCommand() 与 normalize() 不兼容（dsh-im 0.3.0-rc.1）
- [#16069](https://github.com/deepseek-ai/deepseek-harness/discussions/16069) [Bug] MODEL_SWITCH_COMPACTION_FAILED 每个 turn 重试压缩约 9 小时，消耗 15.5 亿 token，缺少熔断
- [#16081](https://github.com/deepseek-ai/deepseek-harness/discussions/16081) [Bug][Windows][NVIDIA] 2K 主屏整窗频繁闪烁：NVIDIA 垂直同步设为“快”时出现，关闭后恢复正常
- [#15395](https://github.com/deepseek-ai/deepseek-harness/discussions/15395) [Bug] Synchronous client HMR polling can stall all desktop host requests on slow filesystem metadata reads
- [#16080](https://github.com/deepseek-ai/deepseek-harness/discussions/16080) [Bug][Windows][Updater] In-app update silently fails and never restarts (MoveFileExW error 5): VS Code watches the PATH entry inside the install dir; helper processes survive quit; no error shown
- [#16077](https://github.com/deepseek-ai/deepseek-harness/discussions/16077) [Bug][macOS][Computer Use] window.click(elementId) routes Office popup items to the main window; selection is dismissed without being applied
- [#15413](https://github.com/deepseek-ai/deepseek-harness/discussions/15413) [Bug] 手机浏览器/PWA 弹出软键盘时输入框被遮挡，不随键盘上移
- [#13902](https://github.com/deepseek-ai/deepseek-harness/discussions/13902) [Bug] Compaction overflow recovery deadlocks when the compacted span itself exceeds the model's context window
- [#16075](https://github.com/deepseek-ai/deepseek-harness/discussions/16075) [Bug][Windows] Slash-prefixed drive file links (/D:/...) fail in preview
- [#3222](https://github.com/deepseek-ai/deepseek-harness/discussions/3222) [Bug] HTTP 403 授权拒绝被归类为 AUTH，UI 显示 "API key is invalid"，原始错误不可见

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-20T03:14:23.434Z_