# 窗口位置

**语言：** [English](Window-Position) · **简体中文**

seekey 怎么决定出现在哪、怎么记住你的显示器、点击穿透怎么实现，以及由桌面管理窗口位置时的限制。

## layer-shell：由配置固定

在支持 layer-shell 的合成器上（包括 niri / Hyprland / Sway / Wayland 下的 KDE Plasma），安装 `gtk4-layer-shell` 后，位置由三个配置键决定：

- `style.align` —— `left` / `center` / `right` 选水平贴边
- `general.margin` —— 底边距（像素）
- `general.margin-horizontal` —— 左右边距（`align=center` 时忽略）

```ini
[style]
align=right
[general]
margin=96
margin-horizontal=0
```

它们在给定显示器上给出可复现的位置。单显示器开箱即稳。哪些合成器支持 layer-shell 见 [[Compositor-Compatibility.zh-CN]]。

先检查启动输出：`layer-shell active` 表示可使用边缘锚定；`using fallback window`
表示位置改由桌面控制。`--layer-shell required` 会在协议不可用时拒绝正常浮层启动，
而不是自动降级成普通窗口。

## 多显示器：跨会话记忆

多显示器时，seekey 会记住上次在哪台显示器：

- 启动时读 `$XDG_STATE_HOME/seekey/window.ini`（回退到 `~/.local/state/seekey/window.ini`），用 `gtk_layer_set_monitor` 钉到那台显示器。
- 关闭时（以及首次 surface map 之后，这样即使被强杀也会留下状态）写入当前显示器的连接器名（如 `HDMI-A-1`、`DP-1`、`eDP-1`）。
- 保存的显示器已断开时，seekey 静默回退到当前聚焦的输出，下次保存更新状态。

清除保存的显示器：

```sh
rm ~/.local/state/seekey/window.ini
```

或在 TUI 编辑器（`--config-tui`）里按 `W`。

## 点击穿透

seekey 纯粹是可视化浮层。窗口在 `GdkSurface` 上设置了**空输入区域**，所有指针事件都穿透到下面的应用：

- 点击气泡下方的 dock / 任务栏 / 窗口控件——不会被拦截。
- 下方应用鼠标悬停 / 聚焦 / 拖拽不受影响。
- 键盘输入独立：seekey 通过 `libevdev` 读，永远不抢键盘焦点（layer-shell 键盘模式是 `KEYBOARD_MODE_NONE`）。

layer-shell 模式和降级模式都一样。

## 在 GNOME / KDE 上固定窗口（降级模式）

仅在启动日志报告降级模式时使用本节。Seekey 的 Wayland app id 是 `dev.seekey`；
窗口规则应匹配合成器实际报告的应用标识 / 窗口类名，不要假定它与 X11 类名相同。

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

### Sway / Hyprland（在 layer-shell 合成器上强制降级）

如果你在 wlroots 合成器上设了 `layer-shell=off`（比如调试），用合成器自己的规则固定降级窗口：

```ini
# sway config
for_window [app_id="dev.seekey"] floating enable
for_window [app_id="dev.seekey"] sticky enable
```

```ini
# hyprland.conf
windowrulev2 = float, class:^(dev\.seekey)$
windowrulev2 = keep-floating, class:^(dev\.seekey)$
```
