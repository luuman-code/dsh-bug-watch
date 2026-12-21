# DSH Bug Watch — 2026-12-21

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 30

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#16169](https://github.com/deepseek-ai/deepseek-harness/discussions/16169) **[Bug][Windows] 自定义安装目录启动即闪退（0x80000003）：继承孤立 AppContainer SID 且缺失 ALL APPLICATION PACKAGES 权限**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-21

## 📝 仅报告 — 无人互动
- [#16187](https://github.com/deepseek-ai/deepseek-harness/discussions/16187) [Bug] llm-pi-ai caps replies at 1 token near the context window, before compaction starts
- [#15305](https://github.com/deepseek-ai/deepseek-harness/discussions/15305) [Bug] open-in-app cannot launch Electron editors: ELECTRON_RUN_AS_NODE leaks from the desktop Host into spawned apps
- [#12278](https://github.com/deepseek-ai/deepseek-harness/discussions/12278) [bug]工具调用失导致败任务停滞的问题
- [#16185](https://github.com/deepseek-ai/deepseek-harness/discussions/16185) [Bug] `web_search`/`web_fetch` missing from the first model request of fresh Agents (subagent spawn / resume) — tools-array flip busts the prefix KV-cache
- [#16180](https://github.com/deepseek-ai/deepseek-harness/discussions/16180) [Bug] 长会话图片超预算后 image/offload 静默卸载旧图，模型只看到元信息文本（dsh-opencode-go / deepseek-v4.1-flash）
- [#16098](https://github.com/deepseek-ai/deepseek-harness/discussions/16098) Bug: /compact 后 profile package.json 与 cordis.patch.yml 被 initProfile() 覆盖（附 gist 全量报告）
- [#16177](https://github.com/deepseek-ai/deepseek-harness/discussions/16177) [Bug] Windows 无控制台 danger-full-access 会话中普通子进程以 0xC0000142 失败（Windows Job runner 继承 stdin fd）
- [#16170](https://github.com/deepseek-ai/deepseek-harness/discussions/16170) [Bug] Timeline 进度条运行中一直 0%，任务全部完成才跳到 100%
- [#16159](https://github.com/deepseek-ai/deepseek-harness/discussions/16159) [Bug][Windows] 桌面版装在 workspace 目录内时，workspace-write 会话打完 Low 完整性标签后桌面版永久无法启动（0x80000003 / renderer launch-failed）
- [#16172](https://github.com/deepseek-ai/deepseek-harness/discussions/16172) [Bug] Windows: “Show file location” is disabled for Markdown folder links and uploaded-image previews
- [#16171](https://github.com/deepseek-ai/deepseek-harness/discussions/16171) [Bug][Windows] ClientModuleRegistry runs 200+ synchronous locatePkgJson() calls during host shutdown (blocking event loop ~600–755ms, contributing to 5s update stop-failed)
- [#15649](https://github.com/deepseek-ai/deepseek-harness/discussions/15649) [Bug][Safety] 0.3.0-rc.2 (Windows): PowerShell $home 只读变量赋值失败后继续执行 Remove-Item，误删用户主目录
- [#16175](https://github.com/deepseek-ai/deepseek-harness/discussions/16175) [Bug][macOS 27.3][Computer Use] 辅助功能授权仍引导“拖入列表”，但 macOS 27.3 已改为“系统与 App 保护覆盖”且不接受拖放
- [#14795](https://github.com/deepseek-ai/deepseek-harness/discussions/14795) [BUG] Reasoning-only responses are silently treated as completed turns (empty reply)
- [#15598](https://github.com/deepseek-ai/deepseek-harness/discussions/15598) [Bug] Forge shows "Status updates stopped" in subagent sessions even outside Git repositories
- [#16165](https://github.com/deepseek-ai/deepseek-harness/discussions/16165) [Bug][Windows][CUA] window-level typeText/paste/pressKey are no-ops in Notepad++ (Scintilla child)
- [#16164](https://github.com/deepseek-ai/deepseek-harness/discussions/16164) [Bug][Windows][CUA] getApp() hangs indefinitely for Explorer and UWP Notepad
- [#16163](https://github.com/deepseek-ai/deepseek-harness/discussions/16163) [Bug][Windows][CUA] scroll() reports dispatched but does not move Notepad++ (Scintilla) views
- [#16162](https://github.com/deepseek-ai/deepseek-harness/discussions/16162) [Bug] File tools don't expand "~" on execution hosts — writes land in a literal "~" directory (patch included)
- [#16161](https://github.com/deepseek-ai/deepseek-harness/discussions/16161) [Bug] 0.3.0-rc.2: MODEL_SWITCH_COMPACTION_FAILED 失败 turn 归还 claim + 重发堆积，后续 turn 依次重放旧提示，最新指令滞留 inbox 未送达
- [#16124](https://github.com/deepseek-ai/deepseek-harness/discussions/16124) Bug: llm-pi-ai replays assistants with zero usage, so max_tokens is clamped from a char estimate (~2.7x too high) and replies truncate at 32768
- [#16156](https://github.com/deepseek-ai/deepseek-harness/discussions/16156) [bug] 思考过程折叠功能没起作用
- [#16106](https://github.com/deepseek-ai/deepseek-harness/discussions/16106) [Bug] 0.3.0-rc.4：连续 12 步在 49-token 候选上压缩失败，跨轮次累计等待 234 秒 / Repeated pre-step compaction after shrink rejection
- [#5262](https://github.com/deepseek-ai/deepseek-harness/discussions/5262) [BUG] 会话结束后任务面板仍显示"进行中"的 todo：todos 投影只在下次 turn/start 清空，TodoPanel 缺会话活性信号
- [#15980](https://github.com/deepseek-ai/deepseek-harness/discussions/15980) [BUG] DSH Desktop renderer crashes repeatedly on Windows 10 (0.3.0-rc.1 / rc.2), no crash dump captured
- [#14605](https://github.com/deepseek-ai/deepseek-harness/discussions/14605) [Bug][0.2.3-alpha.3] ui-primitives Menu: dependency-less effect calls setExternalAnchor every render → React 19 error #185 during streaming turns
- [#10352](https://github.com/deepseek-ai/deepseek-harness/discussions/10352) [Bug Report] Linux 微信截图无法粘贴进 composer：剪贴板对 image/* 请求一律返回 BMP 字节（Arch + WeChat Linux AppImage）
- [#15187](https://github.com/deepseek-ai/deepseek-harness/discussions/15187) [bug]请求体在孤立 UTF-16 代理字符处静默截断，导致会话无法继续
- [#16127](https://github.com/deepseek-ai/deepseek-harness/discussions/16127) Bug: assistant text block after tool_use (from another provider) makes DeepSeek /anthropic reject every request with 400

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-21T03:36:47.745Z_