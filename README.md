# 系统增强

**Xperia 1 III · Android 13**　0.5.113　|　MroSung

在原来的系统界面里查看播放状态、切换小窗、调整键盘配色和定时节电。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`local.xperia.idleguard`。

**[下载本地组装包](https://github.com/Mrosunn/Xperia-System-Enhancements/releases/download/v0.5.113/Xperia-System-Enhancements-0.5.113-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Xperia-System-Enhancements/blob/v0.5.113/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Xperia-System-Enhancements-0.5.113-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/XperiaEnhancements-0.5.113.apk`。

## 功能

- 下拉通知栏，收起时只列已打开的音效，展开可看蝰蛇是否正在处理和原采样输出。点右侧齿轮直达音频或图像质量设定。播放、暂停或打断展开时，状态逐行渐变。
- 在 Nothing 桌面的最近任务中长按应用图标，可以选择上分屏或小窗。支持的任务也可沿手势拖到小窗区域；返回桌面的动画可以中途打断。
- 在系统增强的「键盘配色」里，让百度输入法定制版随壁纸色或基本颜色匹配八种配色，支持深浅色，也能固定颜色或恢复原厂。
- 支持 STAMINA 时段、暂停媒体时的节电选项、按键触感选择、索尼智能连接，以及负一屏的背景和日历、应用市场跳转。

## 使用

1. 安装系统增强 APK，在 LSPosed 中启用，按下方作用域选择已安装且需要的组件，再重启手机。
2. 音效处理需配套音频服务和精简驱动；查看播放状态请在音乐开始后展开卡片。原采样优先时显示「已让出」表示保留当前音频通路。
3. 更换桌面前先保留可用的原桌面。停用时取消本模块的作用域并重启。

配套项目：[音频设定扩展](https://github.com/Mrosunn/Xperia-Audio) · [蝰蛇音效精简驱动](https://github.com/Mrosunn/Xperia-ViPER-Lite) · [桌面主题刷新](https://github.com/Mrosunn/Xperia-Launcher-Theme)

原版安装包包含本机导入的配色素材。完整包用于个人恢复；公开版不附带这组素材。

<details><summary>模块推荐作用域</summary>

- `android`
- `com.android.systemui`
- `com.android.settings`
- `com.sonymobile.smartnetworkengine`
- `com.nothing.launcher`
- `com.meizu.assistant`
- `com.motorola.cn.calendar`
- `com.lenovo.leos.cloud.sync`
- `com.sonyericsson.soundenhancement`
- `com.sonyericsson.music`
- `jp.co.sony.threesixtyra.settings`
- `com.baidu.input_oem`

</details>

## 实机画面

**收起：已开启的音效**

<a href="docs/images/panel-collapsed.png"><img src="docs/images/panel-collapsed.png" alt="收起：已开启的音效" width="430"></a>

**展开：有线耳机原采样 44100 Hz**

<a href="docs/images/panel-expanded.png"><img src="docs/images/panel-expanded.png" alt="展开：有线耳机原采样 44100 Hz" width="430"></a>

**外放：蝰蛇音效正在工作**

<a href="docs/images/viper-live.png"><img src="docs/images/viper-live.png" alt="外放：蝰蛇音效正在工作" width="430"></a>

**最近任务中的小窗与分屏**

<a href="docs/images/window-menu.png"><img src="docs/images/window-menu.png" alt="最近任务中的小窗与分屏" width="430"></a>

**输入法配色**

<a href="docs/images/keyboard-colors.png"><img src="docs/images/keyboard-colors.png" alt="输入法配色" width="430"></a>

**配色和日志入口**

<a href="docs/images/system-settings.png"><img src="docs/images/system-settings.png" alt="配色和日志入口" width="430"></a>

**节电计划**

<a href="docs/images/schedule-mode.png"><img src="docs/images/schedule-mode.png" alt="节电计划" width="430"></a>

**STAMINA 设置**

<a href="docs/images/stamina.png"><img src="docs/images/stamina.png" alt="STAMINA 设置" width="430"></a>

**触感设置**

<a href="docs/images/haptic.png"><img src="docs/images/haptic.png" alt="触感设置" width="430"></a>

**点按效果**

<a href="docs/images/click-selection.png"><img src="docs/images/click-selection.png" alt="点按效果" width="430"></a>

**索尼智能连接**

<a href="docs/images/smart-connect.png"><img src="docs/images/smart-connect.png" alt="索尼智能连接" width="430"></a>
