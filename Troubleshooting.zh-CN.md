# 问题排查

**语言：** [English](Troubleshooting) · **简体中文**

本页针对当前 `main`，最新正式版 [v0.3.1](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.1) 不一定包含这些行为。先查状态和配置，**不要先录制真实按键**。

## 第一次运行没有气泡

1. **先确认会话，不只看文件权限。** 从实际图形登录会话以桌面用户启动 Seekey，不要通过 sudo 或 SSH。可在该会话的终端查看元数据，无需捕获输入：

   ```sh
   id -u
   loginctl show-session self -p User -p Seat -p Active -p Remote -p LockedHint
   ```

   `User` 应与当前 UID 一致；应当有明确的 seat，且 `Active=yes`、`Remote=no`、`LockedHint=no`。若 `self` 无法解析，可用 `loginctl list-sessions` 找到图形会话，再用其 ID 查询。这些信息描述的是终端会话，不能证明从别处启动的浮层就在这个会话中。login1 无法确认浮层所属的本地会话时，Seekey 不读取输入。桌面须向 login1 报告锁屏；Seekey 不识别密码框或未报告的锁屏。
2. **再查这个 seat 上的设备。** 用 `getfacl /dev/input/eventN` 查看实际键盘节点的 ACL，用 `udevadm info --query=property --name=/dev/input/eventN` 查看元数据（替换 `eventN`）。节点须对当前用户可读，udev 已将其初始化为输入设备，且归属已核实的 seat。已初始化的输入设备没有 `ID_SEAT` 时才按 `seat0` 处理。优先使用[安装说明](Installation.zh-CN)中的 `uaccess` 规则。`--input-group` 回退会让组成员运行的其他程序也获得广泛、持久的设备读取权，不能绕过 Seekey 的会话或 seat 校验。
3. **核对当前模式应当显示什么。** `visual-mode=bongocat` 显示猫而不是气泡，`show-mouse` 默认关闭，`typing-display=off` 会隐藏普通打字。`masked` 显示固定标签，不计字数。两种隐私模式都仍可能显示明确的快捷键和非文本动作；连活动痕迹也不能暴露时应停止浮层。

## 重插键盘或扩展坞后输入停止

`/dev/input` 监视正常时，节点或权限变化会触发重新枚举，**不会每隔五秒扫描一次**。只有目录监视不可用或失效时，才约每五秒重试。热插拔后请核对**新节点**的 ACL 和 seat。即使启动时没有可读键盘，工作线程也能在收到变化通知后发现符合条件的设备。

目录监视失效和 **udev seat 监视器**失效不是一回事。后者失效时，线程会禁用输入、丢弃积压事件，不会在无法确认 seat 的情况下继续读取。先恢复 udev，再重新激活会话或按同一配置重启浮层。若 login1 撤销会话授权（例如桌面报告锁定），待处理输入、已显示气泡与猫的按下状态都会被清除，这是预期行为。

## 配置改动没生效

检查时使用**与启动入口相同的配置选择参数**。下面两条分别查看桌面入口所用的 XDG 配置、校验源码仓库中已有的示例：

```sh
seekey --xdg --print-config
./seekey --config seekey.ini.example --validate-config
```

两条命令都会在启动输入读取器前退出。`--config PATH` 优先；没有它时，`--xdg` 显式选择 XDG 文件。两者都没给时，只考虑工作目录下已有的 `seekey.ini`，否则使用内置默认值。XDG 文件缺失时启动会用默认值，不另找工作目录；校验则需要文件存在。显式 `--config` 指定不存在的文件时不能启动、打印或校验，但可以作为编辑器或初始化的保存目标。

只有**没有真实浮层**时，编辑器才通过合成子进程预览未保存的外观。多数设置保存后要用编辑器的“停止 / 启动”按相同文件重新启动，或通过原入口停止后重开。不要终止所有 Seekey 进程，也不要无意中换了选取配置的方式。动态配色和**更严格**的打字隐私可以实时生效。留意隐私提示的两部分：写盘成功不代表已确认运行状态；写盘失败也不会撤销已生效的收紧。如果状态未确认，先停浮层，确认保存的策略后再开；要放宽隐私一定要重启。见[配置](Configuration.zh-CN)和 [GUI 编辑器](GUI-Editor.zh-CN)。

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

## 还是卡住

提交 [issue](https://github.com/Nakanomk/Seekey/issues) 时，说明安装来源或提交、合成器和图形后端、选择配置的参数，以及预期与实际表现。只提供脱敏后的相关报错或设置，不要附真实按键、`--debug-input` 日志、个人路径或桌面截图。[测试用例](Testing.zh-CN)可以用合成事件复现输入与渲染问题。
