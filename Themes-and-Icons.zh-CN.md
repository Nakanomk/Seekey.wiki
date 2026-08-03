# 主题与图标

**语言：** [English](Themes-and-Icons) · **简体中文**

## 内置主题

在 `[general]` 里把 `theme` 设成下面之一：

`default` · `light` · `nord` · `dracula` · `catppuccin` · `monokai` · `matugen`

一个主题一次设七个颜色：foreground、background、border、shadow 和三个 placeholder 颜色。`[style]` 里的单个颜色键**覆盖**预设——不写某个键（或注释掉）就回退到预设值。

### 完整色板

| 主题 | foreground | background | border | shadow |
|---|---|---|---|---|
| `default` | `#f7f7f2` | `alpha(#111318, 0.86)` | `alpha(#ffffff, 0.18)` | `0 7px 22px alpha(#000000, 0.30)` |
| `light` | `#1a1a2e` | `alpha(#fafafa, 0.90)` | `alpha(#cccccc, 0.40)` | `0 7px 22px alpha(#000000, 0.12)` |
| `nord` | `#eceff4` | `alpha(#5e81ac, 0.92)` | `alpha(#88c0d0, 0.72)` | `0 7px 22px alpha(#000000, 0.38)` |
| `dracula` | `#f8f8f2` | `alpha(#6272a4, 0.92)` | `alpha(#bd93f9, 0.72)` | `0 7px 22px alpha(#000000, 0.38)` |
| `catppuccin` | `#f5e0dc` | `alpha(#585b70, 0.94)` | `alpha(#cba6f7, 0.72)` | `0 7px 22px alpha(#000000, 0.38)` |
| `monokai` | `#f8f8f2` | `alpha(#75715e, 0.94)` | `alpha(#a6e22e, 0.72)` | `0 7px 22px alpha(#000000, 0.38)` |
| `matugen` | `@matugen:on_surface` | `@matugen:surface@0.86` | `@matugen:outline@0.45` | `0 7px 22px alpha(#000000, 0.30)` |

| 主题 | placeholder-fg | placeholder-bg | placeholder-border |
|---|---|---|---|
| `default` | `alpha(#f7f7f2, 0.74)` | `alpha(#111318, 0.56)` | `alpha(#ffffff, 0.14)` |
| `light` | `alpha(#1a1a2e, 0.60)` | `alpha(#e8e8e8, 0.70)` | `alpha(#bbbbbb, 0.35)` |
| `nord` | `alpha(#d8dee9, 0.70)` | `alpha(#5e81ac, 0.62)` | `alpha(#88c0d0, 0.52)` |
| `dracula` | `alpha(#f8f8f2, 0.70)` | `alpha(#6272a4, 0.62)` | `alpha(#bd93f9, 0.52)` |
| `catppuccin` | `alpha(#cdd6f4, 0.72)` | `alpha(#585b70, 0.64)` | `alpha(#cba6f7, 0.52)` |
| `monokai` | `alpha(#f8f8f2, 0.72)` | `alpha(#75715e, 0.64)` | `alpha(#a6e22e, 0.52)` |
| `matugen` | `@matugen:on_surface@0.74` | `@matugen:surface@0.56` | `@matugen:outline_variant@0.65` |

`matugen` 预设从 `colors.json` 解析这些角色。文件或角色缺失时，会在生成 GTK
CSS 前回退到静态 `default` 色板。

## 自定义颜色

`[style]` 里的任何颜色键接受 GTK CSS 颜色值。`background` 控制普通按键/打字气泡的填充色；浮层窗口本身仍然透明。

```ini
[style]
foreground=#f7f7f2
background=alpha(#111318, 0.86)      # 带 alpha 的 hex
border-color=alpha(#ffffff, 0.18)
shadow=0 7px 22px rgba(0, 0, 0, 0.30)   # 完整 CSS box-shadow
```

可接受的形式：`#rrggbb`、命名 CSS 颜色（`red`、`white`、…）、`rgba(...)`、或 `alpha(#rrggbb, 0.86)`。在 TUI 中选中 `background`，按 Enter 后再按 `c` 即可输入这些值。要跟随壁纸变色，用 `@matugen:<role>`（见 [[Matugen-Integration.zh-CN]]）。

## 自定义按键图标

在 `[icons]` 段覆盖某个按键显示的字形。键名匹配气泡标签。最多 64 个覆盖。

```ini
[icons]
Backspace=⌫
Enter=↵
Space="␣"
Tab="↹"
Esc="⎋"
Delete="⌦"
Up="⬆"
Down="⬇"
Left="⬅"
Right="➡"
```

无覆盖时使用的内置默认标签包括可读名称，如 `Backspace`、`Enter`、`Space`、`Tab`、`Esc`、`Delete`、`Caps Lock`、`Num Lock`、`Page Up`、`Volume Up`、`Super`、`AltGr`、方向键、F 键、小键盘键（`Num 7`、`Num +`、…）、媒体键（`Mute`、`Volume Down`、…）、编辑键（`Copy`、`Paste`、`Undo`、`Cut`、…）。完整表见 `src/keynames.c`。

## 从 TUI 选主题

`./seekey --config-tui` 里 `theme` 字段是 `TUI_CHOICE`——按 `Enter` 打开列表选择器实时选预设。见 [[TUI-Editor.zh-CN]]。
