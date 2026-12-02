# 问题排查

**语言：** [English](Troubleshooting) · **简体中文**

预览正常，真实浮层却不显示？气泡跑错屏幕，或者颜色没变？按下面的顺序排查 [v0.3.3](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.3)；不必录制真实按键。

## 第一次运行没有气泡

1. **先试样例。** 从桌面会话打开 `seekey --xdg --config-gui`。没有真实浮层时，编辑器可以在不读取设备的情况下显示合成输入。如果样例正常，启动真实浮层才没内容，就核对以下两项。
2. **确认是从哪里启动的。** 在自己的图形登录会话用桌面账号运行 Seekey，不要通过 `sudo`、SSH 或开机任务启动。可以在该会话的终端查看元数据，无需捕获输入：

   ```sh
   id -u
   loginctl show-session self -p User -p Seat -p Active -p Remote -p LockedHint
   ```

   `User` 应与当前 UID 一致；应有明确的 seat，且 `Active=yes`、`Remote=no`、`LockedHint=no`。若 `self` 无法解析，用 `loginctl list-sessions` 找到图形会话，再按 ID 查询。这些信息描述的是终端会话，不是从别处启动的浮层。**采集进程本身**必须属于经验证的会话；单独设置 `XDG_SESSION_ID` 并不能补上这项授权。终端能运行、登录后自启动却不行时，见[登录自启动](Autostart.zh-CN)。
3. **核对键盘的访问权限与 seat。** 把 `eventN` 换成键盘实际使用的节点，查看 ACL 和设备属性：

   ```sh
   getfacl /dev/input/eventN
   udevadm info --query=property --name=/dev/input/eventN
   ```

   该节点须对当前用户可读，已被 udev 初始化为输入设备，且属于已确认的会话 seat。已初始化的输入设备没有 `ID_SEAT` 时按 `seat0` 处理。Seekey v0.3.3 不授予设备权限。如果系统不允许读取，可以继续用预览，或向管理员核对本机策略；不要为了显示气泡而放宽设备权限。清理旧版规则请看[安装](Installation.zh-CN)。
4. **看看设置本来会显示什么。** Bongo Cat 会替换气泡，鼠标显示默认关闭。`typing-display=off` 会隐藏能输入字符的键，包括 `Ctrl+A` 里的 `A`；`masked` 会改用固定标签。`Ctrl+F2` 这样的非文本快捷键仍可能显示在气泡中。连操作痕迹都不能显示时，就停止浮层。

## 重插键盘或扩展坞后输入停止

用上面的命令核对**新节点**的 ACL 和 seat。Seekey 通常会自动发现设备和权限变化；只有 `/dev/input` 目录监视失效时才会约每五秒重试。

如果 udev 的 seat 监视器失效，Seekey 会暂停采集，不会读取无法验证的设备。udev 恢复后，重新激活会话或按原配置重启浮层。桌面向 login1 报告锁屏也会清除待处理输入、可见气泡和猫的按键状态，这是预期行为。

## 配置改动没生效

检查时使用**与启动入口相同的配置选择参数**。下面两条分别查看桌面入口所用的 XDG 配置、校验源码仓库中已有的示例：

```sh
seekey --xdg --print-config
./seekey --config seekey.ini.example --validate-config
```

