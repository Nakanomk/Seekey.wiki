# 配置项参考

**语言：** [English](Configuration-Reference) · **简体中文**

默认值来自[配置实现](https://github.com/Nakanomk/Seekey/blob/main/src/config.c)，并非[带注释的示例](https://github.com/Nakanomk/Seekey/blob/main/seekey.ini.example)中每个值都是默认值。用 `#` 单独写一行注释。布尔值是 `true` / `false`；颜色可用 `#rrggbb`、命名色或 `alpha(#rrggbb, 0.86)` 等 GTK CSS 值。

## `[general]`

### 常用

| 键 | 类型 | 范围 | 默认值 | 含义 |
|---|---|---|---|---|
| `duration-ms` | uint | 100–10000 | `1200` | 气泡可见多久（毫秒）|
| `typing-idle-ms` | uint | 100–5000 | `650` | 下一个字符开新文字气泡前的停顿 |
| `typing-display` | choice | `full` / `masked` / `off` | `full` | 显示输入文字、改用固定标签，或隐藏能输入字符的键。两种隐私模式都保护 `Ctrl+A` 里的 `A`，仍可显示 `Ctrl+F2`。见[输入文字隐私](Configuration.zh-CN#输入文字隐私)。 |
| `visual-mode` | choice | `bubbles` / `bongocat` | `bubbles` | 按键气泡，或固定物理键盘与猫爪 |
| `fade-ms` | uint | 0–3000 | `180` | 淡出时长（0 = 无淡出，立即消失）|
| `margin` | uint | 0–1000 | `0`* | layer-shell 模式下的底边距（像素）|
| `margin-horizontal` | uint | 0–1000 | `0` | 侧边距（`align=center` 时忽略）|
| `max-items` | uint | 1–20 | `5` | 同时最多气泡数；超出的旧气泡被裁掉 |
| `layer-shell` | choice | `auto` / `required` / `off` | `auto` | layer-shell 模式（见 [[Compositor-Compatibility.zh-CN]]）|
| `theme` | string | 预设名 | `default` | 内置主题（见 [[Themes-and-Icons.zh-CN]]）|
| `merge-repeats` | bool | — | `true` | 重复相同气泡堆成 "x3" |
| `merge-modifiers` | bool | — | `true` | 有更多按键到来时扩展修饰键气泡 |
| `show-mouse` | bool | — | `false` | 将鼠标点击、滚轮以及触控板按压、轻点和滚动显示成气泡；不显示指针移动 |

\* 代码默认值是 `0`；`seekey.ini.example` 建议 `96` 这个合理值。按需设置，避开你的 dock / 任务栏。

### 窗口（仅降级模式）

layer-shell 不可用或被关闭时，这两项控制普通窗口尺寸。KWin Wayland 可以支持 layer-shell。

| 键 | 类型 | 范围 | 默认值 | 含义 |
|---|---|---|---|---|
| `window-width` | uint | 240–3000 | `720` | 降级窗口宽度（像素）|
| `window-height` | uint | 80–1000 | `160` | 降级窗口高度（像素）|

## `[style]`

### 布局

| 键 | 类型 | 范围 | 默认值 | 含义 |
|---|---|---|---|---|
| `align` | choice | `left` / `center` / `right` | `right` | 气泡行对齐 |
| `disappear` | choice | `instant` / `fade` | `fade` | 气泡移除动画 |
| `spacing` | uint | 0–80 | `7` | 气泡间距（像素）|
| `overlay-padding` | uint | 0–80 | `12` | 浮层容器的内边距 |
| `bongo-height` | uint | 48–480 | `120` | `visual-mode=bongocat` 时猫的高度（逻辑像素）|
| `key-min-width` | uint | 0–300 | `0` | 气泡最小宽度（0 = 按内容）|

### 气泡外观

| 键 | 类型 | 范围 | 默认值 | 含义 |
|---|---|---|---|---|
| `liquid-glass` | bool | — | `true` | 为补丁 niri 的 layer-shell 气泡请求光学材质；没有协议、高对比度或节能时仍为平面。见 [niri 上的 StackLife](StackLife-on-niri.zh-CN)。|
| `swap-accent-edge` | bool | — | `false` | 交换普通／占位气泡的填充和描边，影响玻璃色调；不改文字、已存角色或两道光学边缘光 |
| `key-padding-x` | uint | 0–80 | `14` | 气泡内水平内边距 |
| `key-padding-y` | uint | 0–80 | `8` | 气泡内垂直内边距 |
| `key-radius` | `auto` 或整数 | `auto`、0–80 | `auto` | 默认与玻璃共用胶囊轮廓；数字指定平面气泡的固定像素半径，`0` 为直角。 |
| `key-border-width` | uint | 0–20 | `1` | 边框粗细 |
| `font-family` | string | 1–127 字节 | `inherit` | 气泡字体族；`inherit` 使用桌面 GTK 字体 |
| `key-font-px` | uint | 8–96 | `20` | 字号 |
| `key-font-weight` | uint | 100–1000 | `700` | 字重（CSS 数值）|
| `typing-max-width` | uint | 0–2000 | `480` | 打字气泡最大宽度；超出加 "…"（0 = 无上限）|

### 颜色（覆盖主题预设）

不写某个键（或注释掉）就回退到预设值。

| 键 | 类型 | 默认值（`default` 主题）| 含义 |
|---|---|---|---|
| `foreground` | color | `#f7f7f2` | 气泡文字色 |
| `background` | color | `alpha(#111318, 0.86)` | 气泡背景 |
| `border-color` | color | `alpha(#ffffff, 0.18)` | 气泡边框 |
| `shadow` | shadow | `0 7px 22px alpha(#000000, 0.30)` | GTK CSS box-shadow |
| `placeholder-text` | string | `Seekey` | 空闲占位气泡的文字 |
| `placeholder-foreground` | color | `alpha(#f7f7f2, 0.74)` | 占位文字色 |
| `placeholder-background` | color | `alpha(#111318, 0.56)` | 占位背景 |
| `placeholder-border-color` | color | `alpha(#ffffff, 0.14)` | 占位边框 |

任何颜色字段都能用 `@matugen:<role>` 或 `@matugen:<role>@<alpha>` —— 见 [[Matugen-Integration.zh-CN]]。

## `[icons]`（可选）

可用可读键名或对应的 evdev `KEY_*` 别名。Fn 行上的亮度、音量、媒体等图标以 Linux 实际上报的动作为准；不猜普通 F1–F24 的厂商用途，固件不发事件则不能显示。替换字形不加引号，移除覆盖即恢复内置显示。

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
Brightness Up=☀
KEY_MUTE=×
```

最多支持 64 个图标覆盖（`SEEKEY_MAX_ICON_OVERRIDES`）。

默认点击图标是鼠标轮廓；按下哪个键，就高亮**左键、右键或滚轮**。滚动时，
轮廓内的箭头指示方向。图形在键盘气泡的行高内绘制，不依赖图标字体。
若想换成文字，可在 `[icons]` 中设置 `LMB`、`RMB`、`MMB` 或
`Scroll↑` / `Scroll↓` / `Scroll←` / `Scroll→`。

触控板点击和滚动复用这些图标。Seekey 在独立的 libinput 上下文中识别轻点，
不会读取或修改桌面的轻点映射和自然滚动设置。

## 主题预设

| 主题 | foreground | background |
|---|---|---|
| `default` | `#f7f7f2` | `alpha(#111318, 0.86)` |
| `light` | `#1a1a2e` | `alpha(#fafafa, 0.90)` |
| `nord` | `#171d27` | `alpha(#88c0d0, 0.94)` |
| `dracula` | `#161220` | `alpha(#bd93f9, 0.94)` |
| `catppuccin` | `#181825` | `alpha(#cba6f7, 0.94)` |
| `monokai` | `#171910` | `alpha(#a6e22e, 0.94)` |
| `matugen` | `@matugen:on_primary_container` | `@matugen:primary_container@0.94` |

每个预设还设置了边框、阴影、占位颜色。完整色板和覆盖与预设的关系见 [[Themes-and-Icons.zh-CN]]。
