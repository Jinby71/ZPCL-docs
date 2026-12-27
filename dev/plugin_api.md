# 插件 API

协议以 1.4.6 为基础，1.5.6 起增补积木与动作。本页按启动器 2.0 的解析行为整理。

官方仓库的 [docs/PLUGIN_GUIDE.md](https://github.com/zuanxu53-hub/ZPCL-Launcher/blob/main/docs/PLUGIN_GUIDE.md) 更新至协议 1.4.6，未收录其后的增补项。两处表述不一致时，以启动器的实际行为为准。

插件是普通 APK，不是代码模块。启动器不加载插件的 dex，不与插件共享进程，只读取 APK 内 `assets/zplugin/` 下的配置，再用原生控件渲染页面。

启动器只提供通道：插件给出数据与声明，页面如何绘制、何时弹出由启动器决定。无法识别的 `type` 整块跳过，不导致启动器异常。

从创建工程到打包发布的完整流程见[插件开发指南](/dev/plugin_dev)。本页只说明协议本身的字段与行为。

## 插件类型

- 资源包插件：标记为 `target: "minecraft"`，并提供 `files/`。将文件树覆盖到实例目录。
- 界面皮肤插件：填写 `ui` 字段，或提供 `ui.json`。修改配色、圆角、玻璃参数，隐藏版块，接管布局。
- 自带界面插件：标记为 `entry: true`。插件本身是应用，启动器只提供入口。
- 渲染器与驱动插件：通过 APK 的 `meta-data` 声明，不使用 `zplugin/`。为启动器增加渲染器或 Vulkan 驱动，见[渲染器与驱动插件](#渲染器与驱动插件)。

一个插件可同时为皮肤插件与页面插件：皮肤决定外观，`pages.json` 决定插件新增的页面。

## 包结构

```text
插件.apk
└── assets/zplugin/
    ├── plugin.json     清单，必需
    ├── ui.json         皮肤参数，皮肤插件需要
    ├── pages.json      自定义页面，需要新增页面时提供
    └── files/          资源包插件覆盖到实例目录的文件
```

- 启动器只扫描已安装的应用，不读取外部目录。
- 判定标准只有一条：APK 内是否存在 `assets/zplugin/plugin.json`。文件缺失时拒绝导入，并提示「不是有效的插件 APK」。
- 卸载插件时，资源覆盖按 `applied.json` 逐文件还原。

## plugin.json

```json
{
  "name": "基岩版管理器",
  "version": "1.0.12",
  "author": "Zalith",
  "description": "管理、安装并启动 Minecraft 基岩版的独立应用。",
  "target": "launcher",
  "enabled": true,
  "entry": true,
  "label": "基岩版"
}
```

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `name` | string | `""` | 显示名，用于列表与提示 |
| `version` | string | `""` | 展示用版本号。升级判定读取 APK 的 versionCode，不读取该字段 |
| `author` / `description` | string | `""` | 展示用信息 |
| `target` | string | `minecraft` | 取 `minecraft`（覆盖实例文件）或 `launcher`（只做界面） |
| `enabled` | bool | `true` | 安装后是否立即启用 |
| `ui` | string | `""` | 皮肤标识。非空即按皮肤插件处理，可以不带 `files/` |
| `entry` | bool | `false` | 插件自带界面，启动器为其生成入口 |
| `label` | string | `""` | 入口显示名，缺省使用 `name` |

最小清单：

```json
{ "name": "我的插件", "version": "1.0.0", "author": "someone", "target": "launcher", "ui": "my-theme" }
```

`target` 取 `launcher` 时不覆盖任何游戏文件，只提供界面与皮肤。`target` 取值错误时直接拒绝安装。

`entry` 为 `true` 时，启动器通过 `getLaunchIntentForPackage` 打开插件自身的应用，不读取插件代码。

## 皮肤协议 ui.json

字段全部可以缺省，缺省时使用启动器的默认值。JSON 解析失败时退回默认参数，界面不报错。

### 顶层字段

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 插件 `ui` | 皮肤标识 |
| `name` | string | `""` | 展示名 |
| `renderer` | `glass` / `flat` | `glass` | 画法：玻璃（模糊、折射、高光）或纯换色 |
| `rendererClass` | string | — | 插件自带的软玻璃渲染器全限定类名，需实现 `PclSkinRenderer` |
| `rendererScope` | `limited` / `all` | `limited` | 自定义渲染器的接管范围：仅在低版本接管，或所有版本 |
| `hidden` | string[] | `[]` | 隐藏的内置版块，取值见下文 |
| `corner` | number | 内置值 | 卡片圆角，单位 dp |
| `buttonCorner` | number | 内置值 | 按钮圆角，单位 dp |
| `palette` | string | — | 调色板标识 |
| `scope` | string | — | 皮肤作用范围，保留字段 |

### 玻璃参数 glass

`renderer` 为 `glass` 时生效。

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `blur` | number | `9` | 高斯模糊半径，单位 dp |
| `refraction` | number | `22` | 边缘折射强度，单位 dp；取 0 时只模糊 |
| `refractionHeight` | number | `12` | 折射影响深度，单位 dp |
| `highlight` | number | `0.62` | 边缘高光强度，取值 0 至 1 |
| `highlightStyle` | `directional` / `ambient` | `directional` | 方向性镜面边或均匀环境柔光；非 `ambient` 时按方向性处理 |
| `highlightAngle` | number | `45` | 高光角度，单位度；45 为左上亮 |
| `highlightWidth` | number | `1.2` | 高光边宽，单位 dp，建议 0.8 至 1.6 |
| `haze` | number | `0` | 光散射雾感，取值 0 至 1，建议 0.06 至 0.16 |
| `edgeGlow` | number | `2.5` | 边缘辉光倍数 |
| `shadow` | number | `0.10` | 投影强度，取值 0 至 1 |
| `vibrancy` | bool | `true` | 背景提饱和 |
| `panel` | bool | `true` | 标题栏、侧栏等大面积区域是否一并做玻璃 |
| `quality` | `low` / `normal` / `high` | `normal` | 软玻璃底片清晰度，作用于 Android 11 及以下与弹窗 |

### 角色覆盖 roles

按角色单独调整玻璃、颜色、透明度与圆角，不影响其他角色。

```json
"roles": {
  "card":   { "glass": true, "alpha": 0.42, "corner": 12 },
  "button": { "glass": false, "color": "#FF3B7DDD", "corner": 20 },
  "hint":   { "alpha": 0.9 }
}
```

可用角色键：`card`、`panel`、`sidebar`、`button`、`input`、`check`、`slider`、`pill`、`hint`、`dialog`。

字段：`glass`（bool，`null` 表示跟随 `renderer`）、`color`（`#RRGGBB` 或 `#AARRGGBB`）、`alpha`（0 至 1）、`corner`（dp）。

### 布局接管 layout

将某个版块的左栏或内容区替换为插件声明的页面，页面 id 来自 `pages.json`。

```json
"layout": {
  "download": { "left": "dl-left", "content": "dl-main" },
  "home":     { "content": "home-main" }
}
```

版块键：`home`、`download`、`link`、`setup`、`other`。只覆盖内容，顶栏、侧栏骨架与二级页导航不变。

### 隐藏内置项 hidden

可用值：

- 版块：`launch`（主页）、`download`、`link`、`setup`、`other`
- 设置子页：`setup.launch`、`setup.link`、`setup.ui`、`setup.system`、`setup.control`、`setup.gamepad`、`setup.java`、`setup.controlManage`
- 更多子页：`other.help`、`other.about`、`other.tools`、`other.feedback`、`other.vote`

### 其他字段

| 字段 | 说明 |
| --- | --- |
| `splash` | 启动画面，含 `image`、`icon`、`iconSize`、`background`、`accent`、`foreground`、`corner`、`title`、`subtitle`、`durationMs`、`fadeMs` |
| `card` / `sidebar` | `{ "color": "#RRGGBB", "alpha": 0.0 至 1.0 }` |
| `border` | `{ "mode": "none" / "hairline", "color": "...", "alpha": 0 至 1 }` |
| `assets` | 素材表，值为路径字符串，或包含路径与九宫格切片的对象 |
| `slider` | `{ "liquid": true }` 使用液态滑条 |
| `button` | `{ "textAlign": "...", "liquid": true }`，`liquid` 默认 `false` |

## pages.json

顶层有三个数组：`pages` 为页面，`sections` 为整块接管版块，`entries` 为向版块左栏追加条目。

```json
{
  "pages": [
    {
      "id": "dl-main",
      "title": "插件下载页",
      "left": ["列表", "设置"],
      "layout": "scroll",
      "blocks": [{ "type": "title", "text": "你好" }],
      "footer": [{ "type": "button", "text": "返回", "action": { "type": "back" } }]
    }
  ],
  "sections": [
    { "section": "download", "left": "dl-left", "content": "dl-main" }
  ],
  "entries": [
    { "section": "download", "label": "插件入口", "page": "dl-main", "position": "top", "display": "page" }
  ]
}
```

### 页面 pages

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 否 | 页面标识，缺省为 `page-<下标>`；`layout`、`entries` 与动作 `page` 均按它引用 |
| `title` | 是 | 页面标题。缺少 `title` 的页面被丢弃 |
| `left` | 否 | 左栏条目标题列表，用于带左栏的二级页形态；条目为纯文本，不可点击 |
| `layout` | 否 | `scroll`（默认，整页滚动）或 `panel`（内容区自行滚动） |
| `blocks` | 否 | 正文积木，见[积木](#积木) |
| `footer` | 否 | 底部固定区积木，不随内容滚动，适合放置按钮 |

单页积木总数上限为 400，含 `footer`。超出上限的积木整块忽略。

### 整块接管 sections

`section` 取 `home`、`download`、`link`、`setup` 或 `other`。`left` 与 `content` 各指向一个页面 id，两者均可省略，省略时沿用启动器原有页面。

`sections` 为整块替换。接管某个版块后，该版块原有的左栏不再显示，`entries` 向同一版块追加的条目也不会出现，因此两者对同一版块互斥。

接管仅在插件模式下生效，即首页选中该插件时。

### 左栏条目 entries

| 字段 | 说明 |
| --- | --- |
| `section` | 条目加入的版块 |
| `label` | 条目文字 |
| `page` | 点击后打开的页面 id |
| `position` | `top` 紧跟首个系统条目，与原版游戏并列；`end` 追加到末尾，为默认值 |
| `display` | `page` 打开二级页，为默认值；`content` 在内容区展示，不跳转 |

`entries` 不受插件模式限制。插件安装后条目即显示。

## 积木

共 28 种。积木写在 `blocks` 与 `footer` 数组中，按数组顺序渲染。

### 基础

| `type` | 别名 | 字段 | 说明 |
| --- | --- | --- | --- |
| `title` | `heading` | `text` | 一级标题 |
| `subtitle` | `subheading` | `text` | 次级标题，字号小于 `title`，使用次要色 |
| `text` | `paragraph` | `text`、`muted` | 正文；`muted: true` 时使用次要色 |
| `card` | — | `title`、`blocks` | 卡片容器，内部可嵌套积木 |
| `row` | — | `blocks` | 横向并排，内部积木等宽 |
| `divider` | `line` | — | 分割线 |
| `space` | `gap` | `height` | 空白，取值 0 至 200，单位 dp，默认 12 |
| `labelled_divider` | `divider_text` | `text` | 中间带文字的分割线 |
| `quote` | `blockquote` | `text` | 引用块，左侧竖线与次要色文字 |
| `code` | `mono` | `text` | 等宽代码块 |

### 交互

| `type` | 别名 | 字段 | 说明 |
| --- | --- | --- | --- |
| `button` | — | `text`、`action`、`primary`、`height` | 按钮；`primary: true` 为高亮主按钮，`height` 取值 32 至 72 |
| `link` | `anchor` | `text`、`action` | 下划线文字链接，点击执行动作 |
| `switch` | `toggle` | `text`、`checked`、`action` | 开关；状态不持久，仅在本次停留期间有效 |
| `checkbox` | `check` | `text`、`checked`、`action` | 勾选项；状态规则同上 |
| `input` | `textfield`、`field_input` | `key`、`text`、`value`、`secret` | 文本输入；`secret: true` 按密码样式显示，`key` 用于 `submit` 收集 |
| `slider` | `range` | `text`、`value`、`action` | 数值滑条，只显示不回传；需要取值时使用插件自身的界面 |

### 数据展示

| `type` | 别名 | 字段 | 说明 |
| --- | --- | --- | --- |
| `kv` | `key_value`、`field` | `key`、`text` 或 `value` | 键值行，左侧为标签，右侧为正文 |
| `status` | `package_info` | `package`、`text` | 显示已安装应用的包信息，`text` 为标题；回到前台时刷新 |
| `icon` | — | `resource`、`size` | 图标，`size` 取值 16 至 128 |
| `image` | `img` | `resource`、`height` | 全宽图片，`height` 取值 24 至 480 |
| `badge` | `chip`、`tag` | `text` | 小标签 |
| `notice` | `alert`、`tip` | `text`、`level` | 提示条；`level` 取 `info`（默认）、`warn` 或 `error` |
| `progress` | `bar` | `value`、`text` | 进度条；`value` 支持 0 至 1 或 0 至 100，`text` 为空时显示百分比 |
| `stat` | `metric` | `value`、`text` | 大号数值与说明，两项均为必填 |
| `list` | `bullet_list` | `items`、`ordered` | 列表；`ordered: true` 显示序号 |
| `table` | `grid_table` | `headers`、`rows` | 表格；`rows` 为二维字符串数组 |
| `steps` | `progress_steps` | `items`、`current` | 步骤条，`current` 及其之前的步骤高亮 |

### 数据集合

| `type` | 字段 | 说明 |
| --- | --- | --- |
| `version_collection` | `title`、`method`、`detail_method`、`groups`、`group_icons`、`options` | 版本列表与下载源选择，数据由插件的 ContentProvider 提供，契约见[数据通道](#数据通道) |

### 资源名的限制

`icon`、`image` 与 `group_icons` 的 `resource` 当前只识别四个内置名：

```text
pcl_block_grass
pcl_block_command_block
pcl_block_cobblestone
pcl_block_gold_block
```

其他名称不渲染，也不报错，不留空占位。

## 动作

共 21 个。动作写在 `action` 字段中，按钮、链接、开关、勾选项、滑条与 `dialog` 的 `then` 均可使用。

| `type` | 别名 | 字段 | 行为 |
| --- | --- | --- | --- |
| `hint` | `toast` | `text`、`level` | 底部提示条；`level` 取 `blue`（默认）、`green` 或 `red` |
| `page` | — | `id` | 打开同插件内的另一页面 |
| `section` | — | `value` | 切换到内置版块：`home`、`download`、`link`、`setup`、`other` |
| `launch` | — | — | 打开插件自带的界面，需 `entry: true` 且插件 APK 已安装 |
| `install` | — | — | 选择一个本地 APK 交给系统安装器，不需要存储权限 |
| `open` | `url` | `url` | 有 `url` 时打开网页；无 `url` 时打开插件自身的界面 |
| `copy` | — | `text` | 复制到剪贴板并提示 |
| `app` | `launch_app` | `package` | 启动另一个已安装的应用 |
| `app_info` | `settings` | `package` | 打开系统的「应用信息」页 |
| `back` | `close` | — | 返回上一页 |
| `submit` | — | `method` | 将本页所有 `input` 的值打包为 JSON 调用插件方法，返回的 `message` 显示为提示 |
| `dialog` | `confirm` | `title`、`text`、`danger`、`then` | 原生二次确认，确认后执行 `then` |
| `share` | — | `text` | 打开系统分享面板 |
| `dial` | `phone` | `number` | 打开拨号盘，不直接拨出 |
| `mail` | `email` | `to`、`subject` | 打开写邮件界面 |
| `search` | — | `query`（或 `text`） | 使用浏览器以必应搜索 |
| `download` | — | `url` | 交给系统 DownloadManager 下载，启动器不代为下载 |
| `store` | `market` | `package` | 打开应用商店详情页 |
| `uninstall` | — | `package` | 卸载应用，经系统确认框 |
| `system_settings` | `sys_settings` | `which`（或 `value`） | 跳转系统设置：`wifi`、`app`、`display`、`storage`、`battery` |
| `call` | `invoke` | `method`、`arg` | 调用插件的 ContentProvider，返回 `json` 中的 `message` 显示为提示 |

`call` 与 `submit` 只读取返回值中的 `message`，不将数据交给页面渲染。需要渲染数据时使用 `version_collection`。

```json
{
  "type": "button",
  "text": "清除缓存",
  "action": {
    "type": "dialog",
    "title": "确认清除？",
    "text": "将删除已下载的文件。",
    "danger": true,
    "then": { "type": "call", "method": "clearCache" }
  }
}
```

## 数据通道

页面是静态数据，无法得知当前可用的版本。需要动态数据时使用 `version_collection` 积木，并由插件在自身应用中实现 ContentProvider 提供数据。

```xml
<provider
    android:name=".PluginProvider"
    android:authorities="${applicationId}.pclplugin"
    android:exported="true" />
```

`authorities` 必须为 `<包名>.pclplugin`，否则启动器找不到该 Provider。

```kotlin
class PluginProvider : ContentProvider() {
    override fun call(method: String, arg: String?, extras: Bundle?): Bundle {
        val json = when (method) {
            "listVersions" -> """{"items":[{"id":"1.21.1","title":"1.21.1","subtitle":"Fabric","group":"正式版","latest":true}]}"""
            else -> """{"message":"已执行 $method"}"""
        }
        return bundleOf("json" to json)
    }
    // query / insert / delete / update 返回 null
}
```

启动器调用 `content://<包名>.pclplugin` 的 `call(method, arg)`，约定如下：

- 成功：`Bundle` 中含 `json` 字符串
- 失败：`Bundle` 中含 `error`，启动器原样显示

### 积木声明

```json
{
  "type": "version_collection",
  "title": "版本列表",
  "method": "list",
  "detail_method": "details",
  "groups": ["正式版", "预览版"],
  "group_icons": { "正式版": "pcl_block_grass", "预览版": "pcl_block_command_block" },
  "options": [
    { "value": "v8a", "label": "ARM64" },
    { "value": "v7a", "label": "ARM32" }
  ]
}
```

### 版本列表 method

```json
{
  "items": [
    { "id": "1.21.1", "title": "1.21.1", "subtitle": "Fabric 0.16.9", "group": "正式版", "latest": true }
  ]
}
```

`id` 为必填字段，且须唯一。`title` 缺省时使用 `id`。`subtitle` 参与搜索过滤。`group` 与 `group_icons` 配合决定分组图标。`latest: true` 标注「最新」。

### 下载源 detail_method

调用时 `arg` 为两行文本，第一行为版本 id，第二行为选中选项的 `value`：

```text
<版本 id>
<选项 value>
```

```json
{
  "items": [
    { "title": "GitHub Release", "url": "https://github.com/...", "password": "" }
  ]
}
```

- `url` 必须以 `https://` 或 `http://` 开头，否则该条目被丢弃
- `password` 仅用于展示提取码，空值不显示

`groups` 限定分组顺序。`group_icons` 为分组名到资源名的映射，资源名受[资源名的限制](#资源名的限制)约束。`options` 为 `[{ "value": "...", "label": "..." }]`，渲染为下载源上方的筛选按钮。

## 自带界面插件

```json
{ "name": "联机大厅", "entry": true, "label": "联机大厅", "target": "launcher" }
```

启动器在首页生成一枚入口，并在插件列表中提供「打开」，点击后以包名启动插件自身的 Activity。

此类插件不需要 `files/`、`ui.json` 或 `pages.json`，也可以同时使用页面协议。

## 渲染器与驱动插件

这类插件不使用 `assets/zplugin/`，通过 APK 的 `meta-data` 声明。

### 渲染器插件

```xml
<meta-data android:name="zalithRendererPlugin" android:value="true" />
<meta-data android:name="renderer" android:value="opengles3:libmygl.so:libmygl.so" />
<meta-data android:name="des" android:value="我的渲染器" />
<meta-data android:name="pojavEnv" android:value="LIBGL_ES=3:DLOPEN=libshim.so" />
<meta-data android:name="minMCVer" android:value="1.20" />
<meta-data android:name="maxMCVer" android:value="26.3" />
```

- `renderer` 的格式为 `渲染器ID:GL库名:EGL库名`
- `pojavEnv` 以 `:` 分隔多个 `KEY=VALUE`；`DLOPEN=` 指定的库在启动时逐个加载
- 较早的 FCL 插件使用 `fclPlugin=true` 亦可被识别
- 库从插件 APK 的 `nativeLibraryDir` 加载，卸载插件后失效

### Vulkan 驱动插件

```xml
<meta-data android:name="fclPlugin" android:value="true" />
<meta-data android:name="driver" android:value="Turnip 24.1" />
```

插件 APK 的 `nativeLibraryDir` 中需包含 `libvulkan_freedreno.so`，以及启动器负责加载的 `liblinkerhook.so`。

### 从文件导入

该入口属开发线功能：开发线自 1.5.7 起提供，正式版至 2.0 未包含，正式版的下拉列表中没有该项。以下为开发线的行为，便于说明插件与渲染器的关系。

::: warning 正式版无此入口
正式版的下拉列表中若无「从文件导入」，属正常现象，不代表安装包损坏。改用 APK 形式的渲染器插件即可，见本节上文。
:::

| 类型 | 入口 | 支持的文件 | 落盘位置 |
| --- | --- | --- | --- |
| 渲染器 | 版本设置或全局渲染设置的下拉列表 | `.so` 文件、包含 `.so` 的 `.zip` 压缩包、整个目录 | `files/local_renderers/<名称>/`，同时写入 `renderer.json` |
| Vulkan 驱动 | 渲染器与驱动下拉列表 | AdrenoTools ZIP，含 `meta.json` 与 `libvulkan_freedreno.so` | `files/vulkan_drivers/<名称>/`，启动器将 `lib/<abi>/*.so` 展平至根目录并补入 `liblinkerhook.so` |

两者仅在 arm64 产物中替换渲染路径与 Vulkan 路径，其他架构不支持。

## 容错与限制

| 项 | 行为 |
| --- | --- |
| 未知 `type` | 整块跳过，不报错 |
| `pages.json` 或 `ui.json` 解析失败 | 页面为空，或皮肤退回默认参数 |
| 单页积木超过 400 | 超出的整块忽略 |
| 页面缺少 `title` | 该页丢弃 |
| 提示条 | 最多同时显示 5 条，同文案去重并重新计时；默认停留 800 ms 加字数乘 180 ms |
| `input`、`switch`、`checkbox` 状态 | 仅在本次停留期间有效，离开页面即丢失 |
| 清单缺失或 JSON 损坏 | 拒绝安装，并提示原因 |

## 安装与升级

| 行为 | 说明 |
| --- | --- |
| 安装来源 | 设备上存在带 `assets/zplugin/` 的 APK 时自动识别；也可在插件管理中选择 APK 文件 |
| 存储位置 | `<外部 files>/plugins/<id>/`，内含 `plugin.apk`、`meta.json`、`files/` 与 `pages.json` |
| 启用与停用 | 停用只改变状态，不删除文件。`pages.json` 仅在启用时加载 |
| 升级 | 下次扫描发现 versionCode 变化时重新解包，页面与素材一并更新 |
| 页面刷新 | 进入首页时重新读取 `pages.json`，无需重启启动器 |

**升级时 versionCode 必须递增。** 仅修改 `plugin.json` 中的 `version` 而 versionCode 不变时，启动器视为同一版本，不重新解包，界面停留在旧配置。

## 问题排查

| 症状 | 可能原因 |
| --- | --- |
| 提示「不是有效的插件 APK」 | APK 中缺少 `assets/zplugin/plugin.json`。旧的资源包不视为插件 |
| 已安装但首页没有入口 | `entry` 未填写，或 `label` 与 `name` 均为空，或插件已停用 |
| 界面未更新 | versionCode 未递增，未重新解包；或该版块已被 `sections` 接管 |
| 页面空白 | `sections` 或 `entries` 指向的页面 id 在 `pages` 中不存在 |
| 版本列表持续加载 | Provider 的 `authorities` 不是 `<包名>.pclplugin`，或返回的 Bundle 中没有 `json` |
| 提示「插件没有返回数据」 | Provider 返回了空 Bundle，或将错误信息写入 `json` 而非 `error` |
| 下载源列表为空 | `url` 不是 http 或 https，或返回结构不是 `{"items":[...]}` |

## 版本与接口状态

| 启动器版本 | 能力 |
| --- | --- |
| 1.4.0 | 清单、页面、基础积木与动作 |
| 1.4.1 | `launch`、`status`、`open`、`copy`、`install`、`app`、`app_info` 动作，以及 `sections`、`entries`、`primary` 与页面热加载 |
| 1.4.2 | `version_collection` 积木与 ContentProvider 数据通道 |
| 1.4.3 | `entries[].display = content` |
| 1.4.4 | 下载源原生选择，数据契约不变 |
| 1.4.5 | `entries` 支持 `setup` 版块 |
| 1.4.6 | 升级重新解包，属行为修复 |
| 1.5.5 | 皮肤协议（`glass` 与 `flat`）、版块接管、入口条目 |
| 1.5.6 | 积木增至 28 种，动作增至 21 个，`hint` 支持 `green` 与 `red` |
| 1.5.7 | 开发线提供渲染器与 Vulkan 驱动的「从文件导入」。该项与插件协议无关，正式版至 2.0 未包含 |
| 1.5.8 | 修复 1.5.7 组件清单缺失导致的首次启动闪退；正式线重新构建，取消开发线的导入入口 |
| 1.5.9 | 修复 Minecraft 26.4 着色器管线崩溃等运行问题，插件协议不变 |
| 2.0 | 修复 Minecraft 26.3 启动后画面变为竖屏的问题，版本选择页新增迁移到 ZPCL NEXT 的入口；插件协议不变，为 ZPCL Launcher 的最后一个版本 |

皮肤字段与渲染器插件的 `meta-data` 尚未收录于官方指南，属试验接口，字段细节可能调整。

## 最小示例

`plugin.json`：

```json
{
  "name": "示例插件",
  "version": "1.0.0",
  "author": "you",
  "target": "launcher",
  "ui": "demo",
  "entry": false
}
```

`ui.json`：

```json
{
  "id": "demo",
  "name": "示例皮肤",
  "renderer": "glass",
  "corner": 10,
  "buttonCorner": 18,
  "glass": { "blur": 8, "refraction": 18, "haze": 0.08 },
  "roles": { "card": { "alpha": 0.4 } }
}
```

`pages.json`：

```json
{
  "pages": [
    {
      "id": "demo-home",
      "title": "示例页",
      "blocks": [
        { "type": "title", "text": "示例插件" },
        { "type": "kv", "key": "版本", "value": "1.0.0" },
        { "type": "badge", "text": "已启用" },
        { "type": "steps", "items": ["下载", "校验", "完成"], "current": 1 },
        {
          "type": "button",
          "text": "显示提示",
          "primary": true,
          "action": { "type": "hint", "text": "已执行", "level": "green" }
        }
      ]
    }
  ],
  "entries": [
    { "section": "download", "label": "示例入口", "page": "demo-home", "position": "top" }
  ]
}
```

将三个文件放入 `assets/zplugin/`，签名并安装后，下载版块左栏出现「示例入口」，插件列表中可停用或卸载。

## 能力边界

启动器不加载插件代码，插件也无法获取启动器的进程内数据。

启动器不绑定 AIDL，不反向调用插件的 Activity，不向插件传递内部对象。

页面可触发的动作仅限上表所列的 21 种，不含文件读写，也不含任意代码执行。

插件能实现的功能由插件自身的应用决定。启动器只负责发现、拉起与渲染。
