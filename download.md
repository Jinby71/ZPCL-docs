# 下载安装

安装包发布在 [GitHub Releases](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases) 的附件中。[官网](https://zpcl.fun/#download)另设其它下载方式，在 GitHub 访问缓慢时使用；两处文件相同，请勿从来源不明的地址下载 APK。

按截图逐步操作的教程见[帮助文档](/help/)。

## 最新版本

| 项目 | 值 |
| --- | --- |
| 版本 | 2.0 |
| versionCode | `200115` |
| 上游基线 | Zalith Launcher 2 2.8.1 |
| 最低系统 | Android 8.0（`minSdk 26`） |
| 正式线包名 | `com.zpcl.launcher` |
| 许可 | GNU GPLv3 |

## 本版改动

2.0 为 ZPCL Launcher 的最后一个版本。以下整理自 2.0 发布说明，完整说明见 [Release 页](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/tag/v2.0)。

- 修复 Minecraft 26.3 启动后游戏画面可能变为竖屏的问题。
- 版本选择页面新增「迁移到 ZPCL NEXT」入口，支持多选与全选迁移。
- 自动识别已安装的 ZPCL NEXT 并定位目标目录，按系统提示授权即可。
- 迁移保留原文件，遇到同名版本时另存副本，避免覆盖已有版本。

::: tip ZPCL Launcher 的最后一个版本
2.0 为 ZPCL Launcher 的最后一个版本，此后不再发布更新。项目后续由 [ZPCL NEXT](https://github.com/zuanxu53-hub/ZPCL-NEXT) 承接，目前尚未推出。其包名为 `com.zpcl.next`，与本页的安装包不相通，也不属于覆盖升级。

迁移步骤见[常见问题](/faq)的「如何迁移到 ZPCL NEXT」。
:::

::: warning 不要安装 1.5.7，或 12 月 6 日之前的 1.5.8
1.5.7 首次安装后启动即闪退，原因是组件清单缺失。1.5.8 的首批安装包误用开发线构建，缺少微软正版登录与主题设置。

两者均已由 2.0 取代，直接安装 2.0 即可，覆盖安装保留设置与实例。
:::

::: tip 正式线与开发线
上游分两条产线：开发线包名为 `com.zpcl.launcher.debug`，不配置微软登录的 Client ID，亦无内置主题；正式线包名为 `com.zpcl.launcher`，含微软正版登录与主题切换，对外发行使用单独工程。本页的安装包均属正式线。

「渲染器与 Vulkan 驱动从文件导入」属开发线功能，正式版至 2.0 未包含。正式版的下拉列表中若无该项，属正常现象。
:::

## 安装包与架构

近年发布的手机与平板多为 arm64，选择 `arm64-v8a` 即可。

2.0 提供四个单架构附件与一个通用包（`all`）。架构确定时选择对应的单架构包，体积较小；不确定时选择 `all`。32 位 x86 设备没有内置的 Java 25 运行环境，通用包同样受此限制。

| 附件 | 适用设备 | 体积 |
| --- | --- | --- |
| [arm64-v8a](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v2.0/ZPCL-Launcher-2.0-arm64-v8a.apk) | 绝大多数 Android 手机 / 平板 | 约 180 MB |
| [armeabi-v7a](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v2.0/ZPCL-Launcher-2.0-armeabi-v7a.apk) | 32 位 ARM 设备 | 约 166 MB |
| [x86](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v2.0/ZPCL-Launcher-2.0-x86.apk) | 32 位 x86 模拟器 | 约 155 MB |
| [x86_64](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v2.0/ZPCL-Launcher-2.0-x86_64.apk) | 64 位 x86 模拟器 | 约 179 MB |
| [all](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v2.0/ZPCL-Launcher-2.0-all.apk) | 架构不确定时使用（含全部架构） | 约 345 MB |

下载后可核对 SHA-256，校验值见 [v2.0 Release 页](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/tag/v2.0)。

上表直链指向 GitHub Releases。若该域名访问缓慢，可使用[官网](https://zpcl.fun/#download)的其它下载方式，文件与此处一致；架构选择可参照上表。

## 安装步骤

### 首次安装

1. 下载对应架构的 APK。系统会提示允许安装未知来源应用，允许后继续安装。
2. 首次启动进入 PCL 解压页，按提示完成初始化。
3. 进入「下载」版块选定游戏版本。如需模组，可在同一步勾选加载器，适用范围见[模组加载器](/loaders)。

### 覆盖升级

签名一致的新版本可直接覆盖安装。2.0 可覆盖安装 1.5.9 正式版，包名与签名一致，设置与实例保留。

1.5.4 起正式线包名变更为 `com.zpcl.launcher`。从 1.5.3 或更早版本升级时，新旧版本为两个独立应用，旧数据不会自动迁移。升级前请先导出或备份整合包与实例。

### 迁移至 ZPCL NEXT

ZPCL NEXT 是 ZPCL Launcher 的后续项目，包名 `com.zpcl.next`，目前尚未推出。安装 ZPCL NEXT 不会覆盖 ZPCL Launcher，两者并存。

ZPCL NEXT 推出后，可在 2.0 的版本选择页面点击「迁移到 ZPCL NEXT」，多选或全选需要迁移的版本。操作步骤与注意事项见[常见问题](/faq)的「如何迁移到 ZPCL NEXT」。

::: warning 签名不同时无法覆盖安装
自行从源码构建的 APK 使用你自己的 keystore，与发行包签名不一致，覆盖安装会被系统拒绝，并提示「应用未安装」。

此情况需先卸载旧版。卸载会清除应用数据，操作前请备份实例、存档与账号信息。
:::

## 问题反馈

启动器相关问题请提交至 [ZPCL Launcher Issues](https://github.com/zuanxu53-hub/ZPCL-Launcher/issues)，不要提交至上游仓库。反馈时请附以下信息：

- 版本号，位于「PCL 界面 → 更多 → 关于与鸣谢」
- 设备型号与 Android 版本
- 复现步骤
- 去除账号信息后的日志

文档站与启动器各自的反馈渠道见[关于与联系](/about)，文档 QQ 讨论群的信息亦在该页。

本站文档如有错误或过时内容，可使用页面底部的「在 GitHub 上编辑此页」修改，无需另行提交 Issue。

