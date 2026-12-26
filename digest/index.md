# DSH Bug Watch — 2026-12-26

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 32

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#16414](https://github.com/deepseek-ai/deepseek-harness/discussions/16414) **[BUG]CUA 截图意见反馈：dsh0.3.0-rc.5 Windows 10 专业版 x64，build 19045 上 window.getScreenshot() 必定报 WINDOW_CHANGED**<br/>  分类：Q&A · 标签：— · 最近更新：2026-12-25

## 📝 仅报告 — 无人互动
- [#16602](https://github.com/deepseek-ai/deepseek-harness/discussions/16602) [Bug] 0.3.0-rc.4：image/offload 投影重复注册 → 官方 dsh-compaction-image-offload fiber failed；HMR 不重试 failed fiber，热改后 fatal load failure（host crash）
- [#16614](https://github.com/deepseek-ai/deepseek-harness/discussions/16614) [Bug] Token meter counts non-replayed reasoning: Chat compaction fires at ~18% context with Ollama/Gemma
- [#16510](https://github.com/deepseek-ai/deepseek-harness/discussions/16510) [Bug] installed PWA / cross-site top-level navigation gets 403 "forbidden" (Sec-Fetch-Site: cross-site)
- [#13524](https://github.com/deepseek-ai/deepseek-harness/discussions/13524) [Bug] Model-switch compaction asks the unavailable previous model for the summary and drops the user's input
- [#16415](https://github.com/deepseek-ai/deepseek-harness/discussions/16415) [Bug][Windows][桌面端] 应用内点更新后安装器已启动但 DSH 长时间不退出，必须手动结束进程才能装完（0.3.0-rc.4 → rc.5）
- [#16613](https://github.com/deepseek-ai/deepseek-harness/discussions/16613) [Bug][Windows][Desktop 0.3.0-rc.4 → 0.3.0-rc.5] 应用内更新后旧外壳未退出、安装器约 11 秒后静默退出且版本未更新
- [#16612](https://github.com/deepseek-ai/deepseek-harness/discussions/16612) [Bug][Desktop] 下载更新失败后点「重试更新」未刷新 feed，通道切版后持续 404
- [#16611](https://github.com/deepseek-ai/deepseek-harness/discussions/16611) [Bug] dsh web 0.3.0-rc.5: device-credentials journal rewritten on every browser request → sustained 100% CPU
- [#16580](https://github.com/deepseek-ai/deepseek-harness/discussions/16580) BUG: Web `/` skill menu does not list project skills from a non-local execution host
- [#16605](https://github.com/deepseek-ai/deepseek-harness/discussions/16605) [Bug] WSL：DSH 启动后自动恢复上次会话时，长时间停在“载入历史…”，期间其他操作也停在加载状态
- [#16601](https://github.com/deepseek-ai/deepseek-harness/discussions/16601) [Bug] 切换模型后会话进入 compaction 死锁：路由陈旧返回 404，换回原模型后 compact 仍失败并被内容安全拦截
- [#12160](https://github.com/deepseek-ai/deepseek-harness/discussions/12160) [Bug] WebUI shows「已停止/Task stopped」 for long-running headless turns (false positive)
- [#16599](https://github.com/deepseek-ai/deepseek-harness/discussions/16599) [Bug][Desktop] Host bootstrap 同步阻塞时 readyPromise 无截止时间（确定性复现 + watchdog 补丁）
- [#16300](https://github.com/deepseek-ai/deepseek-harness/discussions/16300) [Bug] Linux: dsh-subprocess-local children inherit Node's ignored SIGPIPE/SIGXFSZ, so early-closing pipelines print "Broken pipe"
- [#16590](https://github.com/deepseek-ai/deepseek-harness/discussions/16590) Bug: skill staging leaves an empty scripts/ dir, SKILL.md missing (ENOENT)
- [#16594](https://github.com/deepseek-ai/deepseek-harness/discussions/16594) [Bug] Mistranslated literals, false cognates, and inverted counts in Spanish (es) UI locales — fix available
- [#16593](https://github.com/deepseek-ai/deepseek-harness/discussions/16593) [Bug][Windows] dsh 自动生成的 cordis.patch.yml 将 DEEPSEEK_API_KEY 写成跨行 YAML 引号，导致所有对话运行失败
- [#16502](https://github.com/deepseek-ai/deepseek-harness/discussions/16502) [bug]：请求优化影响使用体验：/goal设计缺陷，会触发持续刷新的循环报错
- [#16586](https://github.com/deepseek-ai/deepseek-harness/discussions/16586) [Bug][Windows 0.4.0-alpha.1] Strict YAML frontmatter silently drops 51 skills; profile node_modules shadowing breaks plugin fibers (+fix经验)
- [#16585](https://github.com/deepseek-ai/deepseek-harness/discussions/16585) [Bug] Cannot quote previous messages while composing a /plan command — fix available
- [#16584](https://github.com/deepseek-ai/deepseek-harness/discussions/16584) [Bug][macOS 0.4.0-alpha.1] Bash 将普通 stderr 误报为文件沙箱拒绝，建议整条重试时未提示前序步骤可能已生效
- [#16581](https://github.com/deepseek-ai/deepseek-harness/discussions/16581) [Bug][macOS][Desktop 0.3.0-rc.4 → rc.5] 应用内更新反复失败：Host 优雅退出超时（exit 0 / signal null / shutdown acknowledged false）
- [#16579](https://github.com/deepseek-ai/deepseek-harness/discussions/16579) BUG: Windows DSH host + official POSIX SSH host: remote `AGENTS.md` is never auto-loaded (path-flavor mismatch)
- [#16577](https://github.com/deepseek-ai/deepseek-harness/discussions/16577) [Bug] Office Kit 在 macOS 上将 DOCX 导出为 PDF 后中文提取错序，短语搜索失败
- [#16532](https://github.com/deepseek-ai/deepseek-harness/discussions/16532) [Bug] 0.4.0-alpha.1: run_code slice(-2000) splits 🐳 into lone surrogate U+DC33 → every request fails 400 "lone leading surrogate in hex escape"
- [#15722](https://github.com/deepseek-ai/deepseek-harness/discussions/15722) [Bug] Empty provider tool-call id wedges the V4 session log (pi-ai adapter)
- [#16562](https://github.com/deepseek-ai/deepseek-harness/discussions/16562) [Bug] 任务实际已执行完毕，但任务面板仍显示「1 进行中 · 1 待处理」
- [#15750](https://github.com/deepseek-ai/deepseek-harness/discussions/15750) [Bug][Windows] 缺 glab 时「代码评审」页常驻「读取 gitlab.com 的列表失败：<乱码>」，且 GitLab provider 默认注册
- [#16363](https://github.com/deepseek-ai/deepseek-harness/discussions/16363) [Bug][macOS] Desktop host 每发一次 tool/call 就 +1.4GB native 内存（App-Specific Tag 14），13–15GB 后 EXC_BREAKPOINT 连崩 3 次（0.3.0-rc.4）
- [#16557](https://github.com/deepseek-ai/deepseek-harness/discussions/16557) [Bug][Windows][0.4.0-alpha.1] subagent:delegation 仍注册进全局层:同一会话连续/并发 spawn 报 already registered,persona section 跨 agent 静默堆叠(#1936 复现确认与根因补充)
- [#16555](https://github.com/deepseek-ai/deepseek-harness/discussions/16555) [Bug][macOS] DSH 的 Headless Chrome 运行期间，日常 Chrome 无法显示窗口，随后再次无响应

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-26T04:12:02.903Z_