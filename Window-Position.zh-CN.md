# 窗口位置

**语言：** [English](Window-Position) · **简体中文**

seekey 怎么决定出现在哪、怎么记住你的显示器、点击穿透怎么实现，以及由桌面管理窗口位置时的限制。

## layer-shell：由配置固定

在支持 layer-shell 的合成器上（包括 niri / Hyprland / Sway / Wayland 下的 KDE Plasma），安装 `gtk4-layer-shell` 后，位置由三个配置键决定：

- `style.align` —— 靠左、水平居中或靠右
- `general.margin` —— 底边距（像素）
- `general.margin-horizontal` —— 左右边距（`align=center` 时忽略）

```ini
[style]
align=right
[general]
margin=96
margin-horizontal=0
```

本例使浮层靠右，距底边 96 个逻辑像素；内置底边距为 **0**，不是 96。哪些桌面支持锚定见[合成器兼容性](Compositor-Compatibility.zh-CN)。

先检查启动输出：`layer-shell active` 表示可使用边缘锚定；`using fallback window`
表示位置改由桌面控制。`--layer-shell required` 会在协议不可用时拒绝正常浮层启动，
而不是自动降级成普通窗口。

## 多显示器：跨会话记忆

layer-shell 启用时，Seekey 尝试从 `$XDG_STATE_HOME/seekey/window.ini`（通常为 `~/.local/state/seekey/window.ini`）恢复显示器的连接器名，例如 `DP-1`。启动时若找不到该连接器，会给出提示，由合成器选择默认输出，**不保证**选中当前聚焦的显示器。

真实浮层会在启动和退出时尝试保存；前提是 GTK 能从窗口表面取得有效连接器。这只是尽力保存的状态，不保证在崩溃或输出变动后恢复。合成预览不会写入该状态。

要只忘记连接器，在 [TUI 编辑器](TUI-Editor.zh-CN)中按 `W` 即可，同一状态文件中的桌面启动偏好会保留。它不移动运行中的窗口，也不是“选择显示器”命令。

## 点击穿透

seekey 纯粹是可视化浮层。窗口在 `GdkSurface` 上设置了**空输入区域**，所有指针事件都穿透到下面的应用：

- 点击气泡下方的 dock / 任务栏 / 窗口控件——不会被拦截。
- 下方应用鼠标悬停 / 聚焦 / 拖拽不受影响。
- 采集键盘活动不需要键盘焦点；layer-shell 模式明确不请求键盘交互。

layer-shell 模式和降级模式都一样。

## 在 GNOME / KDE 上固定窗口（降级模式）

仅在启动日志报告降级模式时使用本节。`align` 仍然可以对齐普通窗口**内部的内容**，但不能将窗口锚定到屏幕边缘，两种边距也不能定位窗口。Wayland app id 是 `dev.seekey`；窗口规则应匹配合成器实际报告的标识。

### KDE Plasma（KWin）

Wayland 下的 KDE Plasma 支持 layer-shell。优先安装 `gtk4-layer-shell` 并使用
`layer-shell=auto`，然后通过前面的配置定位。

如果确实需要降级模式，打开 **系统设置 → 窗口管理 → 窗口规则**，为 Seekey 新增规则：

1. 匹配 Seekey 实际的应用标识 / 窗口类名。
2. 添加目标坐标的**位置**规则；**初始应用**只设置初始位置，**强制**保持固定。
3. 按需添加**保持在最前**或显示器规则。

使用 [KWin 规则编辑器](https://docs.kde.org/stable_kf6/en/kwin/kcontrol/windowspecific/index.html)，
不要直接覆盖 `~/.config/kwinrulesrc`，以免丢失已有规则。

### GNOME（Mutter）

原生 GNOME Wayland 不支持 layer-shell。Seekey 的降级窗口无法请求绝对屏幕位置；
修改 `align` 或边距不能绕过这一限制。

[Auto Move Windows](https://extensions.gnome.org/extension/16/auto-move-windows/)
用于把应用分配到**工作区**，不是设置屏幕坐标，不能用来把浮层固定在显示器底部。

精确定位需要明确支持窗口几何控制、且兼容当前 GNOME Shell 版本的扩展或桌面级工具。
没有这样的工具时，Seekey 不提供 GNOME 下的固定坐标定位，也没有受支持的
Seekey `dconf` 定位方案。

### Sway / Hyprland

需要底部锚定时首选 layer-shell。若有意关闭它，浮动、跨工作区固定与设置屏幕坐标是窗口管理器的不同规则；仅设浮动不会定位窗口。按已安装版本查阅 [Sway 命令参考](https://github.com/swaywm/sway/blob/master/sway/sway.5.scd)或 [Hyprland 窗口规则](https://wiki.hypr.land/configuring/core/rules/window-rules/)（在 Wiki 中切换版本）。
