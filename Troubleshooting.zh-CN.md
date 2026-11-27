# 问题排查

**语言：** [English](Troubleshooting) · **简体中文**

常见问题和修复。

## 第一次运行没有气泡

**原因：** seekey 无法读取 `/dev/input/event*`；普通进程通常不能访问这些节点。

**修复（推荐）：** 运行安装脚本。它会通过 udev 为当前本地登录会话授予 ACL，
不需要持久的组成员资格：

```sh
./install.sh
```

ACL 通常立即生效。如果安装器提示系统不支持 `uaccess`，再使用权限更宽的兼容
回退，然后注销并重新登录：

```sh
./install.sh --input-group
```

**手动修复：** 安装仓库中的规则并重新加载输入设备：

```sh
sudo install -Dm644 data/70-seekey-input.rules \
  /etc/udev/rules.d/70-seekey-input.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=input
```

规则为不使用 logind 的系统保留了 `input` 组与 `0660` 模式，但加入该组应当是
显式回退：任何组成员都能读取全部键盘和鼠标事件。

**快速检查**（seekey 到底有没有收到输入？）：

```sh
./seekey --debug-input
```

会把每个原始 evdev 事件打到 stderr。有事件但没气泡，就是渲染/合成器问题（往下看）。没事件，就是权限问题（或者没检测到键盘——检查设备有没有键盘按键）。

## 重插键盘或扩展坞后输入停止

Seekey 会监视 `/dev/input`，自动移除断开的设备并打开替换后的事件节点；五秒一次
的兜底扫描用于补上漏掉的文件系统通知。运行 `./seekey --debug-input` 可以确认新设备
是否已被发现。如果它反复因为 `Permission denied` 被跳过，请重新加载 udev
规则；使用 `--input-group` 回退时，还要在组成员资格变化后注销并重新登录。

即使启动时没有任何可读键盘，Seekey 也会保留占位气泡并继续监视、扫描
`/dev/input`。修好权限或接入键盘即可恢复，不需要重启浮层。

## 启动时 "using fallback window" 提示

当合成器不支持 layer-shell、相关库不可用，或明确禁用了它时，Seekey 会打印：

```
seekey: using fallback window: <reason>
seekey: NOTE: layer-shell is not active; the compositor controls window placement.
seekey:       Edge anchoring (style.align / margin / margin-horizontal) and saved monitor selection are unavailable.
```

在非 layer-shell 桌面上这是**预期行为**。浮层照样能用，只是变成了飘浮透明窗口而不是边缘锚定层。可用的定位方法及桌面限制见 [[Window-Position.zh-CN#在-gnome--kde-上固定窗口降级模式]]。

即使合成器支持该协议，设置 `layer-shell=off` 也会主动降级。提示是在说明当前模式，不代表渲染失败。

## 有气泡但位置 / 显示器不对

- layer-shell 合成器上，位置由 `style.align`、`general.margin`、`general.margin-horizontal` 决定。见 [[Window-Position.zh-CN]]。
- 多显示器时，seekey 会把上次所在的显示器记在 `~/.local/state/seekey/window.ini`。清除：

  ```sh
  rm ~/.local/state/seekey/window.ini
  ```

  或在 `--config-tui` 里按 `W`。

## `gtk_layer_init_for_window()` 失败 / layer-shell 不工作

通常意味着 gtk4-layer-shell 的静态构造函数跑晚了。Makefile 把 `gtk4-layer-shell` 链接在 **GTK4 之前**来避免这个。如果你手动编译用了自定义链接顺序，确保 gtk4-layer-shell 在 gtk4 之前。pc 文件名为 `gtk4-layer-shell-0.pc` 的发行版，Makefile 会自动探测两个名字。

原生 GNOME 不支持 layer-shell，但 Wayland 下的 KDE Plasma 支持。在 KDE 上，
请检查 `gtk4-layer-shell` 是否已安装，以及 `layer-shell` 是否被设为 `off`。
可用 `--layer-shell required` 让初始化失败明确报错，而不是继续降级运行。
详见 [[Compositor-Compatibility.zh-CN]]。

## GTK 主题导致浮层背景不透明

匹配 `window.background` 的主题或用户 CSS 可能在浮层后绘制不透明矩形。
Seekey 现在会从浮层窗口移除 GTK 的通用 `background` 类，保留自身的透明样式。
普通 GTK 窗口仍沿用主题。

如果安装的版本还不含此修复，请从更新后的源码重新构建并重启 Seekey。
问题报告和修复建议来自
[reivigloss9 的 Discussion #2](https://github.com/Nakanomk/Seekey/discussions/2)。

## 点击不穿透

浮层设了空输入区域实现点击穿透。如果下面的东西收不到点击：

- 确认上面没有另一个浮层。
- 降级模式（非 layer-shell）下，确认那个窗口确实是 seekey 的，不是别的透明窗口。

点击穿透在两种模式下设计上是一样的。

## `--config-tui` 显示乱 / 没颜色

TUI 用 ncurses。如果没颜色或乱码，可能是你的 `$TERM` 没声明颜色。试试 `TERM=xterm-256color ./seekey --config-tui`。

## 配置改动没生效

- seekey **启动时**读配置。改完重启：`pkill seekey && ./seekey &`。
- 确认实际加载的是哪个文件：`./seekey --print-config` 顶部打印来源路径。
- 记住查找顺序：`--config <path>` → `--xdg` 配置 → `<cwd>/seekey.ini` →
  默认值。只有使用 `--xdg` 才会读取用户配置。见 [[Configuration.zh-CN]]。

## 拼接文字与键盘布局不一致

Seekey 收到的是物理 evdev 键码，不是合成器或输入法最终提交的文字。当前文字
拼接使用内置美式键位映射。非美式布局下的按键名、修饰键和快捷键组合仍然可用，
但 AZERTY、Dvorak、自定义 XKB 布局或输入法下的字母和符号可能不同。不适合显示
精确拼接文字时，请使用 `typing-display=masked` 或 `off`。

## Matugen 颜色没生效

- seekey 不监视 JSON。重跑 `matugen`，然后**重启** seekey。见 [[Matugen-Integration.zh-CN]]。
- 检查路径：`--matugen <path>` > `$MATUGEN_COLORS` > `$XDG_CACHE_HOME/matugen/colors.json` > `~/.cache/matugen/colors.json`。
- 未知角色会使用当前主题的静态回退色；若结果看起来像默认主题，请检查
  `colors.json` 中的角色名。

## 编译失败：找不到包

```sh
make
# ... Package gtk4 was not found ...
```

按你的发行版装依赖——见 [[Build-from-Source.zh-CN#1-安装依赖]]。或直接跑 `./install.sh`，它帮你装依赖。

## 还是卡住

开 debug 看发生了什么：

```sh
./seekey --debug-input        # 原始 evdev 事件打到 stderr
./seekey --print-config       # 生效配置 + 来源路径
./seekey --validate-config    # 检查配置问题
```

觉得是 bug 的话，去 <https://github.com/Nakanomk/Seekey/issues> 开个 issue，附上 `./seekey --print-config` 的输出、你的合成器、以及你期望 vs 实际发生的。
