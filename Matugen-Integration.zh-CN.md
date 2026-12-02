# Matugen 集成

**语言：** [English](Matugen-Integration) · **简体中文**

Seekey 可以随壁纸更换调色板，不用重启。它直接读取 [Matugen](https://github.com/InioX/matugen) 导出的原生 JSON，不需要模板或后台 Matugen 服务，也不读取壁纸本身。

## 导出原生调色板

将下面的 Bash 脚本保存为 `palette.sh`。第一个参数是图片路径，第二个可选参数为 `dark` 或 `light`，如 `bash palette.sh wallpaper.jpg light`。Matugen 4.2.0 的 `--dry-run` 跳过模板、壁纸设置和命令，仍会把 `--json hex` 输出到标准输出。示例使用空的 Matugen 配置，自动选择源色，也不把图片路径写入 JSON。

```bash
#!/usr/bin/env bash
set -eu
image=${1:?Pass an image path}
mode=${2:-dark}
target=${MATUGEN_COLORS:-${XDG_CACHE_HOME:-$HOME/.cache}/matugen/colors.json}
dir=$(dirname -- "$target")
mkdir -p -- "$dir"
tmp=$(mktemp -- "$dir/.colors.XXXXXXXX")
trap 'rm -f -- "$tmp"' EXIT
matugen --config <(printf '[config]\n[templates]\n') --dry-run --json hex \
  --mode "$mode" --source-color-index 0 --include-image-in-json false \
  image "$image" > "$tmp"
mv -fT -- "$tmp" "$target"
```

临时文件与目标文件在同一目录，所以最后的重命名是原子替换。生成失败不会截断上一次的调色板。若向 Seekey 传了 `--matugen`，请把脚本的 `target` 改成相同路径。

## 已有模板怎么办？

也可以提供扁平的 `colors` 对象，以颜色字符串为值。例如用以下 Matugen 模板只导出需要的角色：

```json
{
  "colors": {
    "primary_container": "{{colors.primary_container.default.hex}}",
    "on_primary_container": "{{colors.on_primary_container.default.hex}}",
    "surface": "{{colors.surface.default.hex}}",
    "on_surface": "{{colors.on_surface.default.hex}}",
    "outline": "{{colors.outline.default.hex}}",
    "outline_variant": "{{colors.outline_variant.default.hex}}"
  }
}
```

Seekey 应读取渲染后的 JSON，而不是模板文本。壁纸钩子同样应先写入目标目录中的临时文件，成功后才重命名，不要向正在使用的文件直接重定向输出。

v4 原生 JSON 把每个方案的色值放在嵌套的 `color` 字符串里，例如 `colors.surface.default.color`；旧版则直接给出字符串。有分支时优先选非 null 的 `default`，否则按根对象的 `mode`（`light` 或 `dark`）、布尔值 `is_dark_mode`、最后 `dark` 的顺序确定。按方案分组的 `colors.default` / `colors.<mode>` 也可以。

## 用法

当 `colors.json` 可用时，可直接在 GUI 根菜单选择 **使用 Matugen 配色**。
GUI/TUI 的主题选择器中也有 `matugen` 预设，命令行可使用
`--theme matugen`。

设置 `[general] theme=matugen` 即可使用配套色板。普通气泡用 `primary_container` 填充，文字用 `on_primary_container`；两者缺一时尝试完整的 `surface` / `on_surface`，再回退到静态默认色。普通描边用 `outline`，占位气泡描边用 `outline_variant`。

也可以保留其他预设，只为想要跟随壁纸的字段单独引用角色：

```ini
[style]
foreground=@matugen:on_primary_container
background=@matugen:primary_container@0.94
border-color=@matugen:outline@0.72
placeholder-foreground=@matugen:on_primary_container
```

`@matugen:<role>` 语法会被解析成 matugen `colors.json` 里的 hex 值。可选的 `@<float>` 后缀把结果包进 `alpha(<hex>, <float>)`：

```text
@matugen:surface         → #1a1a1a
@matugen:surface@0.86    → alpha(#1a1a1a, 0.86)
@matugen:missing_key     → 渲染前使用静态主题回退色
```

解析器会保留未知角色；渲染前 Seekey 会把仍未解析的颜色引用替换为当前
主题的静态回退颜色，因此不完整或写错的调色板不会生成无效 GTK CSS。

GUI/TUI 保存时会保留原始 `@matugen:` 引用，而不是写入当时解析出的 hex。
即使编辑器打开期间 `colors.json` 发生变化，或把配置另存到新路径，引用仍会
保持动态；在编辑器里手动改过的颜色则会按预期保存成静态覆盖。

## seekey 去哪找 `colors.json`

Seekey **只选一个路径**，不会逐项查找存在的文件：

1. 命令行的 `--matugen PATH`。
2. 否则使用非空环境变量 `MATUGEN_COLORS`。
3. 否则在非空的 `XDG_CACHE_HOME` 下取 `matugen/colors.json`；该变量为空或未设置时，基目录才是 `~/.cache`。XDG 路径下缺文件不会触发第二次查找。

显式命令行路径也会传给 GUI/TUI 的预览，以及 GUI 中通过**启动按键浮层**
创建的进程。

## 换壁纸后重新加载

气泡模式使用 Matugen 预设或 `@matugen:` 引用时，真实浮层与合成预览都会监听所选文件。换成有效调色板后，已有平面或玻璃气泡随之变色。重新加载失败则保留上一次有效颜色；手填的固定颜色不会改变。壁纸钩子不必结束浮层进程，也不必重新启动它。

## JSON 加载失败

启动时，隐式调色板缺失不会提示，格式损坏则会警告，两种情况都回退到静态色。显式 `--matugen PATH` 不可用则会导致正常启动失败。只读取现成的调色板时无需安装 Matugen。填充与描边的交换见[主题与图标](Themes-and-Icons.zh-CN)。
