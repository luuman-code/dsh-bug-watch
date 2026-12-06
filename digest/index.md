# DSH Bug Watch — 2026-12-06

**目标仓库**: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/discussions)
**本次扫描 Bug 类讨论数**: 20

## 🏛️ 官方参与 — committer 互动（采纳答案 / 评论 / 合并 PR）
_（无）_

## 👥 社区参与 — 已采纳答案，作者非 committer
_（无）_

## 📝 仅报告 — 无人互动
- [#15005](https://github.com/deepseek-ai/deepseek-harness/discussions/15005) [Bug] A message injected without `role`/`id` is persisted, then every turn fails with 422 "missing field `role`" — and the session may not reopen
- [#15000](https://github.com/deepseek-ai/deepseek-harness/discussions/15000) [Bug] 我编辑等待发送的消息的时候，ai轮次结束了，然后直接把等待发送的消息发出去了，我的编辑也没生效
- [#14991](https://github.com/deepseek-ai/deepseek-harness/discussions/14991) [Bug] 装/换一个无关插件时，内容未变的提供商插件也被热重载换下，在途模型请求报 NO_ADAPTER、本轮直接失败
- [#14989](https://github.com/deepseek-ai/deepseek-harness/discussions/14989) [Bug] agent.followup() can be silently dropped when the agent is running — the message exists only in agent/inbox/spliced, never as a user/message
- [#14975](https://github.com/deepseek-ai/deepseek-harness/discussions/14975) [Bug] Agent Teams: deleting a provider kills sessions whose teammate is pinned to that provider (no re-route)
- [#14973](https://github.com/deepseek-ai/deepseek-harness/discussions/14973) [Bug] 单条消息使用退役的 source.kind: "plugin" 会让宿主整进程 exit 1，且错误信息不含事件定位
- [#14885](https://github.com/deepseek-ai/deepseek-harness/discussions/14885) [Bug] 段落内出现两个 $ 时被当作行内公式解析，货币金额从渲染结果中消失
- [#13257](https://github.com/deepseek-ai/deepseek-harness/discussions/13257) [Bug] workflow agent() does not consult the subagent model-selection policy
- [#14968](https://github.com/deepseek-ai/deepseek-harness/discussions/14968) [BUG]桌面端正文文字发虚（Windows + NVIDIA）：加 --disable-gpu-compositing 才能恢复清晰
- [#14963](https://github.com/deepseek-ai/deepseek-harness/discussions/14963) [Bug] 安装时选了自定义安装位置，自动更新会在默认目录再装一套：两套并存、版本分裂、插件被误判「异常」
- [#14959](https://github.com/deepseek-ai/deepseek-harness/discussions/14959) [Bug] 第三方插件加载抛错会让 Host 直接退出，并进入崩溃重启循环；恢复流程会备份整个 profile patch
- [#14958](https://github.com/deepseek-ai/deepseek-harness/discussions/14958) [Bug] Windows 沙箱：私有临时目录被删除后，整个会话的受限执行会永久失效（附根因与可用补丁）
- [#14956](https://github.com/deepseek-ai/deepseek-harness/discussions/14956) [Bug] Windows 桌面版 0.2.2-rc.5 启动即崩：napi_throw fatal error（host exited with 134），重启后自愈
- [#14922](https://github.com/deepseek-ai/deepseek-harness/discussions/14922) [Bug] compaction-basic：混合 provider 实测与启发式估价，导致压不到阈值以下并每步反复压缩
- [#14948](https://github.com/deepseek-ai/deepseek-harness/discussions/14948) [Bug][Desktop 0.2.2-rc.5] macOS 文件预览「用 VS Code 打开」无反应
- [#14370](https://github.com/deepseek-ai/deepseek-harness/discussions/14370) [Bug][macOS][Computer Use] Native helper fails to compile on Xcode 26.3 / Swift 6.2.4 (SendingRisksDataRace in AXWorker.swift) — provider never activates
- [#13406](https://github.com/deepseek-ai/deepseek-harness/discussions/13406) [Bug] mcp-client stdio transport cannot launch a .cmd command on Windows (spawn EINVAL) — every call becomes "server is disconnected"
- [#14923](https://github.com/deepseek-ai/deepseek-harness/discussions/14923) [Bug] token-meter：未计量的 surface replace 按 0 增量折叠，上下文水位永久虚高
- [#14019](https://github.com/deepseek-ai/deepseek-harness/discussions/14019) [Bug] dsh-desktop 0.2.2-rc.5 crashes on startup with uncaught ECONNRESET from internal fetch; stale processes after quit make it recurrent (Windows)
- [#8409](https://github.com/deepseek-ai/deepseek-harness/discussions/8409) [Bug][Windows] Windows ACL 沙箱（workspace-write）三个授权缺陷：受保护 DACL 子目录永不获授权 / desktop 根授权缓存不复核不自愈 / 标准用户+非系统盘 grantWrite 失败（Win32 5）

## 📋 官方名单配置
_当前 logins_: `chinesezjc, creatixchu, geeeekexplorer, imccyu, j-xiang, kermanx, kingwl, leggasai, lsdsjy, pku-xht, shigma, tianyicui, turtle1999, yifandingd, yifffan, zdaxie`
_当前 orgs_: `deepseek-ai`
_编辑 `maintainers.json` 或新建 `maintainers.local.json` 后提交触发新一轮扫描即可生效。_

_Last updated: 2026-12-06T05:19:59.306Z_