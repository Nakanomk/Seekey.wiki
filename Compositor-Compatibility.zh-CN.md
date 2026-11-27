# 合成器兼容性

**语言：** [English](Compositor-Compatibility) · **简体中文**

Seekey 通过 `libevdev`（内核 evdev 接口）读输入，**不走** Wayland 键盘协议。所以只要你能读 `/dev/input/event*`（见 [[Installation.zh-CN]]），输入在任何 Linux Wayland 会话都能工作。

各合成器的差异在于**浮层**：seekey 能不能锚定到边缘、切工作区时稳住（layer-shell），还是只能降级成普通窗口。

## 兼容性表

| 合成器 | layer-shell | 降级 | 备注 |
|---|:---:|:---:|---|
| niri | ✓ | — | 默认测试目标，开箱即用。|
| Hyprland | ✓ | — | 全功能。|
| Sway | ✓ | — | 全功能。|
| river | ✓ | — | 全功能。|
| Wayfire | ✓ | — | 全功能。|
| labwc | ✓ | — | 全功能。|
| KWinFT（KDE wlroots fork）| ✓ | — | 全功能。|
| GNOME（mutter）| — | ✓ | 无原生 layer-shell，也没有内建的逐应用坐标规则；限制见 [[Window-Position.zh-CN]]。|
| Wayland 下的 KDE Plasma（KWin）| ✓ | — | GTK4 Layer Shell 支持；仅在不可用或明确禁用时降级。|
| X11 会话 | — | — | 不支持（这是 Wayland 工具）。|
| macOS / Windows / BSD | — | — | `libevdev` 仅 Linux。|

[GTK4 Layer Shell 上游](https://github.com/wmww/gtk4-layer-shell#supported-desktops)
明确支持 Wayland 下的 KDE Plasma。实际可用性还取决于库和配置，请检查 Seekey 的启动日志。

## `layer-shell` 设置

```ini
[general]
layer-shell=auto       # 可用时用 layer-shell，否则降级（默认）
# layer-shell=required # 用 layer-shell，不可用就退出
# layer-shell=off      # 始终用普通无边框窗口
```

或命令行：`--layer-shell auto|required|off`，或 `--no-layer-shell`（等同 `off`）。

`required` 适合你希望 seekey 在非 layer-shell 桌面上拒绝运行、而不是飘成浮窗的情况。

## 降级模式（layer-shell 不支持、不可用或被禁用）

layer-shell 不可用时，seekey 跑成一个透明无边框窗口，并向 stderr 打印提示，列出此模式下无效的设置：

```
seekey: using fallback window: <reason>
seekey: NOTE: layer-shell is not active; the compositor controls window placement.
seekey:       Edge anchoring (style.align / margin / margin-horizontal) and saved monitor selection are unavailable.
seekey:       Check the reason above and the layer-shell setting. Supported compositors also need gtk4-layer-shell.
seekey:       See https://github.com/Nakanomk/Seekey/wiki/Window-Position for details.
```

降级模式下窗口位置由合成器控制。固定位置需要桌面提供的窗口规则或工具；
可用方式及 GNOME 的限制见 [[Window-Position.zh-CN]]。

## 强制降级（用于调试）

即使在 layer-shell 合成器上也能强制降级：

```sh
./seekey --no-layer-shell
# 或在 seekey.ini 里设 layer-shell=off
```

适合复现降级行为，或在 wlroots 合成器上测试窗口规则配置。
