# 开机自启

**语言：** [English](Autostart) · **简体中文**

想在图形登录后就看到浮层？先在自己的 Wayland 会话里手动试用，再从下面**选一种**适合桌面的启动方式。安装器不会启用自启动或授予设备权限。除了系统允许读取设备，login1 还必须确认**采集进程本身**属于活动、未锁定的本地会话，且设备在该会话的 seat 上。不要用开机任务或 SSH 登录代替。

以下示例用 `--xdg` 读取与桌面菜单相同的配置（`$XDG_CONFIG_HOME/seekey/config.ini`，通常为 `~/.config/seekey/config.ini`）。不带选项时只在工作目录找 `seekey.ini`，没有就使用内置默认值。

桌面的 `PATH` 不一定和终端相同；若找不到 `seekey`，请把启动项中的命令换成二进制的绝对路径。不要指望 desktop 文件能展开 `~` 或加载 shell 配置。

## 支持 XDG 自启动的桌面（如 GNOME、KDE Plasma）

创建 `$XDG_CONFIG_HOME/autostart/seekey.desktop`（通常是 `~/.config/autostart/seekey.desktop`）：

```ini
[Desktop Entry]
Type=Application
Name=Seekey
Comment=Keyboard visualizer overlay for Wayland
Exec=seekey --xdg
Terminal=false
Categories=Utility;
X-GNOME-Autostart-enabled=true
```

## Hyprland

使用 Lua 配置时，在 `~/.config/hypr/hyprland.lua` 里监听 [`hyprland.start` 事件](https://wiki.hypr.land/configuring/core/autostart/)：

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("seekey --xdg")
end)
```

如果仍使用 **hyprlang** 格式（`~/.config/hypr/hyprland.conf`），则用对应语法：

```ini
exec-once = seekey --xdg
```

## Sway

加到 `~/.config/sway/config`：

```
exec seekey --xdg
```

## niri

加到 `~/.config/niri/config.kdl`：

```kdl
spawn-at-startup "seekey" "--xdg"
```

## river-classic（`riverctl`）

加到 `~/.config/river/init`：

```sh
riverctl spawn 'seekey --xdg'
```

## Wayfire

加到 `~/.config/wayfire.ini`：

```ini
[autostart]
seekey = seekey --xdg
```

## labwc

加到 `~/.config/labwc/autostart`（加可执行权限）：

```sh
#!/bin/sh
seekey --xdg &
```

## 能用 systemd 用户服务吗？

优先用上面的桌面或合成器启动项。用户服务即使有正确的显示环境，也可能并不属于你的登录会话。`After=graphical-session.target` 或手动设置 `XDG_SESSION_ID` 都不能让 login1 把进程归到该会话。只有桌面确实在获准的会话内启动进程、提供显示环境和私有运行时目录，并在注销时停止服务，才使用用户服务。不要把常驻浮层挂到 `default.target`。

## 启动时传配置 / 参数

把支持的命令行参数追加到同一个启动命令即可，见[配置](Configuration.zh-CN)。例如，在 XDG 桌面自启动项中：

```ini
Exec=seekey --xdg --typing-display off
```

`off` 隐藏能输入字符的键，包括 `Ctrl+A` 里的 `A`；`Ctrl+F2` 等非文本快捷键和其他操作仍可能显示。如果不能暴露任何活动，就不要让浮层随登录启动。
