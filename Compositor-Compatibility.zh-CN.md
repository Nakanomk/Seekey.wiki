# 合成器兼容性

**语言：** [English](Compositor-Compatibility) · **简体中文**

能不能读取输入、能不能把窗口锚定在屏幕边缘、能不能渲染光学材质，是三个独立问题。支持其中一项不代表另外两项也可用。

**输入：** Seekey 通过 Linux evdev/libinput 设备处理输入，不依赖 Wayland 键盘焦点。设备可读还不够：login1 必须确认当前是同一用户、活动、未锁定的本地会话，设备也必须属于该会话的 seat。锁定状态需要桌面上报给 login1。授权撤销后，Seekey 关闭输入并清空待处理和已显示的活动。合成器补丁和 `input` 组都不能绕过检查。见[安装](Installation.zh-CN)和[配置](Configuration.zh-CN)。

| 桌面或会话 | 浮层定位 | 气泡材质 |
|---|---|---|
| 发行版自带的 niri | layer-shell 可用时锚定 | 平面；普通 layer-shell 不提供 StackLife |
| 带 Seekey 可选补丁的 niri | 同样使用 layer-shell 锚定 | 启用且满足条件时用 StackLife，否则为平面 |
| Hyprland、Sway、river、Wayfire、labwc 等提供 layer-shell 的合成器 | layer-shell 可用时锚定 | 平面 |
| Wayland 下的 KDE Plasma（KWin） | 支持 layer-shell，通常无需窗口规则 | 平面 |
| 原生 GNOME Wayland（Mutter） | 普通窗口，无原生 layer-shell | 平面 |
| X11 | 无 Wayland layer-shell 锚定 | 无 StackLife |

要锚定窗口，既需要可工作的 `gtk4-layer-shell` 库，也需要 Wayland 会话提供相应协议。支持情况见 [GTK4 Layer Shell 上游说明](https://github.com/wmww/gtk4-layer-shell)；诊断时以当前会话的启动提示为准，而非发行版的软件包名称。

[niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN)使用单独的私有协议。高对比度、节能、关闭光学材质或降级窗口都会保留平面气泡；Bongo Cat 不请求气泡光学材质。

## `layer-shell` 设置

```ini
[general]
# 可用时使用边缘锚定，否则由桌面放置普通窗口。
layer-shell=auto
```

或命令行：`--layer-shell auto|required|off`，或 `--no-layer-shell`（等同 `off`）。

`required` 表示没有 layer-shell 就拒绝启动真实浮层，不悄悄降级；它**不**要求或启用玻璃。`off` 则始终使用普通无边框窗口。

## 启动提示使用了降级窗口

`layer-shell active` 表示可以锚定屏幕边缘；`using fallback window` 后面会说明降级原因。降级后 `align` 仍可对齐**窗口内的内容**，但 `margin`、`margin-horizontal` 和记住的显示器都不能决定窗口的屏幕位置。窗口由桌面放置。多显示器、点击穿透与桌面专用规则见[窗口位置](Window-Position.zh-CN)。
