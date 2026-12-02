# 配置

**语言：** [English](Configuration) · **简体中文**

想挪一下气泡、换成 Bongo Cat，或者把文字藏起来？先用 `seekey --xdg --config-gui` 打开设置，习惯终端则用 `--config-tui`。设置都在同一份 INI 文件里，只改你用得到的几项即可。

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

> 想先生成一份桌面配置？如果文件还不存在，`seekey --xdg --init-config` 可以创建它。

## 管理配置文件

用和启动入口相同的参数选配置。已安装 Seekey 时：

```sh
seekey --xdg --print-config    # 看生效的配置及来源
seekey --xdg --config-gui      # 打开桌面设置
seekey --xdg --config-tui      # 在终端中编辑同一份配置
```

在已编译的源码目录，可用 `./seekey --config seekey.ini.example --validate-config` 校验已有示例。想在当前目录生成 `seekey.ini`，运行 `./seekey --init-config`。只有确定要覆盖所选文件时，才给 **Seekey 程序的 `--init-config` 命令**加 `--force`。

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
| `--debug-input` | 将设备发现与当前隐私模式允许的事件写到 stderr；不要用敏感的真实输入测试，也不要分享这类日志 |
| `--duration <ms>` | 气泡可见时长（100–10000）|
| `--typing-idle <ms>` | 结束一段打字的停顿（100–5000）|
| `--typing-display full\|masked\|off` | 显示、遮盖或隐藏能输入字符的键 |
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
| `--show-mouse` / `--no-mouse` | 在气泡中显示或隐藏鼠标与触控板点按、轻点和滚动 |
| `-V`、`--version` | 打印版本 |
| `-h`、`--help` | 打印帮助 |

## 常用设置（大多数人只需要这些）

下面的示例让气泡靠右、显示鼠标动作，但遮盖输入文字。如果已有配置，就修改对应的键，不必重复添加同名段落。

```ini
[general]
duration-ms=1200
typing-idle-ms=650
typing-display=masked
fade-ms=180
# 示例底边距，内置默认值为 0。
margin=96
margin-horizontal=0
max-items=5
layer-shell=auto
theme=default
merge-repeats=true
merge-modifiers=true
show-mouse=true

[style]
align=right
disappear=fade
key-radius=auto
liquid-glass=true
swap-accent-edge=false
```

每个键的类型、范围、默认值见 [[Configuration-Reference.zh-CN]]。颜色、主题、按键图标见 [[Themes-and-Icons.zh-CN]]。

录屏前先看看下文的[输入文字隐私](#输入文字隐私)，再启动真实浮层。

## 按键气泡怎么分组

气泡模式下：

- **`merge-repeats`** —— 重复按同一个组合会堆进一个气泡并计数：`[ Ctrl+F2 ]` → `[ Ctrl+F2 x3 ]`，而不是三个气泡。
- **`merge-modifiers`** —— 只含修饰键的气泡（`[ Ctrl ]`）在你接着按非修饰键时会被原地扩展成 `[ Ctrl+F2 ]`，而不是新开一个气泡。
- **打字分组** —— `full` 模式下，连续字符键会收进一个文字气泡（`[ hello world ]`）。停顿超过 `typing-idle-ms` 后，下一个字符开新气泡。

连续点击同一鼠标键或向同一方向滚动，也可以合并计数并延长原气泡的停留。换按钮、换方向或按其他键会另起一组。普通滚轮按刻度计数；触控板和仅上报高精度滚动的设备按显示的脉冲计数。指针移动和内核自动连发都不算新的按下。拼接文字使用内置 US evdev 映射，不代表当前布局或输入法最终送出的文字。

## Bongo Cat

在编辑器里选 **Bongo Cat**，或在 `[general]` 设置 `visual-mode=bongocat`。猫键盘有 105 个物理键位（104 键加 ISO 附加键），键帽固定为美式字样，不随布局改变。没有对应键帽的媒体键和鼠标动作不会让猫落爪。

按住几个键试试：每个键一直亮到松开。每只爪跟随本侧最近按下且仍按住的键；松开时退回上一个还按着的键，没有才抬爪。自动连发不改变落爪点。A/S/D/F 用左爪，J/K/L、空格、导航区和小键盘用右爪。

`[style]` 的 `bongo-height` 默认 120 逻辑像素；360–480 更容易看清完整键盘的字样。[内嵌素材及来源](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/SOURCE.json) 随程序提供。

## 输入文字隐私

在 `[general]` 中用 `typing-display` 选择观众能看到什么：

- `full`（默认）显示拼接后的输入文字。
- `masked` 用固定的 `<若干字符>` 气泡表示一段连续输入，标签不显示字数。
- `off` 不显示能输入字符的键。

`masked` 和 `off` 都会保护 `Ctrl+A` 里的 `A`：按住 Ctrl、Alt 或 Super 也不能证明字符键只是快捷键。能输入字符的小键盘和非美式键（包括 ISO 附加键和 AltGr 输入）同样受保护，调试输出、猫的键帽高亮和落爪位置也适用这条规则。`Ctrl+F2` 这类非文本快捷键，以及单独的修饰键、导航键和鼠标动作仍可能显示。

Seekey 不识别密码框，也不能发现桌面没上报给 login1 的锁屏。**连操作痕迹都不能显示时，请停止浮层。** 设备读取权限和 login1 会话／seat 检查见[安装](Installation.zh-CN)。

## 修改何时生效

编辑器只在没有真实浮层时用合成输入预览未保存的外观。大多数设置保存后，要按同一份配置停止并重新启动浮层。可以实时生效的有两项：

- **Matugen 配色：** 受监视的主题或 `@matugen:` 引用会跟随有效的调色板更新；更新失败就保留上一份有效配色，手写的固定色不会跟随。
- **更严格的输入隐私：** 浮层会监视自己使用的配置以收紧隐私。在编辑器里**保存**也可以向浮层请求实时收紧，即使编辑的是另一条路径。放宽隐私需要重启。从菜单启动时，取菜单当前值和文件中更严格的一项。

保存提示分两部分看：**已保存／未保存**指磁盘结果，**实时输入模式**指浮层的确认。写盘失败也可能已经收紧。未确认时，先停止浮层，再用预期的已保存配置重启。

## 文件格式注意

- 注释以 `#` 单独成行，不写行尾注释。`[icons]` 字形的值不加引号。
- 段落是 `[general]`、`[style]`、`[icons]`。
- 布尔值是 `true` / `false`。
- 颜色接受 GTK CSS：`#rrggbb`、命名 CSS 颜色、或 `alpha(#rrggbb, 0.86)`。
- 任何颜色字段都能用 `@matugen:<role>` —— 见 [[Matugen-Integration.zh-CN]]。

## 缺失、旧版和损坏配置

- 使用没有其他硬链接的普通 INI 文件，而不是符号链接。工作目录或选定的 XDG 文件缺失时，普通启动使用默认值；显式 `--config` 指向新路径只能用于初始化或编辑器保存。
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
