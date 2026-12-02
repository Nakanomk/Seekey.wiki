# 配置

**语言：** [English](Configuration) · **简体中文**

Seekey 读单个 INI 文件。设置也可以在命令行覆盖。大多数人只会动几个键。

## 配置从哪来

查找顺序（先匹配的优先）：

1. 命令行的 `--config <path>`（最高优先级）
2. `--xdg`：`$XDG_CONFIG_HOME/seekey/config.ini`，通常是
   `~/.config/seekey/config.ini`
3. `<cwd>/seekey.ini` —— 你运行 seekey 的目录下的项目级文件
4. 内置默认值（不读也不写文件）

指定 `--xdg` 即选定该路径，即使文件不存在；普通启动会使用默认值，不回头查找工作目录。没有隐式 XDG 回退。桌面入口传 `--xdg`，自启动也加上它即可共用配置。

普通运行、打印和校验时，显式传入的 `--config` 路径必须已经存在；路径写错会直接
报错，而不是悄悄使用默认值。`--init-config`、`--config-gui` 和 `--config-tui`
可以有意指向新路径，并在保存时创建它。没有选中任何文件时，`--validate-config`
同样会报错。

> 想一次性引导一个 XDG 配置？`./seekey --init-config --xdg` 会写一次 `~/.config/seekey/config.ini`。

## 管理配置文件

```sh
./seekey --print-config         # 显示生效配置 + 来源
./seekey --config seekey.ini.example --validate-config
./seekey --init-config          # 用当前设置生成 ./seekey.ini
./seekey --init-config --force  # 覆盖已有文件
./seekey --init-config --xdg    # 一次性引导 ~/.config/seekey/config.ini
./seekey --config-tui           # 在终端里交互式编辑
./seekey --config-gui           # 在图形菜单里编辑
```

`--print-config` 在生效设置之前给出来源，有文件时还会列出路径。打印与校验都不会启动真实浮层。

