# 下载安装

安装包发布在 [GitHub Releases](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases) 的附件中。[官网](https://zpcl.fun/#download)另设其它下载方式，在 GitHub 访问缓慢时使用；两处文件相同，请勿从来源不明的地址下载 APK。

按截图逐步操作的教程见[帮助文档](/help/)。

## 最新版本

| 项目 | 值 |
| --- | --- |
| 版本 | 1.5.9 |
| versionCode | `200112` |
| 上游基线 | Zalith Launcher 2 2.8.1 |
| 最低系统 | Android 8.0（`minSdk 26`） |
| 正式线包名 | `com.zpcl.launcher` |
| 许可 | GNU GPLv3 |

## 本版改动

1.5.9 为正式版。以下整理自 1.5.9 发布说明，完整说明见 [Release 页](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/tag/v1.5.9)。

- 修复 Minecraft 26.4 创建着色器管线时的崩溃：内置 LWJGL 3.4.1 的 `libshaderc.so` 缺少 SPIRV-Tools 符号。该库已换为完整版本，覆盖 `SPV.java` 所需的全部 55 个符号（含 `spvTargetEnvDescription`）。组件版本随之更新，下次启动自动重新解压并覆盖旧库，无需清除数据。
- 修复调低游戏分辨率后界面被异常放大的问题，自动缩放改为参考窗口尺寸。
- 修复游戏内鼠标与触控坐标偏移的问题。
- 渲染器列表补回 MobileGL（仅 arm64）。

::: warning 不要安装 1.5.7，或 12 月 6 日之前的 1.5.8
1.5.7 首次安装后启动即闪退，原因是组件清单缺失。1.5.8 的首批安装包误用开发线构建，缺少微软正版登录与主题设置。

两者均已由 1.5.9 取代，直接安装 1.5.9 即可，覆盖安装保留设置与实例。
:::

::: tip 正式线与开发线
上游分两条产线：开发线包名为 `com.zpcl.launcher.debug`，不配置微软登录的 Client ID，亦无内置主题；正式线包名为 `com.zpcl.launcher`，含微软正版登录与主题切换，对外发行使用单独工程。本页的安装包均属正式线。

「渲染器与 Vulkan 驱动从文件导入」属开发线功能，正式线至 1.5.9 尚未并入。正式版的下拉列表中若无该项，属正常现象。
:::

## 安装包与架构

近年发布的手机与平板多为 arm64，选择 `arm64-v8a` 即可。

1.5.9 未提供四合一包，只发布四个单架构附件。不确定架构时可先选 `arm64-v8a`，安装被系统拒绝后再换 `armeabi-v7a`；模拟器按位数选择 `x86` 或 `x86_64`。

| 附件 | 适用设备 | 体积 |
| --- | --- | --- |
| [arm64-v8a](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v1.5.9/ZPCL-Launcher-1.5.9-arm64-v8a.apk) | 绝大多数 Android 手机 / 平板 | 约 179 MB |
| [armeabi-v7a](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v1.5.9/ZPCL-Launcher-1.5.9-armeabi-v7a.apk) | 32 位 ARM 设备 | 约 166 MB |
| [x86](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v1.5.9/ZPCL-Launcher-1.5.9-x86.apk) | 32 位 x86 模拟器 | 约 155 MB |
| [x86_64](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/download/v1.5.9/ZPCL-Launcher-1.5.9-x86_64.apk) | 64 位 x86 模拟器 | 约 179 MB |

下载后可核对 SHA-256，校验值见 [v1.5.9 Release 页](https://github.com/zuanxu53-hub/ZPCL-Launcher/releases/tag/v1.5.9)。

上表直链指向 GitHub Releases。若该域名访问缓慢，可使用[官网](https://zpcl.fun/#download)的其它下载方式，文件与此处一致；架构选择可参照上表。

## 安装步骤

### 首次安装

1. 下载对应架构的 APK。系统会提示允许安装未知来源应用，允许后继续安装。
2. 首次启动进入 PCL 解压页，按提示完成初始化。
3. 进入「下载」版块选定游戏版本。如需模组，可在同一步勾选加载器，适用范围见[模组加载器](/loaders)。

### 覆盖升级

签名一致的新版本可直接覆盖安装。1.5.9 与 1.5.8 的包名、签名一致，属覆盖安装，设置与实例保留。

1.5.4 起正式线包名变更为 `com.zpcl.launcher`。从 1.5.3 或更早版本升级时，新旧版本为两个独立应用，旧数据不会自动迁移。升级前请先导出或备份整合包与实例。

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

