# DSH Bug Watch — 2026-12-18

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 43

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
_（无）_

## 📝 仅报告 — 无人互动
- [#15883](https://github.com/deepseek-ai/deepseek-harness/discussions/15883) [BUG]session log writer produces multi-line first frame that its own validator rejects — sessions silently filtered from workspace
- [#15183](https://github.com/deepseek-ai/deepseek-harness/discussions/15183) [Bug][0.2.3-alpha.4] vendor/http 的 file:/data: handler 大小写敏感比较 method，http.get() 读本地文件恒 405，im_send_file 在所有 IM adapter 上失败
- [#15063](https://github.com/deepseek-ai/deepseek-harness/discussions/15063) [bug]设置 → 模型（llm-pi-ai）在存在高层 patch 时完全无法保存，且错误信息不给任何出路
- [#15961](https://github.com/deepseek-ai/deepseek-harness/discussions/15961) [Bug][Windows] 代码评审列表读取失败：缺 gh/glab 时显示 execa 换行错误与 GBK 乱码（0.3.0-rc.3）
- [#13638](https://github.com/deepseek-ai/deepseek-harness/discussions/13638) [Bug] ask_user_question 自激循环：工具集中途丢失后，模型把「执行」降级成「提问」
- [#15982](https://github.com/deepseek-ai/deepseek-harness/discussions/15982) [Bug] pi-ai openai-responses 把含非 ASCII 字符的 sessionId 原样写进 HTTP 头，请求构造阶段直接抛 ByteString（PI_AI_ERROR）
- [#15951](https://github.com/deepseek-ai/deepseek-harness/discussions/15951) [Bug] One unreadable session journal makes all session content search fail (0.3.0-rc.3)
- [#15980](https://github.com/deepseek-ai/deepseek-harness/discussions/15980) [BUG] DSH Desktop renderer crashes repeatedly on Windows 10 (0.3.0-rc.1 / rc.2), no crash dump captured
- [#14514](https://github.com/deepseek-ai/deepseek-harness/discussions/14514) [Bug] NO_PROXY loopback injection writes "[::1]", crashing Python httpx 0.28+ (breaks httpx-based MCP servers)
- [#15866](https://github.com/deepseek-ai/deepseek-harness/discussions/15866) [Bug][Windows] workspace-write 沙箱从实现根上就是坏的：拿“每条命令前改写目标目录 DACL+SACL”当硬前置，默认目录必死 Win32 5，失败后还引导逐条 danger-full-access 让用户点审批点到手抽筋
- [#15968](https://github.com/deepseek-ai/deepseek-harness/discussions/15968) [Bug] JSON storage readers don't strip UTF-8 BOM - a 3-byte encoding marker breaks workspace loading entirely
- [#15966](https://github.com/deepseek-ai/deepseek-harness/discussions/15966) [Bug] DSH does not fetch latest OpenCode Go's DeepSeek Models
- [#11608](https://github.com/deepseek-ai/deepseek-harness/discussions/11608) [Bug] Eager projection-cache load dominates `dsh web` startup: 969 records / 209 MB → 5.3 s of validation (26%)
- [#12275](https://github.com/deepseek-ai/deepseek-harness/discussions/12275) [Bug] Microsoft Store 版 PowerShell 7 无法出现在终端 shell 菜单（App Execution Alias 的 `stat()` 抛 `EACCES`）
- [#15962](https://github.com/deepseek-ai/deepseek-harness/discussions/15962) [Bug] DeepSeek 1214 在 DSH 中出现异常频繁的上下文压缩，单次任务压缩 243 次，耗时占比 72.9%，伴随指令漂移及执行停滞
- [#15959](https://github.com/deepseek-ai/deepseek-harness/discussions/15959) [Bug] Windows 桌面端 0.3.0-rc.3：启动期 fetch failed / connect ETIMEDOUT 127.0.0.1，一次回环连接超时即致命（宿主仍在监听，可重开恢复）
- [#15954](https://github.com/deepseek-ai/deepseek-harness/discussions/15954) [Bug] Desktop Host exits with code 1 on uncaught undici Parser.finish AssertionError
- [#15944](https://github.com/deepseek-ai/deepseek-harness/discussions/15944) [Bug] 0.3.0-rc.2: resumed session with images fails every turn — 400 invalid escape at image_url.url on opencode-go
- [#15858](https://github.com/deepseek-ai/deepseek-harness/discussions/15858) [BUG] [0.3.0 rc3] DSH桌面端触摸键盘弹出后输入框不跟随上移
- [#15943](https://github.com/deepseek-ai/deepseek-harness/discussions/15943) [Bug][MCP] Unchanged tools return UNKNOWN_TOOL in the current step after tools/list_changed (0.3.0-rc.3)
- [#15937](https://github.com/deepseek-ai/deepseek-harness/discussions/15937) [Bug] Linux dsh web freezes on load / after selecting a workspace, when bound to a LAN IPv4 address
- [#15936](https://github.com/deepseek-ai/deepseek-harness/discussions/15936) [Bug][Desktop][Windows] Renderer crashes when CUA UIA invokes ExpandCollapse.Expand on collapsed workspace TreeItem (v0.3.0-rc.3)
- [#15934](https://github.com/deepseek-ai/deepseek-harness/discussions/15934) [Bug] Windows 125% 缩放下左侧栏被窗口左缘裁切（重启后恢复，过一段时间复发）
- [#15865](https://github.com/deepseek-ai/deepseek-harness/discussions/15865) [BUG] CUA 在安装了 AMD 显卡驱动的 Windows 系统截图失败，错误码 0xC000000D
- [#13427](https://github.com/deepseek-ai/deepseek-harness/discussions/13427) [Bug][0.2.2-rc.1] ask_user_question cannot pass `detail`, so a long question is clamped to 3 lines
- [#9314](https://github.com/deepseek-ai/deepseek-harness/discussions/9314) [BUG] Workspace-write provisioning leaves a persistent Low integrity label on the workspace root — executables built in the workspace run at Low IL and fail all writes outside the sandbox
- [#15917](https://github.com/deepseek-ai/deepseek-harness/discussions/15917) [Bug] Desktop update fails: dsh-hmr watcher teardown blocks host shutdown (node_modules not ignored for out-of-profile roots)
- [#15915](https://github.com/deepseek-ai/deepseek-harness/discussions/15915) [Bug] DeepSeek Harness 长会话反复空调用，单轮打印 2,034 次，另有逐行读取后转入空打印的记录
- [#15910](https://github.com/deepseek-ai/deepseek-harness/discussions/15910) [Bug][macOS][Desktop 0.3.0-rc.3] 窗口进程失灵，窗口无法拖动
- [#15784](https://github.com/deepseek-ai/deepseek-harness/discussions/15784) [Bug] Windows Desktop: desktop host exits 0xFFFF7003 (Crashpad "not connected") during long sessions — no minidump, seen on 0.2.2-rc.5 and 0.3.0-rc.2
- [#15909](https://github.com/deepseek-ai/deepseek-harness/discussions/15909) [Bug] Windows Desktop 0.2.2-rc.5 / 0.3.0-rc.2: 10 crashes — 5 host (4×0xFFFF7003, 1×0xC0000005) + 5 renderer crashed, no minidump
- [#15781](https://github.com/deepseek-ai/deepseek-harness/discussions/15781) [Bug][Windows][0.3.0-rc.2] workspace-write denies all file writes when the workspace path crosses a junction / volume mount point
- [#7877](https://github.com/deepseek-ai/deepseek-harness/discussions/7877) [Bug][Windows] MSYS2/Git Bash 无法在 ACL 沙箱下运行：couldn't create signal pipe, Win32 error 5（cmd/pwsh 同沙箱正常）
- [#15750](https://github.com/deepseek-ai/deepseek-harness/discussions/15750) [Bug][Windows] 缺 glab 时「代码评审」页常驻「读取 gitlab.com 的列表失败：<乱码>」，且 GitLab provider 默认注册
- [#6714](https://github.com/deepseek-ai/deepseek-harness/discussions/6714) [Bug][Windows] Confined grandchildren with piped stdio fail with `EACCES` and raise a desktop `0xC0000142` hard-error dialog
- [#15802](https://github.com/deepseek-ai/deepseek-harness/discussions/15802) [Bug] Windows: workspace-changes git probe leaves an idle subprocess runner alive; session stuck running, Stop has no effect
- [#15756](https://github.com/deepseek-ai/deepseek-harness/discussions/15756) [Bug] 0.3.0-rc.2 Windows 桌面版：创建任意工作区后桌面窗口的全部 API 请求失败（Failed to fetch），必须重启应用
- [#15892](https://github.com/deepseek-ai/deepseek-harness/discussions/15892) [Bug] DeepSeek Harness + deepseek-flash 在返回最终 JSON 前反复调用 pwsh，单轮连续 2,034 次无效打印
- [#15899](https://github.com/deepseek-ai/deepseek-harness/discussions/15899) [Bug][Desktop/Windows] Auto-update always fails: NSIS installer's dsh-7za extraction aborts with "7-Zip exit code 5", empty output — reproducible manual extraction exits 0
- [#15897](https://github.com/deepseek-ai/deepseek-harness/discussions/15897) [Bug] DeepSeek Harness + deepseek-flash 在返回最终 JSON 前反复调用 pwsh，单轮连续 2,034 次无效打印
- [#15857](https://github.com/deepseek-ai/deepseek-harness/discussions/15857) [Bug] Subagent runaway loop: no per-turn step/token budget + interrupt_agent disabled by default (1.1B tokens consumed)
- [#6552](https://github.com/deepseek-ai/deepseek-harness/discussions/6552) [Bug] 安卓语音输入：输入法组字里带换行时，输入框只落地一部分文本（首段整段丢失）
- [#6550](https://github.com/deepseek-ai/deepseek-harness/discussions/6550) [Bug] 安卓语音输入：输入法组字里带换行时，输入框只落地一部分文本（首段整段丢失）

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-18T03:39:27.056Z_