这两条命令都不会启动输入读取器。如果打印出的路径并不是刚改的文件，按[配置查找顺序](Configuration.zh-CN#配置从哪来)检查启动方式。若配置因为是链接而被拒绝，请选用没有其他硬链接的普通文件。

路径正确的话，**保存后用同一份设置停止、再启动浮层**。可以用编辑器的“停止／启动”，也可以通过原入口重开。动态配色和更严格的打字隐私可以实时生效。**已保存**只代表写盘成功，不代表浮层已确认新的隐私设置。没有确认时，在输入敏感内容前先停止浮层，再用预期配置重启。见[配置](Configuration.zh-CN)和[图形编辑器](GUI-Editor.zh-CN)。

## 拼接文字与键盘布局不一致

Seekey 读的是 evdev 键码，不是 XKB 或输入法最终提交的文字。内置美式映射可能和应用收到的字符不同，Bongo 的 105 键图也使用固定的美式字样。Fn 图标不对时，要区分上报的动作码和普通 F1–F24 键：Seekey 不猜厂商定义，固件不发送的动作也无法显示。见[主题与图标](Themes-and-Icons.zh-CN)。

## Matugen 颜色没生效

在**启动程序的环境中**核对路径：先看 `--matugen PATH`，没有时用非空 `MATUGEN_COLORS`，否则用 `${XDG_CACHE_HOME:-$HOME/.cache}/matugen/colors.json`。缓存基目录是二选一，不会依次找两个位置。显式 `--matugen` 文件不可用会导致启动失败；隐式选择的文件缺失时静默，损坏则警告。

使用 `theme=matugen` 或 `@matugen:` 颜色引用；手写固定色不会变化。气泡监视选定的文件，更新失败时保留上一组有效颜色，不必每次换壁纸都重启。输出完整的原生 JSON（含 v4）或支持的平铺格式，最好先写入同目录的临时文件，成功后再重命名替换。仍显示静态配色时，检查 `primary_container`/`on_primary_container` 是否成对，或是否有完整的 `surface`/`on_surface`。见 [Matugen 集成](Matugen-Integration.zh-CN)。

## 降级窗口、显示器不对或气泡没有玻璃效果

- **窗口定位：** 先看启动提示中的后端和 layer-shell 失败原因。原生 GNOME 没有 layer-shell；Wayland 下的 KWin 可以支持。检查 GTK 是否走 Wayland、`gtk4-layer-shell` 是否可用，以及 `layer-shell` 设置。`auto` 可以降级为普通透明窗口；`off` 是主动降级；`required` 会让真实浮层报错退出而不降级。自定义构建还要注意将 `gtk4-layer-shell` 链接在 GTK4 前面。见[合成器兼容性](Compositor-Compatibility.zh-CN)。
- **显示器：** 普通窗口可以对齐内部内容，但窗口本身由合成器定位。使用 layer-shell 时检查边距、对齐和记住的输出是否仍在。TUI 的 `W` 只忘记显示器，不会固定到当前聚焦输出；不要为此删整份状态文件。见[窗口位置](Window-Position.zh-CN)。
- **材质：** 能用 layer-shell 锚定不等于能画光学材质。普通 niri、普通窗口及 Bongo 模式不提供 StackLife 气泡；即使用补丁版 niri，关闭光学材质、高对比度或节能模式也会保留平面效果。`key-radius=auto` 是胶囊；手动设 `0..80` 只控制平面路径。见 [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN)。
- **背景不透明或点击不穿透：** 当前 Seekey 移除 GTK 通用的 `background` 类，并在窗口映射后设置空输入区域。检查是否有针对浮层的自定义 CSS，或上面叠着另一个窗口。参见最初的 [GTK 主题问题报告](https://github.com/Nakanomk/Seekey/discussions/2)。

## 编辑器或构建问题

`--config-gui` 优先使用真正的 fuzzel（1.11 或更新）；没有可用的 fuzzel 时会使用内置 GTK 菜单，后者和 fuzzel 主题不同是正常的。不可用的 Matugen 项在 fuzzel 中隐藏，在 GTK 中禁用。ncurses 编辑器乱码时，核对终端的 `$TERM` 和 terminfo 是否匹配实际终端。缺少开发包或构建工具时，见[从源码构建](Build-from-Source.zh-CN)。

如果 Seekey 提示 `XDG_RUNTIME_DIR` 缺失或不安全，请从自己的图形会话启动，并使用该会话里属于自己的私有运行时目录。不要给浮层或编辑器指定 `/tmp` 或共享目录。

## 还是卡住

提交 [issue](https://github.com/Nakanomk/Seekey/issues) 时，说明安装来源或提交、合成器和图形后端、选择配置的参数，以及预期与实际表现。只提供脱敏后的相关报错或设置，不要附真实按键、`--debug-input` 日志、个人路径或桌面截图。[测试用例](Testing.zh-CN)可以用合成事件复现输入与渲染问题。
