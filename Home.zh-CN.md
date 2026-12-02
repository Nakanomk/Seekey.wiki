# Seekey Wiki

**语言：** [English](Home) · **简体中文**

欢迎！Seekey 是一个轻量的 Wayland 输入可视化工具：用悬浮**气泡**显示最近的按键、鼠标点击和触控板动作，也可以让 **Bongo Cat** 在自己的键盘上跟着你敲。

```
[ Ctrl + F2 ]  [ Ctrl + F2 x3 ]  [ hello world ]
```

刚上手？先看[安装](Installation.zh-CN)，想不安装就试用则看[从源码编译](Build-from-Source.zh-CN)。本 Wiki 对应 GitHub 的 [v0.3.3 正式版](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.3)；该版本没有发布到 AUR。

按默认方式装到用户目录后，在自己的 Wayland 会话中打开设置：

```sh
"$HOME/.local/bin/seekey" --xdg --config-gui
```

先试试样例：预览用的是合成输入，不显示真实按键，也不需要输入设备权限。喜欢终端的话，把 `--config-gui` 换成 `--config-tui`。这里和桌面入口都用 `--xdg`，共用一份设置。

准备好了再试真实浮层：先在[配置](Configuration.zh-CN)里看看观众能看到什么，再在设置里选**启动按键浮层**。预览正常但真实输入不显示？安装 Seekey 并不会授予设备权限，先看[问题排查](Troubleshooting.zh-CN)。如果连快捷键或其他操作痕迹也不能显示，就在输入敏感内容前停止浮层。

---

## 页面索引

**入门**
- [安装](Installation.zh-CN) —— 装好 Seekey、试用预览，或清理旧安装留下的规则
- [从源码编译](Build-from-Source.zh-CN) —— 准备依赖，编译后直接试用
- [配置](Configuration.zh-CN) —— 找到配置文件、换成 Bongo Cat 或隐藏输入文字
- [配置项参考](Configuration-Reference.zh-CN) —— 查找设置项、取值范围和默认值
- [图形编辑器](GUI-Editor.zh-CN) —— 预览、保存和启动／停止浮层
- [终端编辑器](TUI-Editor.zh-CN) —— 在终端里改设置、查快捷键

**行为与兼容性**
- [合成器兼容性](Compositor-Compatibility.zh-CN) —— 看你的桌面能否锚定气泡
- [窗口位置](Window-Position.zh-CN) —— 设置边距和对齐、处理多显示器
- [登录自启动](Autostart.zh-CN) —— 选一种方式让 Seekey 随图形会话启动

**外观**
- [主题与图标](Themes-and-Icons.zh-CN) —— 换预设、自定义颜色或按键图标
- [Matugen 集成](Matugen-Integration.zh-CN) —— 让配色跟着壁纸更新
- [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN) —— 可选的合成器气泡材质；原版 niri 显示平面气泡

**给贡献者**
- [架构](Architecture.zh-CN) —— 想读源码？先看代码是怎么组织的
- [测试](Testing.zh-CN) —— 运行测试，用合成事件复现问题
- [翻译](Translations.zh-CN) —— 添加新翻译

**参考**
- [问题排查](Troubleshooting.zh-CN) —— 没有输入、浮层跑错屏幕、主题不更新怎么办
