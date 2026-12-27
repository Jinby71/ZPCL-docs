# 插件开发指南

本页说明插件从创建工程到打包发布的完整流程。

字段级参考见[插件 API](/dev/plugin_api)，其中列出积木、动作、皮肤、页面与数据通道的字段。协议与行为契约的原始说明见官方仓库的 [docs/PLUGIN_GUIDE.md](https://github.com/zuanxu53-hub/ZPCL-Launcher/blob/main/docs/PLUGIN_GUIDE.md)。

## 环境要求

| 项 | 要求 | 说明 |
| --- | --- | --- |
| 构建工具 | Android Studio 与 JDK 17 | AGP 8.x 即可 |
| `minSdk` | 建议 26 | 启动器本身要求 Android 8.0 及以上。低于该值仍可安装，但无需为兼容旧系统降低该值 |
| `targetSdk` | 34 | 系统要求 |
| 产物 | APK（`assembleDebug` 或 `assembleRelease`） | 不得使用 AAB 或 split-by-abi。启动器直接读取 APK 内的 `assets/zplugin/`，分包后无法读取 |
| 签名 | 任意签名 | 启动器扫描的是已安装的应用 |

插件是普通的 Android 应用。安装后，启动器发现 APK 内含 `assets/zplugin/plugin.json`，即按插件处理。

## 工程骨架

```text
MyPlugin/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/zplugin/        协议入口，必须含 plugin.json
│       │   ├── plugin.json
│       │   ├── ui.json            皮肤插件需要
│       │   ├── pages.json         需要新增页面时提供
│       │   ├── files/             资源包插件覆盖的文件
│       │   └── res/               皮肤素材，会复制到插件目录的 res/
│       └── java/...               需要数据通道或自带界面时编写
└── settings.gradle.kts
```

`app/build.gradle.kts` 的关键配置：

```kotlin
android {
    namespace = "com.example.myplugin"
    compileSdk = 34
    defaultConfig {
        // 包名即插件 id，也是 Provider authorities 的前缀
        applicationId = "com.example.myplugin"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }
    // 渲染器与驱动插件必须开启：库需解压到 nativeLibraryDir，启动器从该目录加载
    packaging { jniLibs { useLegacyPackaging = true } }
}
```

仅制作皮肤或页面时不需要任何依赖，也可以不编写代码，参见模板 A。

## 模板 A：纯皮肤插件

`AndroidManifest.xml`，不需要 Activity：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:label="我的皮肤" />
</manifest>
```

`assets/zplugin/plugin.json`：

```json
{ "name": "我的皮肤", "version": "1.0.0", "author": "you", "target": "launcher", "ui": "my-theme" }
```

`assets/zplugin/ui.json`，最简写法：

```json
{ "id": "my-theme", "name": "我的皮肤", "renderer": "glass",
  "corner": 10, "buttonCorner": 18,
  "glass": { "blur": 8, "refraction": 18, "haze": 0.08 } }
```

安装后在插件列表中启用，界面立即应用该皮肤。皮肤素材置于 `assets/zplugin/res/`，安装时原样复制到插件目录的 `res/`。

## 模板 B：页面与数据

### 清单

```xml
<application android:label="我的插件">
    <provider
        android:name=".PluginProvider"
        android:authorities="com.example.myplugin.pclplugin"
        android:exported="true" />   <!-- 必须设置，启动器为另一个应用 -->
</application>
```

`authorities` 的格式固定为 `<包名>.pclplugin`。

### Provider

```kotlin
class PluginProvider : ContentProvider() {
    override fun onCreate() = true

    override fun call(method: String, arg: String?, extras: Bundle?): Bundle {
        val result = runCatching { handle(method, arg.orEmpty()) }
        return Bundle().apply {
            result.onSuccess { putString("json", it) }
                  .onFailure { putString("error", it.message ?: "插件处理失败") }
        }
    }

    private fun handle(method: String, arg: String): String = when (method) {
        "listVersions" -> """{"items":[
            {"id":"1.21.1","title":"1.21.1","subtitle":"Fabric 0.16.9","group":"正式版","latest":true},
            {"id":"1.20.1","title":"1.20.1","subtitle":"Forge","group":"正式版"}
        ]}"""
        "sources" -> {
            // arg 为两行：版本 id 与选项值
            val lines = arg.lines()
            val version = lines.getOrNull(0).orEmpty()
            val option = lines.getOrNull(1).orEmpty()
            """{"items":[{"title":"GitHub","url":"https://example.com/$version/$option.jar"}]}"""
        }
        "saveSettings" -> """{"message":"已保存"}"""
        else -> error("未知方法：$method")
    }

    override fun query(uri: Uri, p: Array<String>?, s: String?, a: Array<String>?, o: String?) = null
    override fun getType(uri: Uri) = null
    override fun insert(uri: Uri, values: ContentValues?) = null
    override fun delete(uri: Uri, s: String?, a: Array<String>?) = 0
    override fun update(uri: Uri, v: ContentValues?, s: String?, a: Array<String>?) = 0
}
```

契约要点：

- 成功时将结果写入 `json` 字符串，失败时写入 `error`，错误文案原样展示。
- 同一方法可能被多次调用，列表会重新拉取，不得假设仅调用一次。
- `call()` 在启动器的后台线程执行，不得执行长时间阻塞操作。超过 10 秒视为失败。

### pages.json

```json
{
  "pages": [{
    "id": "my-page", "title": "我的页面",
    "blocks": [
      { "type": "text", "text": "下面是版本列表：" },
      { "type": "version_collection",
        "title": "可用版本",
        "method": "listVersions",
        "detail_method": "sources",
        "groups": ["正式版", "快照"],
        "options": [{ "value": "github", "label": "GitHub" }] }
    ]
  }],
  "entries": [{ "section": "download", "label": "我的入口", "page": "my-page", "position": "top" }]
}
```

安装完成后，入口位于下载版块的左栏。

## 模板 C：自带界面

插件本身是一个完整应用，启动器仅提供入口，包括首页入口与插件列表中的「打开」。点击时通过 `getLaunchIntentForPackage(包名)` 启动。

```json
{ "name": "联机大厅", "version": "1.0.0", "entry": true, "label": "联机大厅", "target": "launcher" }
```

此类插件不需要 `pages.json`、`ui.json` 或 `files/`，按常规方式编写 Activity 即可。

## 模板 D：渲染器与驱动插件

此类插件不使用 `assets/zplugin/`，通过 APK 的 `meta-data` 声明。

### 渲染器插件

```xml
<application android:label="我的渲染器">
    <meta-data android:name="zalithRendererPlugin" android:value="true" />
    <meta-data android:name="renderer" android:value="opengles3:libmygl.so:libmygl.so" />
    <meta-data android:name="des" android:value="我的渲染器" />
    <meta-data android:name="pojavEnv" android:value="LIBGL_ES=3:DLOPEN=libshim.so" />
    <meta-data android:name="minMCVer" android:value="1.20" />
    <meta-data android:name="maxMCVer" android:value="26.3" />
</application>
```

- `renderer` 的格式为 `渲染器ID:GL库名:EGL库名`
- `pojavEnv` 以 `:` 分隔多个 `KEY=VALUE`。`DLOPEN=<库名>` 指定的库在启动时逐个加载
- 库文件置于 `app/src/main/jniLibs/<abi>/`，并须设置 `useLegacyPackaging = true`。启动器从 `nativeLibraryDir` 按绝对路径加载，未解压时无法找到
- 较早的 FCL 插件使用 `fclPlugin=true` 亦可识别

### Vulkan 驱动插件

```xml
<meta-data android:name="fclPlugin" android:value="true" />
<meta-data android:name="driver" android:value="Turnip 24.1" />
```

`jniLibs/<abi>/` 中需包含 `libvulkan_freedreno.so` 与 `liblinkerhook.so`。后者可从启动器 APK 的 `lib/<abi>/` 中获取；原生层在加载驱动前于该目录的命名空间中加载它。该方式仅在 arm64 上生效。

### 不使用 APK 的情形

开发线自 1.5.7 起可在启动器中直接导入文件（正式版至 2.0 未包含）：

- 渲染器：`.so` 文件、包含 `.so` 的 zip 压缩包或目录，落盘至 `files/local_renderers/`
- 驱动：AdrenoTools ZIP，含 `meta.json` 与 `libvulkan_freedreno.so`，落盘至 `files/vulkan_drivers/`，启动器自动补入 `liblinkerhook.so`

该方式适用于自行调试。对外分发时，打包为 APK 更为稳定。

## 打包、安装与升级

```bash
# 输出 app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

也可在插件页选择「安装本地 APK」，交由系统安装器处理。

- 安装后回到启动器。启动器冷启动时扫描已安装应用，插件自动出现。
- 升级：递增 `versionCode` 后覆盖安装。启动器重新解包 `assets/`，皮肤素材按文件比对补齐，无需卸载重装。
- 卸载：在插件列表中卸载，资源包按记录还原被覆盖的文件；也可在系统中卸载 APK。

## 调试与排错

### 查看日志

```bash
adb logcat -s ZlPluginManager PclPluginPageHost PclSettings Renderers
```

启动器日志位于 `Android/data/<包名>/files/logs/log_<日期>_<进程>.log`。游戏日志为同一目录下的 `latest_game.log` 与 `latest_jvm.log`。

### 校验 JSON

```bash
python -m json.tool app/src/main/assets/zplugin/plugin.json
python -m json.tool app/src/main/assets/zplugin/pages.json
python -m json.tool app/src/main/assets/zplugin/ui.json
```

启动器对损坏的 JSON 静默降级：页面为空，或皮肤退回默认参数，不弹出提示。此类问题需先自行校验 JSON。

### 症状对照

- **插件未显示**：APK 不含 `assets/zplugin/plugin.json`；产物为 split 或 AAB；APK 未实际安装。处理：解包 APK，确认路径为 `assets/zplugin/plugin.json`，而非 `assets/plugin.json`。
- **皮肤无效**：`plugin.json` 的 `ui` 为空且未提供 `ui.json`；插件未启用。处理：补 `ui` 字段，并在插件列表中启用。
- **页面空白**：页面缺少 `title`，被丢弃；`pages.json` 格式错误；积木全部被跳过。处理：为每个页面填写 `title`，先用 `text` 积木验证。
- **左栏无入口**：`entries[].section` 不在 `home`、`download`、`link`、`setup`、`other` 之内；`page` 的 id 不匹配。处理：核对大小写与拼写。
- **积木不显示**：`type` 拼写错误，或字段缺失，例如 `stat` 需要 `value` 与 `text`。处理：对照[插件 API](/dev/plugin_api)的字段表。
- **图片空白**：资源名不在白名单内，当前仅有四个 `pcl_block_*`。处理：改用白名单内的名称，或改用文字与徽标。
- **列表持续加载**：Provider 未设置 `exported="true"`；`authorities` 不是 `<包名>.pclplugin`；`call()` 抛出异常。处理：用下文命令单独测试 Provider。
- **下载源为空**：`url` 不是 `http(s)://`；`detail_method` 未按两行参数解析。处理：打印 `arg`，确认内容为版本 id 与选项值两行。
- **按钮无响应**：`action.type` 拼写错误；`action` 写在 `blocks` 数组中而非 `action` 字段。处理：对照动作表，`call` 需填写 `method`。
- **提示过短**：提示条按字数计时，约 0.8 秒加字数乘 0.18 秒。处理：需要常驻的信息改用 `notice` 积木。
- **入口打不开**：`entry: true`，但 APK 未声明启动 Activity。处理：补充 LAUNCHER intent-filter。

### 单独测试 Provider

```bash
adb shell content call --uri content://com.example.myplugin.pclplugin --method listVersions
adb shell content call --uri content://com.example.myplugin.pclplugin --method sources --arg $'1.21.1\ngithub'
```

## 兼容与发布

| 启动器版本 | 可用能力 |
| --- | --- |
| 1.5.5 | 皮肤（`glass` 与 `flat`）、版块接管、左栏入口 |
| 1.5.6 | 积木 28 种、动作 21 个，`hint` 支持 `green` 与 `red` |
| 1.5.7 | 开发线可从文件导入渲染器与驱动，与插件协议无关 |
| 1.5.8 | 修复 1.5.7 的首次启动闪退；正式线重新构建，取消导入入口 |
| 1.5.9 | 修复 Minecraft 26.4 着色器管线崩溃等运行问题，插件协议不变 |
| 2.0 | 修复 Minecraft 26.3 竖屏问题，新增迁移到 ZPCL NEXT 的入口；插件协议不变，为最后一个版本 |

旧版启动器遇到未知 `type` 时整块跳过。新积木不会导致异常，仅在旧版本上不显示。

需要在旧版本上保持可读时，将关键信息放入 `text` 与 `kv` 等基础积木，新积木仅用于装饰。

发布建议：

- 命名格式为 `zpcl-plugin-<名称>-<版本>.apk`，并附 README 说明适用版本。
- 不得在 APK 中内置私钥、对象存储密钥或后台口令。需要联网时，应在本项目之外的服务端实现。
- 引用第三方资源（OreUI、图标、字体）时，保留其许可证并在 README 中注明。
- 不得绕过启动器的限制，例如代替启动器实现游戏启动逻辑。此类插件按不合规处理。

## 提交前自查

- [ ] `assets/zplugin/plugin.json` 路径正确，JSON 合法
- [ ] `target` 为 `minecraft` 或 `launcher`
- [ ] 皮肤插件已填写 `ui` 或提供 `ui.json`，启用后确认皮肤生效
- [ ] 每个页面均有 `title`，`blocks` 中无拼写错误的 `type`
- [ ] 需要数据的页面：Provider 设置 `exported="true"`，`authorities` 正确，成功返回 `json`，失败返回 `error`
- [ ] `version_collection` 的 `url` 为 `http(s)`，`detail_method` 按两行参数解析
- [ ] 渲染器与驱动：设置 `useLegacyPackaging = true`，库文件位于 `jniLibs/<abi>/`
- [ ] 递增 `versionCode` 覆盖安装一次，确认素材与页面均已更新
- [ ] 在真机上确认浅色与深色、玻璃与纯色两种皮肤下文字均可读
