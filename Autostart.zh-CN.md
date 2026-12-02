# 开机自启

**语言：** [English](Autostart) · **简体中文**

安装器不会启用自启动。请在自己的 Wayland 图形会话中**只选一种**启动方式，不要用开机任务或 SSH 登录代替。读取真实输入除了要有设备读取权限，还需要 login1 确认当前用户的本地会话活动且未锁定，并校验设备所在的 seat。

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

前提是桌面已把用户服务管理器与图形会话集成：要等显示服务和会话总线可用后再启动，传入正确的 Wayland 与会话环境，并在会话结束时停止。`default.target` 可能早于图形登录，也可能在注销后继续运行；仅写 `After=graphical-session.target` 不会提供环境或确定可用的 seat。不能依赖这套集成时，直接使用上面的桌面或合成器启动方式。

## 启动时传配置 / 参数

把支持的命令行参数追加到同一个启动命令即可，见[配置](Configuration.zh-CN)。例如，在 XDG 桌面自启动项中：

```ini
Exec=seekey --xdg --typing-display off
```

`off` 隐藏普通字符，而非所有快捷键或非文本动作。如果不能暴露任何活动，就不要自启覆盖层。
