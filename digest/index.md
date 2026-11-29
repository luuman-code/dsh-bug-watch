# DSH Bug Watch — 2026-11-29

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 29

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
- [#14170](https://github.com/deepseek-ai/deepseek-harness/discussions/14170) **[Bug] 任务执行中拖拽会话跨工作区，导致孤儿会话并引发 sessionController 全局崩溃**<br/>  分类：Q&A · 标签：— · 最近更新：2026-11-28

## 📝 仅报告 — 无人互动
- [#14514](https://github.com/deepseek-ai/deepseek-harness/discussions/14514) [Bug] NO_PROXY loopback injection writes "[::1]", crashing Python httpx 0.28+ (breaks httpx-based MCP servers)
- [#14512](https://github.com/deepseek-ai/deepseek-harness/discussions/14512) [Bug] 长会话把 host 顶到 V8 堆上限后 SIGABRT（exit 134）
- [#14381](https://github.com/deepseek-ai/deepseek-harness/discussions/14381) [Bug] Reusing a blank Session keeps a replaced preset definition: the new conversation runs the previous tool surface
- [#14509](https://github.com/deepseek-ai/deepseek-harness/discussions/14509) [Bug] One manual stop can permanently brick a Session: a thinking-only interrupted assistant turn serializes to an empty-content message and the provider rejects every later request
- [#14506](https://github.com/deepseek-ai/deepseek-harness/discussions/14506) [Bug] A schedule bound to one Session goes permanently dark after a CONTENT_REFUSED turn, and its target cannot be rebound from another Session
- [#14504](https://github.com/deepseek-ai/deepseek-harness/discussions/14504) [Bug][IM] 斜杠指令在 IM 聊天中全部失效：dsh-im 的 parseCommand 未处理 normalize() 包裹的 <p> 节点
- [#13356](https://github.com/deepseek-ai/deepseek-harness/discussions/13356) Bug: terminal-bash sandbox-mode fence listener outlives the plugin
- [#11058](https://github.com/deepseek-ai/deepseek-harness/discussions/11058) [Bug Report]：超长会话无法分叉，且 fork 失败完全静默（V8 字符串上限 + 客户端吞错）
- [#14152](https://github.com/deepseek-ai/deepseek-harness/discussions/14152) [Bug] Desktop 主会话上滑离开底部后，持续输出仍带动阅读位置
- [#10099](https://github.com/deepseek-ai/deepseek-harness/discussions/10099) Bug: Loader inject has no optional/timeout degrade - a third-party bundle can permanently block core agent presets while dsh only logs a warning
- [#14501](https://github.com/deepseek-ai/deepseek-harness/discussions/14501) [Bug][HMR] Directory-to-link replacement retains realpath cache and fails with ENOENT lstat <profile>/vendor
- [#14496](https://github.com/deepseek-ai/deepseek-harness/discussions/14496) [Bug][Windows] 「在文件夹显示」打开的资源管理器窗口始终不可见，且每次调用泄漏一个 explorer -Embedding 进程
- [#14495](https://github.com/deepseek-ai/deepseek-harness/discussions/14495) [Bug][阻断性回归] npm 新版 v0.2.3-alpha.3 仍可复现：切换 worktree 后，同一 PTC 会话的 run_code 全部失败
- [#14489](https://github.com/deepseek-ai/deepseek-harness/discussions/14489) [Bug] google-vertex：API Key 模式仅配置全球域名时请求落到默认区域
- [#14488](https://github.com/deepseek-ai/deepseek-harness/discussions/14488) Bug report + patch: Win32 1175/32 lose errno identity (EIO) and ReplaceFileW has no retry
- [#14486](https://github.com/deepseek-ai/deepseek-harness/discussions/14486) [Bug] Stale `dsh-storage-domain@0.2.2-alpha.2` in a profile's node_modules silently disables the core storage-domain row, leaving Workspace/Session services pending
- [#14220](https://github.com/deepseek-ai/deepseek-harness/discussions/14220) [Bug] 助手回复会把下一轮用户消息和运行时上下文续写进正文
- [#13971](https://github.com/deepseek-ai/deepseek-harness/discussions/13971) [Bug] dsh_session_log 默认上限 8 MiB 不感知模型窗口：积压饱和后请求体永久超窗，压缩上下文也无法恢复
- [#14482](https://github.com/deepseek-ai/deepseek-harness/discussions/14482) [Bug] Missing attachment objects are misreported as "DeepSeek Messages transport failed" and retried 5×
- [#14480](https://github.com/deepseek-ai/deepseek-harness/discussions/14480) [Bug] 实时 append 拒绝旧版 plugin source：本轮以 UNKNOWN 失败，step/start 与 turn/end 未落盘
- [#6441](https://github.com/deepseek-ai/deepseek-harness/discussions/6441) [Bug][WSL2] dsh web freeze: sync reverse DNS in flock libc probe (missing excludeNetwork)
- [#11441](https://github.com/deepseek-ai/deepseek-harness/discussions/11441) [Bug] 20–90 s blackout after the first Web UI load: sync process.report.getReport() in the flock libc probe (0.2.1-rc.2, WSL2 + Clash DNS)
- [#14343](https://github.com/deepseek-ai/deepseek-harness/discussions/14343) [BUG] Web UI freezes completely when opening a long history conversation (renderer pegged at 100% CPU)
- [#12532](https://github.com/deepseek-ai/deepseek-harness/discussions/12532) [Bug] LocalSubprocessRuntime.spawn() 未透传 WindowsJobInternals / LinuxScopeInternals，导致 runner 启动 seam 在生产路径不可达
- [#11893](https://github.com/deepseek-ai/deepseek-harness/discussions/11893) [Bug] LocalSubprocessRuntime.spawn() drops the internals argument when calling launchWindowsJob/launchLinuxScope
- [#14459](https://github.com/deepseek-ai/deepseek-harness/discussions/14459) [Bug] Startup crash: profile package.json with UTF-8 BOM causes JSON.parse failure (Unexpected token '﻿')
- [#10482](https://github.com/deepseek-ai/deepseek-harness/discussions/10482) [Bug] 0.2.1-rc.2 Web GUI 输入框打字丢字（中英文均复现，与皮肤/插件无关）
- [#14471](https://github.com/deepseek-ai/deepseek-harness/discussions/14471) [Bug] 压缩后回复正文开头出现 "You are a helpful assistant."（instructions 兜底值泄漏）

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-11-29T05:03:32.067Z_