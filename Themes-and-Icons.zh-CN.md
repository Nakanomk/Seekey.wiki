# 主题与图标

**语言：** [English](Themes-and-Icons) · **简体中文**

## 内置主题

在 `[general]` 里把 `theme` 设成下面之一：

`default` · `light` · `nord` · `dracula` · `catppuccin` · `monokai` · `matugen`

主题同时设置普通气泡的文字、填充、描边和阴影，以及空闲占位气泡的文字、填充和描边。在 `[style]` 中单独指定的字段会覆盖预设；不写或注释掉就会继承主题。

### 气泡材质与配色

`[style]` 的 `key-radius=auto` 让平面和玻璃气泡都随高度变成胶囊。需要固定**平面**圆角时可设 `0..80`，其中 `0` 为方角；光学透镜仍保持胶囊形状。

`liquid-glass=true` 只是请求光学材质，不会给普通 GTK 窗口加一层模糊。只有打过补丁的 niri 在气泡模式并启用 layer-shell 时才能提供这种材质；原版 niri 和其他合成器保留平面主题。条件和降级情况见 [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN)。

`swap-accent-edge=true` 会在绘制时对调普通气泡和占位气泡各自的填充色与描边色。玻璃随之改变着色，但两道边缘光、文字颜色和原始色板不变。默认 `false` 时的颜色角色如下：

| 主题 | 强调色（填充） | 边缘色 |
|---|---|---|
| `default` / `light` | 炭黑 / 近白 | 半透明白 / 灰 |
| `nord` | `#88c0d0` | `#5e81ac` |
| `dracula` | `#bd93f9` | `#6272a4` |
| `catppuccin` | `#cba6f7` | `#7f849c` |
| `monokai` | `#a6e22e` | `#75715e` |
| `matugen` | `primary_container` | `outline`（占位气泡为 `outline_variant`） |

Matugen 文字使用 `on_primary_container`；缺少配套角色时先尝试
`surface` / `on_surface`，再回退到默认色板。

![测试背景上的平面胶囊气泡](https://raw.githubusercontent.com/Nakanomk/Seekey/main/docs/images/bubbles-flat.png)

*私有测试背景与合成输入下的平面渲染。*

## 自定义颜色

`[style]` 里的任何颜色键接受 GTK CSS 颜色值。`background` 控制普通按键/打字气泡的填充色；浮层窗口本身仍然透明。

```ini
[style]
foreground=#f7f7f2
background=alpha(#111318, 0.86)
border-color=alpha(#ffffff, 0.18)
shadow=0 7px 22px rgba(0, 0, 0, 0.30)
```

可接受的形式：`#rrggbb`、命名 CSS 颜色（如 `red`）、`rgba(...)` 或 `alpha(#rrggbb, 0.86)`。在 TUI 中选中 `background`，按 Enter 后再按 `c` 即可输入颜色。要跟随壁纸变色，用 `@matugen:<role>`，见 [Matugen 集成](Matugen-Integration.zh-CN)。

## 自定义按键图标

在 `[icons]` 段填写可读键名或对应的 evdev `KEY_*` 别名。值就是要显示的文字或字形，不要加引号。最多可覆盖 64 项。

```ini
[icons]
Backspace=⌫
Enter=↵
Space=␣
Tab=↹
Esc=⎋
Delete=⌦
Up=⬆
Down=⬇
Left=⬅
Right=➡
Brightness Up=☀+
KEY_KBDILLUMUP=Kbd+
```

可读键名包括 `Backspace`、`Caps Lock`、`Page Up`、`AltGr`、方向键、F 键、小键盘键（如 `Num +`）、媒体键（如 `Volume Down`）和编辑键（如 `Undo`）。完整列表见[按键名称及内置图标](https://github.com/Nakanomk/Seekey/blob/main/src/keynames.c)。

笔记本快捷键按 Linux 上报的功能显示：例如加音量显示 `♪+`，麦克风静音显示 `🎙︎×`。
在 `[icons]` 中可以使用功能名（`Brightness Up=SUN+`）或 evdev 键名
（`KEY_KBDILLUMUP=Kbd+`）。明确上报的 `Fn+F1` 显示为 `Fn + F1`；普通 F1–F24 仍按原键名显示，
不猜测厂商的 Fn 映射。完全由固件处理、没有上报按键事件的快捷键无法显示。

![按实际动作显示的快捷键图标示例](https://raw.githubusercontent.com/Nakanomk/Seekey/main/docs/images/fn-shortcuts.png)

*由合成输入渲染的动作图标，不是某款笔记本的 Fn 键位表。*

## 从 TUI 选主题

在 `seekey --config-tui` 里选中 `theme`，按 Enter 选择预设。编辑器用合成输入预览待保存的外观；保存并重新启动真实浮层才会应用新预设。这和运行中更新调色板文件是两回事。见 [TUI 编辑器](TUI-Editor.zh-CN)。