仓库里有完整注释的示例：[`seekey.ini.example`](https://github.com/Nakanomk/Seekey/blob/main/seekey.ini.example)。

## 命令行覆盖

大多数设置可以在命令行设置（覆盖文件值）。完整列表运行 `./seekey --help`。常用项：

| 参数 | 作用 |
|---|---|
| `--config <path>` | 用这个配置文件 |
| `--matugen <path>` | 用这个 matugen `colors.json` |
| `--xdg` | 使用 `$XDG_CONFIG_HOME/seekey/config.ini` |
| `--config-gui` / `--config-tui` | 打开编辑器；没有真实浮层时，以合成输入预览未保存的修改 |
| `--no-layer-shell` | 强制降级窗口模式 |
| `--debug-input` | 将设备发现与允许输出的事件写到 stderr；校验配置不需要它 |
| `--duration <ms>` | 气泡可见时长（100–10000）|
| `--typing-idle <ms>` | 结束一段打字的停顿（100–5000）|
| `--typing-display full\|masked\|off` | 控制是否显示普通输入文字 |
| `--visual-mode bubbles\|bongocat` / `--bongo-height <px>` | 选择渲染器／设置猫高度（48–480 逻辑像素）|
| `--fade-ms <ms>` | 淡出时长（0–3000；0 = 立即）|
| `--margin <px>` | 底边距 |
| `--margin-horizontal <px>` | 侧边距（align=center 时忽略）|
| `--max-items <n>` | 屏上最大气泡数（1–20）|
| `--align left\|center\|right` | 气泡行对齐 |
| `--disappear instant\|fade` | 移除动画 |
| `--layer-shell auto\|required\|off` | layer-shell 模式 |
| `--theme <name>` | 主题预设 |
| `--[no-]liquid-glass` | 开启或关闭气泡的液态玻璃材质 |
| `--[no-]swap-accent-edge` | 交换或还原强调色和边缘色的位置 |
| `--merge-repeats` / `--no-merge-repeats` | 重复键堆成 "x3" |
| `--merge-modifiers` / `--no-merge-modifiers` | 合并修饰键气泡 |
| `--show-mouse` / `--no-mouse` | 显示鼠标点击/滚动 |
| `-V`、`--version` | 打印版本 |
| `-h`、`--help` | 打印帮助 |

## 常用设置（大多数人只需要这些）

```ini
[general]
duration-ms=1200
typing-idle-ms=650
# 可选 full、masked、off
typing-display=full
fade-ms=180
# 示例底边距，内置默认值为 0。
margin=96
margin-horizontal=0
max-items=5
layer-shell=auto
theme=default
merge-repeats=true
merge-modifiers=true
show-mouse=false

[style]
align=right
disappear=fade
key-radius=auto
liquid-glass=true
swap-accent-edge=false
```

每个键的类型、范围、默认值见 [[Configuration-Reference.zh-CN]]。颜色、主题、按键图标见 [[Themes-and-Icons.zh-CN]]。

## 按键气泡怎么分组

气泡模式下：

- **`merge-repeats`** —— 重复按同一个组合会堆进一个气泡并计数：`[ Ctrl+C ]` → `[ Ctrl+C x3 ]`，而不是三个气泡。
- **`merge-modifiers`** —— 只含修饰键的气泡（`[ Ctrl ]`）在你接着按非修饰键时会被原地扩展成 `[ Ctrl+C ]`，而不是新开一个气泡。
- **打字分组** —— 连续字符键会收进一个文字气泡（`[ hello world ]`）。停顿超过 `typing-idle-ms` 后，下一个字符开新气泡。

连续点击同一鼠标键或向同一方向滚动，也可以合并计数并延长原气泡的停留。换按钮、换方向或按其他键会另起一组。普通滚轮按刻度计数；触控板和仅上报高精度滚动的设备按显示的脉冲计数。指针移动和内核自动连发都不算新的按下。拼接文字使用内置 US evdev 映射，不代表当前布局或输入法最终送出的文字。

## Bongo Cat

在 `[general]` 设置 `visual-mode=bongocat`。嵌入的键盘有 105 个物理键位（104 键加 ISO 附加键），键帽固定为 US 字样。每个按住的键会一直亮到松开；每只爪跟随该侧最近一次按下且还按住的键，松开后退回该侧上一个仍按住的键，没有才抬爪。自动连发不改变落爪点。A/S/D/F 用左爪；J/K/L、空格、导航区与小键盘用右爪。鼠标只在气泡模式显示，媒体键等没有对应键帽时不会凭空增加爪位。

`[style]` 的 `bongo-height` 默认 120 逻辑像素；360–480 更容易看清完整键盘的字样。[内嵌素材及来源](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/SOURCE.json) 随程序提供。

## 输入文字隐私

`typing-display` 控制普通字符输入，但不会隐藏快捷键：

- `full` 保持原有的文字拼接行为。
- `masked` 在一段连续输入期间只显示固定的 `<若干字符>` 气泡；标签不会随
  输入增长，因此不会暴露字符数量。
- `off` 不为普通字符创建气泡；`Ctrl+C` 等快捷键、修饰键、方向键、Enter
  和其他非文字键仍会显示。

`masked` 与 `off` 还会保护产生字符的 AltGr、用途不明的 Ctrl+Alt、ISO 附加键与小键盘字符，不通过调试输出、猫爪位置或键帽高亮泄露这些字符。明确快捷键与非文字动作仍可能暴露活动。**连活动都不能显示时，请停止浮层。**

隐私模式控制获准读取后能显示什么，不负责授予设备权限。设备 ACL 之外，login1 还需确认本地会话属于同一用户、活动且未锁定，并校验设备席位。撤权会关闭读设备，清空待处理事件、屏上内容及猫的按键状态。锁屏须由桌面上报给 login1；Seekey 不能识别密码框或未上报的锁屏。

## 修改何时生效

未保存的外观只作用于不读取设备的样例子进程；真实浮层已运行时不另开样例。一般设置保存后须重启真实浮层。两个例外：动态 Matugen 主题／引用会跟随有效的调色板更新；**在编辑器里保存**可以实时收紧运行中浮层的隐私，即使它用的是另一条配置路径。配色更新失败会保留上一份有效颜色，手写的固定颜色不会跟随。

保存提示分两部分：**已保存／未保存**指磁盘结果，**实时输入模式**指浮层的确认。即使写文件失败，隐私也可能已经收紧。状态未确认时，先停止浮层，再用预期的已保存配置重启。实时变更只能从 `full` 向 `masked` 或 `off` 收紧，不能反向放宽。从菜单启动时，菜单有效值和文件内容取更严格者。

## 文件格式注意

- 注释以 `#` 单独成行，不写行尾注释。`[icons]` 字形的值不加引号。
- 段落是 `[general]`、`[style]`、`[icons]`。
- 布尔值是 `true` / `false`。
- 颜色接受 GTK CSS：`#rrggbb`、命名 CSS 颜色、或 `alpha(#rrggbb, 0.86)`。
- 任何颜色字段都能用 `@matugen:<role>` —— 见 [[Matugen-Integration.zh-CN]]。

## 缺失、旧版和损坏配置

- 隐式的项目文件或选定的 XDG 文件缺失时，普通启动使用默认值。显式 `--config` 指向新路径仅适用于初始化或编辑器保存，不能用缺失文件运行、打印或校验。
- 默认 Matugen 缓存不存在时会忽略；显式传给 `--matugen` 的路径必须存在且是
  有效 JSON。
- CLI 解析后会再次解析 `--theme matugen`，因此直接启动浮层会使用生成配色；
  `--init-config` 保存时仍保留动态的 `@matugen:` 引用。
- INI 语法错误、非法布尔值、越界数字、未知主题、未知 typing-display 模式和
  过长字符串都会明确报错，
  不再静默截断或转换。
- 0.2.0 曾使用的 `[style] window-width` / `window-height` 仍能读取；保存后会
  规范到 `[general]`。
- GUI/TUI 保存时会保留注释、未知键和未修改的 `@matugen:` 引用。原本缺省、
  继承主题的颜色仍保持缺省，因此之后修改 `theme` 会正常生效；从 `[icons]`
  删除的覆盖也不会在保存后重新出现。
- 显式 `--matugen` 路径会继续传给编辑器预览，以及从 GUI 启动的按键浮层。
