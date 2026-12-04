# Changelog / 版本变更

## release-1.0.0 — 2026-12-04（2026-11-15 打包 / packaged）

### 中文

- 首次提交 CurseForge；项目采用新像素图标，许可证统一标记为 GPL-3.0-only，第三方材料保留原许可声明。
- 首个正式版打包，以 main 的 315fc8996ff7f55f93ba1e087955e0c74f35cff1 为来源；开发阶段保持 0.1.0。
- 包含主线任务、对话、NPC、旅者手册及阅读目标、钱包与交易功能。
- 交付模组 JAR 与完整可构建源码，保留 Gradle Wrapper、使用说明和第三方许可。
- 按交付范围移除自用网页编辑器、编辑器专用 HTTP 热加载和声音预览接口；保留游戏内内容重载命令。
- 网络协议为 17；客户端和服务端须同时更新，不能与协议 15、16 混用。
- 全面游戏内与多人联机验收尚未完成。

### English

- First CurseForge submission; updated project branding and consistent GPL-3.0-only identification, retaining third-party license notices.
- First release package, based on main commit 315fc8996ff7f55f93ba1e087955e0c74f35cff1; the source development stage remains 0.1.0.
- Includes main-branch quests, dialogues, NPCs, traveler manuals and reading objectives, wallets and trading.
- Ships the mod JAR and complete buildable sources with the Gradle Wrapper, documentation and licenses.
- Excludes internal authoring tools and their HTTP reload / voice-preview interfaces. In-game reload commands remain available.
- Network protocol is 17; update both clients and servers. Protocols 15 and 16 are incompatible.
- Comprehensive gameplay and multiplayer acceptance remains pending.

## alpha-0.1.0+build.1 — 2026-10-07

### 中文

- 按用户要求纳入 Phantasm Maker 单文件网页编辑器与中英使用说明，支持任务、旅者手册、对话、NPC 和经济内容编辑；内部测试脚本与历史副本仍不交付。
- 重新整理完整源码交付，保留模组功能、资源、外置内容示例、Gradle Wrapper 和许可证；移除共享范围中的自用检查与内部文档。
- 清理没有调用入口的旧教程界面及网络包，保留任务日志中的旅者手册和阅读目标实现，修复旧源码的编译阻塞。
- 纳入本地已有的任务追踪显示、物品交付动作、NPC 生成落点与客户端网络处理更新。
- 网络协议更新至 `15`，与已有任务追踪和日志数据结构变化匹配。升级时客户端和服务器需同时更新。
- 独立源码副本的编译与打包验证不依赖内部辅助工具；尚未完成全面游戏内与联机验收。

### English

- Included the Phantasm Maker single-file web editor and bilingual usage guide at the user's request, covering quests, traveler manuals, dialogues, NPCs, and economy content. Internal test scripts and historical copies remain excluded.
- Reorganized the complete source distribution, retaining mod functionality, resources, external content examples, the Gradle Wrapper, and licenses. Internal checks and collaboration documents are excluded.
- Removed unreachable legacy tutorial screens and packets while retaining the journal's traveler manual and reading objectives, resolving the old compilation blockers.
- Included existing local updates to quest tracking, item-delivery actions, NPC spawn placement, and client-side packet handling.
- Bumped the network protocol to `15` to match the changed quest-tracking and journal payloads. Update clients and servers together.
- Compilation and packaging of the standalone source copy do not depend on internal helper tools. Comprehensive gameplay and multiplayer validation remains pending.
