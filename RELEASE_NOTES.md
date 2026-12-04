# PhantasmBriefing release-1.0.0

打包日期：2026-11-15；提交发布：2026-12-04。来源：GitHub main，提交 `315fc8996ff7f55f93ba1e087955e0c74f35cff1`，开发阶段 `0.1.0`。

CurseForge 项目：[PhantasmBriefing](https://www.curseforge.com/minecraft/mc-mods/phantasmbriefing)。文件提交后仍需平台审核。

## 安装

- Minecraft Java Edition 1.20.1、Forge 47.4.10、Java 17。
- 将 `phantasmbriefing-release-1.0.0.jar` 放入实例的 `mods` 目录。更新时移走旧版 PhantasmBriefing JAR，避免重复加载。
- 多人游戏的客户端和服务器须同时安装本次版本。网络协议为 17，与主线旧协议 15、本地快照协议 16 不兼容。
- 模组提供任务、对话、NPC、旅者手册、钱包和交易框架；具体剧情内容由外置内容包提供。格式参考源码包中的 `examples/briefing_pack`。
- 内容包放在 `config/phantasmbriefing/briefing_pack`，管理员执行 `/pbriefing reload` 重载。V 键开始 NPC 对话，J 键打开任务日志，可在控制设置中改键。
- FTB Quests、Explorer's Compass 和 Lightman's Currency 均为可选联动，需要自行安装对应模组及其依赖。

## 构建源码

解压 `PhantasmBriefing-source-release-1.0.0.zip`，在项目根目录设置 `JAVA_HOME` 指向 JDK 17，执行：

```powershell
.\gradlew.bat clean build
```

Linux / macOS 使用 `sh ./gradlew clean build`。首次构建需联网下载 Gradle 和声明的依赖；产物位于 `build/libs/`。

源码包保留产品功能、最终资源、Gradle Wrapper、依赖声明、说明与许可证。自用编辑器、专用 HTTP 热加载与声音预览接口、内部测试资料及缓存不包含在本次交付中。

## 验证范围

- JDK 17 / Gradle 8.8 完整编译、资源处理和 JAR 重混淆打包通过。
- 游戏内交互、多人数值同步及整合包兼容性尚未完成全面验收。
- 现有源码含废弃 API 提示，当前构建使用 Gradle 8.8；不声明兼容 Gradle 9。
- 默认对话音频未内置，音效内容需配套客户端资源包。

源码采用 GPL-3.0-only；第三方资源保留原许可，详见源码和 JAR 中的第三方许可声明。

## English

First release package based on the main branch, commit `315fc8996ff7f55f93ba1e087955e0c74f35cff1`.
Requires Minecraft 1.20.1, Forge 47.4.10 and Java 17. Install the JAR in `mods` on both client and server, replacing the older mod JAR. Network protocol 17 requires matching versions.

Extract the source archive and run `gradlew.bat clean build` on Windows, or `sh ./gradlew clean build` on Linux/macOS with JDK 17. Dependencies are downloaded on the first build. Internal authoring tools and their dedicated HTTP reload / voice-preview interfaces are excluded.

Compilation and packaging are verified; comprehensive gameplay, multiplayer and modpack compatibility acceptance remain pending. See README.md for configuration and optional integrations.
