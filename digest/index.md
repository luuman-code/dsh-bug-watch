# DSH Bug Watch — 2026-12-19

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 30

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#14857](https://github.com/deepseek-ai/deepseek-harness/discussions/14857) **Bug: session becomes unopenable (and vanishes from the list) if session.v4.jsonl.zstd is a single Zstandard frame**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-18

## 📝 仅报告 — 无人互动
- [#16069](https://github.com/deepseek-ai/deepseek-harness/discussions/16069) [Bug] MODEL_SWITCH_COMPACTION_FAILED 每个 turn 重试压缩约 9 小时，消耗 15.5 亿 token，缺少熔断
- [#16066](https://github.com/deepseek-ai/deepseek-harness/discussions/16066) [Bug] Desktop top-up page: main-keyboard digits are ignored in the recharge amount field while Microsoft Pinyin is active
- [#15039](https://github.com/deepseek-ai/deepseek-harness/discussions/15039) [Bug] web_fetch-ingested external content can permanently brick a session — provider content-risk rejections have no classification, circuit breaker, or repair path
- [#16057](https://github.com/deepseek-ai/deepseek-harness/discussions/16057) Bug: v4 session logs contain two contiguous branches (duplicate seq range) and fail history load
- [#16047](https://github.com/deepseek-ai/deepseek-harness/discussions/16047) [Bug][0.3.0-rc.4][Windows] 第三方分组插件 dsh-session-groups@0.3.0 在「全部对话（显示已归档）」下与原生 overflow 按钮互相点击，侧栏持续重渲染/卡顿
- [#16055](https://github.com/deepseek-ai/deepseek-harness/discussions/16055) [Bug] Agent 未经授权禁用 Workspace 插件，导致多个会话中断且 DSH 无法启动工作区服务
- [#15694](https://github.com/deepseek-ai/deepseek-harness/discussions/15694) [Bug][Windows] CUA helper fails from pnpm global install: .NET assembly path hits 260-char MAX_PATH (NATIVE_IO)
- [#9712](https://github.com/deepseek-ai/deepseek-harness/discussions/9712) [Bug] pi-ai 用估算值把 max_tokens 填满窗口（固定 4096 余量），导致确定性超窗 400
- [#16043](https://github.com/deepseek-ai/deepseek-harness/discussions/16043) [Bug][Windows][0.3.0-rc.4] 自动更新 rc.1 → rc.4 后 profiles\desktop 被清空，首启变成全新用户（其余 .dsh 数据完好）
- [#15845](https://github.com/deepseek-ai/deepseek-harness/discussions/15845) [Bug] Restart makes sessions with explicit reasoningEffort unreadable; messages lost
- [#16008](https://github.com/deepseek-ai/deepseek-harness/discussions/16008) [Bug] 上游网关因请求体过大返回 403 时，DSH 误报“API 密钥无效”；失败后左下角上下文占用归零
- [#15515](https://github.com/deepseek-ai/deepseek-harness/discussions/15515) [Bug] 助手消息被上下文组装重放为“用户消息”
- [#16039](https://github.com/deepseek-ai/deepseek-harness/discussions/16039) [Bug] Built-in mobile web UI: settings overlay is position:absolute on narrow viewports; file preview shows "file resource service is unavailable"
- [#15750](https://github.com/deepseek-ai/deepseek-harness/discussions/15750) [Bug][Windows] 缺 glab 时「代码评审」页常驻「读取 gitlab.com 的列表失败：<乱码>」，且 GitLab provider 默认注册
- [#15966](https://github.com/deepseek-ai/deepseek-harness/discussions/15966) [Bug] DSH does not fetch latest OpenCode Go's DeepSeek Models
- [#15829](https://github.com/deepseek-ai/deepseek-harness/discussions/15829) [Bug][Desktop] 升级后打开 DSH 出现整机严重卡顿，疑似内存泄漏
- [#16034](https://github.com/deepseek-ai/deepseek-harness/discussions/16034) [bug] Ask-question card rebuilt from the session projection greys out Submit on the last question (channel=none deadlock)
- [#16032](https://github.com/deepseek-ai/deepseek-harness/discussions/16032) [Bug] macOS 0.3.0-rc.4: right-sidebar tab labels, + and × unclickable — tabStrip::after inherits -webkit-app-region: drag (Electron 44 / Chromium 152)
- [#14724](https://github.com/deepseek-ai/deepseek-harness/discussions/14724) [Bug] 自动授权审查固定发送 temperature，导致部分模型的工具调用失败
- [#16016](https://github.com/deepseek-ai/deepseek-harness/discussions/16016) [Bug] Windows: file links written as </D:/…> open an empty preview — POSIX-rooted drive paths treated as absolute
- [#15704](https://github.com/deepseek-ai/deepseek-harness/discussions/15704) [Bug][Web] 0.3.0-rc.2 首次启动的「预览版说明」仍显示 0.2（八种语言的 welcomeBody）
- [#13638](https://github.com/deepseek-ai/deepseek-harness/discussions/13638) [Bug] ask_user_question 自激循环：工具集中途丢失后，模型把「执行」降级成「提问」
- [#15994](https://github.com/deepseek-ai/deepseek-harness/discussions/15994) [Bug] Windows update install fails silently: NSIS cannot rename install dir (error 5), app stays on old version after update
- [#15729](https://github.com/deepseek-ai/deepseek-harness/discussions/15729) [Bug][Windows] 0.3.0-rc.2 更新失败的两个连环根因：PATH 中的 resources\runtime\cli\bin 被 VS Code 自动监听致 MoveFileExW 报 Error 5；及 ELECTRON_RUN_AS_NODE 子进程致静默更新 11s 后无提示退出
- [#13406](https://github.com/deepseek-ai/deepseek-harness/discussions/13406) [Bug] mcp-client stdio transport cannot launch a .cmd command on Windows (spawn EINVAL) — every call becomes "server is disconnected"
- [#16011](https://github.com/deepseek-ai/deepseek-harness/discussions/16011) [Bug] forge-gitlab: glab stdin bodies fail with "Unexpected end of document"; glab api rejects host:port
- [#16002](https://github.com/deepseek-ai/deepseek-harness/discussions/16002) [Bug] Stop-and-archive dialog overflows the viewport and hides its action buttons when a session has many scheduled tasks
- [#16001](https://github.com/deepseek-ai/deepseek-harness/discussions/16001) [Bug] forge-github panel broken on Windows: multi-line GraphQL query passed as gh argv (ERR_INVALID_ARG_VALUE)
- [#15998](https://github.com/deepseek-ai/deepseek-harness/discussions/15998) [Bug] `dsh-tool-goal`: `blockedAfterConsecutiveRounds` counts cumulative `roundsStarted`, not consecutive rounds; protection is lost after `resume`

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-19T03:34:42.638Z_