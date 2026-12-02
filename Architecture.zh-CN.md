# 架构

**语言：** [English](Architecture) · **简体中文**

## 从设备到屏幕

浮层能显示，不代表它已获准读取按键。当前 `main` 的真实输入路径如下：

```text
login1 确认本地会话及 seat
  → 设备读取权限 + 对实际打开的设备核对 udev seat
  → libevdev（键盘、热键、鼠标）/ libinput（触控板）
  → poll 工作线程：跟踪物理按键状态，执行输入隐私策略
  → 只把允许显示的事件和按键状态变化排入 FIFO
  → GTK 主线程在 idle 回调中取出 → 气泡或 Bongo Cat
```

**谁能采集？** [`session_guard.c`](https://github.com/Nakanomk/Seekey/blob/main/src/session_guard.c) 通过系统总线向 login1 核实进程所属的会话。只有同一用户、活动、未锁定、本地且 seat 已确认的会话才能采集，不会借用另一个恰好活动的会话。[`input_seat.c`](https://github.com/Nakanomk/Seekey/blob/main/src/input_seat.c) 用打开后的字符设备身份核对已经初始化的 udev 输入设备记录。这样的记录没有 `ID_SEAT` 时才按 `seat0` 处理；记录查不到不是授权。libinput 实际打开的触控板 fd 也要接受校验。节点可读或用户属于 `input` 组，都不足以放行。

**什么能到达 GTK？** [`input.c`](https://github.com/Nakanomk/Seekey/blob/main/src/input.c) 的工作线程用 `poll` 等待设备、停止通知、udev 和 `/dev/input` 目录通知。设备变化触发重新枚举；inotify 正常时不做周期扫描。目录监视不可用或失效才定时重试；若丢失的是 **seat 监视器**，则禁用输入。线程按设备跟踪按下状态，evdev 丢事件后重新同步。内核自动重复不算新的物理按下。启用指针输入后处理的是按钮与滚动动作，不是光标移动或原始触点。

工作线程在**入队之前**应用 `typing-display`。默认 `full`；`masked` 只发送打字提示，不传原字符或键位，标签不显示字数；`off` 隐藏能输入字符的键。按下修饰键不会让字符键解除保护，因此两种隐私模式都保护 `Ctrl+A` 里的 `A`，也涵盖非美式字符键与小键盘字符，调试输出和猫的按键状态同样适用。`Ctrl+F2` 等非文本快捷键仍可显示。GTK 的 idle 回调分批取出队列记录，工作线程不绘制控件。

**撤销授权时怎样处理？** [`main.c`](https://github.com/Nakanomk/Seekey/blob/main/src/main.c) 停止并等待工作线程退出，关闭读取器，丢弃待投递事件和待显示文字，清掉气泡和猫键盘的按下状态。只有重新获得授权才能恢复采集。收紧隐私时也先清掉旧策略下的数据，再按新策略读取。锁屏保护依赖桌面向 login1 报告；Seekey 不识别密码框，也无法识别未报告的锁屏。连操作痕迹都不能暴露时，应停止浮层。

## 渲染与定位

- **气泡：** `main.c` 合并打字与重复动作，限制可见数量，安排到期移除或淡出。[`keynames.c`](https://github.com/Nakanomk/Seekey/blob/main/src/keynames.c) 将实际收到的 evdev 码映射为标签或图标；[`style.c`](https://github.com/Nakanomk/Seekey/blob/main/src/style.c) 生成 GTK 样式。这条路径收不到输入法最终提交的文字。
- **Bongo Cat：** [`bongo.c`](https://github.com/Nakanomk/Seekey/blob/main/src/bongo.c) 绘制内嵌素材，[`bongo_layout.c`](https://github.com/Nakanomk/Seekey/blob/main/src/bongo_layout.c) 把允许显示的键状态映射到固定美式字样的 105 键布局。[GResource 清单](https://github.com/Nakanomk/Seekey/blob/main/data/seekey.gresource.xml) 将素材编进程序。猫不会单独再读一遍设备。
- **定位：** [`layer_shell.c`](https://github.com/Nakanomk/Seekey/blob/main/src/layer_shell.c) 请求 `OVERLAY` 层、底边锚定与 `NONE` 键盘模式；空的表面输入区域实现指针穿透。layer-shell 不可用时，`auto` 降级为由合成器定位的普通透明窗口；真实浮层若设为 `required` 则报错。`window_state.c` 尽力记住输出连接器。
- **可选光学材质：** [`glass.c`](https://github.com/Nakanomk/Seekey/blob/main/src/glass.c) 通过 [StackLife 协议](https://github.com/Nakanomk/Seekey/blob/main/protocols/seekey-stacklife-v1.xml) 发送几何、颜色和透明度，不发送按键标签，也收不到像素。由打过补丁的 niri 采样气泡层下方已合成的场景；普通 niri 能锚定平面 GTK 气泡，但不提供此材质。见 [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN)。

## 配置与进程边界

[`config.c`](https://github.com/Nakanomk/Seekey/blob/main/src/config.c) 确定 INI 文件、应用主题及覆盖项并解析 Matugen 角色。多数设置在启动时读取。气泡使用动态配色时，浮层监视的是选定的 JSON 文件，不是桌面。有效更新会刷新已有表面；更新失败则保留上一组有效颜色。

GUI（`fuzzel_menu.c` 或 `gui.c` 的内置 GTK 后端）与 ncurses TUI（`tui.c`）通过 [`preview_session.c`](https://github.com/Nakanomk/Seekey/blob/main/src/preview_session.c) 预览未保存的外观。子进程读取私有临时配置，用合成事件绘制样例，不打开真实输入设备。浮层锁、预览锁、输入锁各有用途：真实浮层与编辑器样例不同时占用屏幕，也不允许两个读取器同时采集。

[`privacy_settings.c`](https://github.com/Nakanomk/Seekey/blob/main/src/privacy_settings.c) 把写盘结果与运行中浮层的隐私状态回执分开。编辑器可通过会话总线请求收紧隐私；真实浮层也监视选中的 INI 是否改为更严格的模式。两条路径都不会实时放宽隐私或应用任意外观改动。使用行为见[配置](Configuration.zh-CN)，隔离环境下如何验证这些边界见[测试](Testing.zh-CN)。
