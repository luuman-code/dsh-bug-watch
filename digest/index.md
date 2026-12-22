# DSH Bug Watch — 2026-12-22

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 46

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
_（无）_

## 📝 仅报告 — 无人互动
- [#16276](https://github.com/deepseek-ai/deepseek-harness/discussions/16276) [Bug] 删除旧模型提供商后，所有旧会话因上下文压缩失败而无法切换模型
- [#16274](https://github.com/deepseek-ai/deepseek-harness/discussions/16274) [Bug] 请求 input 达到 1000 项后固定失败：压缩只看 token、溢出恢复不识别该错误（0.3.0-rc.3 / Anthropic-messages 网关）
- [#16271](https://github.com/deepseek-ai/deepseek-harness/discussions/16271) [Bug] Windows 10 截图失败：WINDOW_CHANGED（GraphicsCaptureItem.Size 与 frame.ContentSize 不一致）
- [#16270](https://github.com/deepseek-ai/deepseek-harness/discussions/16270) [Bug]升级包能完整下载，但在下载完成后的 「数字签名验证」阶段失败
- [#16269](https://github.com/deepseek-ai/deepseek-harness/discussions/16269) [Bug] 数字密集型长会话自动压缩后仍超阈值，重试只选中刚生成的摘要（compaction-basic）
- [#16265](https://github.com/deepseek-ai/deepseek-harness/discussions/16265) [Bug] 工作区会话搜索：有筛选条件时搜索框应强制可见，当前会隐藏并只显示「无匹配会话」
- [#16230](https://github.com/deepseek-ai/deepseek-harness/discussions/16230) [Bug][Windows] 左侧栏滚动到顶部导航区（插件/自动化任务等）时鼠标滚轮明显卡顿/顿挫（scroll-handoff 接管 + scroll-state 切换）
- [#16212](https://github.com/deepseek-ai/deepseek-harness/discussions/16212) [Bug] Sidebar on mobile web: Workspaces list cannot scroll while panel rows are pinned
- [#16205](https://github.com/deepseek-ai/deepseek-harness/discussions/16205) [Bug] Desktop 0.3.0-rc.4 on Windows 11: host stops responding after a remote prompt; turn ends interrupted in the same millisecond without step/start or provider request (related to #4755)
- [#16069](https://github.com/deepseek-ai/deepseek-harness/discussions/16069) [Bug] MODEL_SWITCH_COMPACTION_FAILED 每个 turn 重试压缩约 9 小时，消耗 15.5 亿 token，缺少熔断
- [#16106](https://github.com/deepseek-ai/deepseek-harness/discussions/16106) [Bug] 0.3.0-rc.4：连续 12 步在 49-token 候选上压缩失败，跨轮次累计等待 234 秒 / Repeated pre-step compaction after shrink rejection
- [#16187](https://github.com/deepseek-ai/deepseek-harness/discussions/16187) [Bug] llm-pi-ai caps replies at 1 token near the context window, before compaction starts
- [#423](https://github.com/deepseek-ai/deepseek-harness/discussions/423) [Bug Report] Windows 工作区：连接后外部创建/移入的子目录永远无法写入（capability ACE 永不补授）
- [#6841](https://github.com/deepseek-ai/deepseek-harness/discussions/6841) [Bug] 出站 HTTP/2 无开关：undici v8 默认 allowH2=true，H2 会话级故障会拖死 agent 主路径
- [#16257](https://github.com/deepseek-ai/deepseek-harness/discussions/16257) [Bug] Node v26.13.1 HTTP/2 下 opencode-go 并发大上下文出现 ENHANCE_YOUR_CALM，伴随请求重试与自动审查失败
- [#1859](https://github.com/deepseek-ai/deepseek-harness/discussions/1859) Bug: session search crashes with `RangeError: Invalid string length` on large sessions (root cause + fix)
- [#16255](https://github.com/deepseek-ai/deepseek-harness/discussions/16255) [Bug] External subagent settlement notice silently dropped when the parent is idle (fiber.state !== ACTIVE) — delegation result never delivered
- [#16002](https://github.com/deepseek-ai/deepseek-harness/discussions/16002) [Bug] Stop-and-archive dialog overflows the viewport and hides its action buttons when a session has many scheduled tasks
- [#13502](https://github.com/deepseek-ai/deepseek-harness/discussions/13502) [Bug] Sessions started by a slash command (/goal) never get a title or recency, so they vanish from the session list
- [#16254](https://github.com/deepseek-ai/deepseek-harness/discussions/16254) [Bug] Windows Desktop 0.3.0-rc.4 host exits 134 during V8 FastJsonStringify final string allocation
- [#16252](https://github.com/deepseek-ai/deepseek-harness/discussions/16252) [Bug] 图片较多的旧会话在自动卸载图片后仍不可用：Files 回退触发 IMAGE_OFFLOAD_REQUIRED，重试最终 TIMEOUT/TRANSPORT（Desktop 0.3.0-rc.4）
- [#16124](https://github.com/deepseek-ai/deepseek-harness/discussions/16124) Bug: llm-pi-ai replays assistants with zero usage, so max_tokens is clamped from a char estimate (~2.7x too high) and replies truncate at 32768
- [#16250](https://github.com/deepseek-ai/deepseek-harness/discussions/16250) [Bug][Windows 桌面端] 覆盖升级会清空位于安装目录内的 DSH_HOME 与工作区，导致全部会话、插件和用户文件丢失
- [#16215](https://github.com/deepseek-ai/deepseek-harness/discussions/16215) [Bug] SQLite session search can miss a stored message when a live session attaches and detaches during listing
- [#16247](https://github.com/deepseek-ai/deepseek-harness/discussions/16247) [Bug][Desktop/Windows] 更新卡在「安装并重启」转圈：下载完成后 windowShown() 等 show，最小化后从任务栏恢复只发 restore（0.3.0-rc.4 仍在）
- [#16243](https://github.com/deepseek-ai/deepseek-harness/discussions/16243) [Bug] 会话运行中 session.v4.jsonl.zstd 被截断（133 KB → 6.5 KB），会话从列表消失且无法恢复
- [#15187](https://github.com/deepseek-ai/deepseek-harness/discussions/15187) [bug]请求体在孤立 UTF-16 代理字符处静默截断，导致会话无法继续
- [#16239](https://github.com/deepseek-ai/deepseek-harness/discussions/16239) [Bug] Offer compat.supportsMidConvoSystemMessages on openai-responses routes (consistent with Anthropic in 64d98176)
- [#15334](https://github.com/deepseek-ai/deepseek-harness/discussions/15334) [Bug] dsh-timeline persists full model requests; 96-97% of large session logs, drives host heap OOM (0.2.3-alpha.4)
- [#16231](https://github.com/deepseek-ai/deepseek-harness/discussions/16231) [Bug] workspace-changes 异常退出后不清理 `%TEMP%\dsh-workspace-changes-*`，实测累积 387 GB（0.3.0-rc.4 / master 仍未修）
- [#15943](https://github.com/deepseek-ai/deepseek-harness/discussions/15943) [Bug][MCP] Unchanged tools return UNKNOWN_TOOL in the current step after tools/list_changed (0.3.0-rc.3)
- [#15355](https://github.com/deepseek-ai/deepseek-harness/discussions/15355) [Bug] A step gate that keeps refusing a turn makes schedule recovery wake the Agent again and again
- [#12495](https://github.com/deepseek-ai/deepseek-harness/discussions/12495) [BUG] Auto review fails with ChatGPT/Codex: Unsupported parameter: temperature
- [#15305](https://github.com/deepseek-ai/deepseek-harness/discussions/15305) [Bug] open-in-app cannot launch Electron editors: ELECTRON_RUN_AS_NODE leaks from the desktop Host into spawned apps
- [#14605](https://github.com/deepseek-ai/deepseek-harness/discussions/14605) [Bug][0.2.3-alpha.3] ui-primitives Menu: dependency-less effect calls setExternalAnchor every render → React 19 error #185 during streaming turns
- [#14470](https://github.com/deepseek-ai/deepseek-harness/discussions/14470) [bug] ContextMeter disappears from composer dock while voice input is active
- [#16226](https://github.com/deepseek-ai/deepseek-harness/discussions/16226) [Bug] Ordinary "New Session" reuses hidden blank origin:"side" sessions (client candidate + Host claim/reuseLive)
- [#16218](https://github.com/deepseek-ai/deepseek-harness/discussions/16218) [Bug][Linux] Default Workspace is not created without xdg-user-dirs: no fallback to ~/Documents
- [#13848](https://github.com/deepseek-ai/deepseek-harness/discussions/13848) [Bug][PTC] 完全权限下 run_code 连续 45 次因提权参数被拒，0.2.2-rc.5 仍可复现校验错误
- [#11883](https://github.com/deepseek-ai/deepseek-harness/discussions/11883) [Bug] 启动页 loading 圆环渲染成圆角方形 —— `corner-shape: superellipse(1.5)` 经 `border-radius: inherit` 刷到 `.spinner::after`
- [#16216](https://github.com/deepseek-ai/deepseek-harness/discussions/16216) [Bug] A concurrent first commit can make SQLite list() report SESSION_STORAGE_MISSING
- [#16214](https://github.com/deepseek-ai/deepseek-harness/discussions/16214) [Bug] 0.3.0-rc.4：timeline_read 把可选字段的空字符串当成已填写，正常状态查询反复报错
- [#11084](https://github.com/deepseek-ai/deepseek-harness/discussions/11084) [Bug] A workspace registered at a path later replaced by a junction can never attach a session — its cwd resolves elsewhere, permanently
- [#16201](https://github.com/deepseek-ai/deepseek-harness/discussions/16201) [bug][dsh-0.3.0-rc.4][wsl/web] 加载超大会话时出现oom问题
- [#16199](https://github.com/deepseek-ai/deepseek-harness/discussions/16199) [Bug][macOS] 点击 Dock 图标无法把 DeepSeek Harness 窗口带到最前（activate 的 hasVisibleWindows 判断有误）
- [#16198](https://github.com/deepseek-ai/deepseek-harness/discussions/16198) [Bug][Desktop 0.3.0-rc.4][Windows] 修改 cordis.patch.yml 热重载 workspace / session-projection-cache 时 Host 崩溃

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-22T05:11:14.354Z_