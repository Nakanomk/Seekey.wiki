# GUI 编辑器

**语言：** [English](GUI-Editor) · **简体中文**

`seekey --config-gui` 打开设置菜单。安装了
[fuzzel](https://codeberg.org/dnkl/fuzzel) 时，菜单以**真正的 fuzzel 会话**
运行——Seekey 明确把 fuzzel 当作运行时依赖，而不是自己再实现一遍。fuzzel
缺失、版本过旧或配置无法解析时，Seekey 会回退到内置 GTK 菜单，页面与操作
完全相同。

## 环境要求

- 原生菜单需要 **fuzzel ≥ 1.11**。Seekey 的每个列表页都用 `fuzzel --dmenu`
  驱动，数值输入页使用 `--search` 与 `--prompt-only`，后两个参数都是
  fuzzel 1.11 引入的。
- 打开第一个页面前，Seekey 会用这些基础参数执行一次 `fuzzel --check-config`
  探测，同时校验参数兼容性和你的 `fuzzel.ini`；探测失败则改用内置菜单并
  打印提示。
- fuzzel 1.14 及以上版本会通过第二次能力探测为列表页启用
  `--only-match`。自由输入此时只用于筛选当前页面，不会被误当作操作；更老的
  受支持版本仍沿用重新显示页面的行为。
- fuzzel 1.15 上游新增的输入法支持会自动用于数值输入页。Seekey 使用的交互
  参数不会覆盖主题、字体、锚点或内边距，它们仍直接来自你的 `fuzzel.ini`，
  包括由 Matugen 写入的颜色。

## 实时浮层预览

真实输入浮层未运行时，打开 GUI 会启动样例浮层，用当前内存配置渲染组合键、
打字组和方向键示例；未保存设置变化时会自动重启。真实浮层已经运行时则保留它，
不再额外创建样例，因此不会出现两层按键显示框。通过菜单关闭真实浮层后会启动
样例；启动真实浮层前会先销毁样例。

样例只读取独立临时 ini，不打开 evdev，不会保存修改，也不会改变记住的显示器；
关闭菜单后子进程和临时文件都会自动清理。每个用户同时只允许一个编辑器预览。

## 页面

菜单是一棵由短生命周期 fuzzel 页面构成的树。每个列表页都会显示当前值；
输入文字即可过滤，`Enter` 打开或应用，`Esc` 返回。输入页是一个预填了当前
值的纯 fuzzel 输入框：`Enter` 应用，空输入表示保留当前值，无效值（超范围的
数字、无法解析的颜色）会带着已输入内容重新询问。

- **根页面** — 启动/关闭按键浮层、应用 Matugen 配色、四个设置分组
  （General、Layout、Appearance、Placeholder）、desktop 启动器偏好、
  保存/重载和退出。存在未保存修改时提示符会显示 `*`。
- **分组页** — 每个设置一行，格式为 `名称          值`。
- **布尔/选择页** — 单选一个值，当前值以 `*` 标记。选择主题会立即应用
  对应配色预设。
- **数字/文本/颜色** — 即上述输入页。数字设置的有效范围会显示在提示符中。

## 操作

- `Enter` 打开或应用选中项；`Esc` 返回，在根页面则询问退出。
- 浮层未运行时，**启动按键浮层**会先保存未提交设置，再启动 Seekey；浮层
  运行时，该操作会变为**关闭按键浮层**，无需手动结束进程。
- **使用 Matugen 配色**会在 Seekey 能加载有效 `colors.json` 时应用壁纸
  调色板；文件缺失时该行不会出现。
- 带未保存修改退出时会询问保存还是放弃。

没有选中配置文件时，**保存配置**会写入 `<cwd>/seekey.ini`，与普通 Seekey 和
TUI 一致。desktop 启动会传入 `--xdg`，因此菜单仍保存到
`$XDG_CONFIG_HOME/seekey/config.ini`。

若编辑器通过 `--matugen <path>` 打开，实时预览和**启动按键浮层**都会继续使用
同一路径。

在 fuzzel 菜单中，`font-family` 是一个普通输入页（`inherit` 表示沿用桌面
默认值）。内置 GTK 回退菜单提供同一字段，并额外附带你已安装 Pango 字体族
的可搜索列表。

## 内置回退菜单

fuzzel 不可用时，`seekey --config-gui` 打开一个紧凑的 GTK 菜单，页面结构、
即输即筛、实时预览和启动/关闭浮层等操作一应俱全。它始终使用 Seekey 内置
主题，不读取 `fuzzel.ini`。在 niri、Hyprland、Sway、river、Wayfire、labwc
上，它使用 `wlr-layer-shell` 并在打开期间独占键盘输入；在 GNOME、KDE
Plasma 或未安装 gtk4-layer-shell 的系统上，会降级为居中的无装饰普通 GTK
窗口。

## Desktop 文件

安装后会生成 `dev.seekey.desktop`，主入口执行：

```sh
seekey --xdg --desktop-launch
```

第一次从 desktop 入口启动时，Seekey 会询问以后默认打开配置菜单还是直接启动
按键浮层。选择保存在 `$XDG_STATE_HOME/seekey/window.ini`，可在 GUI 的
**Desktop launcher** 页面修改。`seekey --config-gui` 始终打开菜单，不受该偏好
影响。

desktop 文件还提供明确的**打开设置**和**启动按键浮层**快捷操作。
