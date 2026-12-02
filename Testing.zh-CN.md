# 测试

**语言：** [English](Testing) · **简体中文**

## 跑测试

从仓库根目录运行。除了[构建依赖](Build-from-Source.zh-CN)，还需要 `dbus-daemon`、`dbus-run-session`、`xvfb-run`/Xvfb 和 `xauth`。GTK 测试确实会映射窗口，应使用私有显示服务器和会话总线；为避免误用继承的 Wayland 显示，下面显式选用 X11 后端：

```sh
GDK_BACKEND=x11 xvfb-run -a dbus-run-session -- make check
```

[Makefile](https://github.com/Nakanomk/Seekey/blob/main/Makefile) 会构建 Seekey 和三个测试程序，都不需要读取真实键鼠的权限。

| 程序 | 测什么 |
|---|---|
| `build/test_runner` | Unity 套件覆盖配置与 Matugen、TUI 字段、标签和图标、样式、猫的按键状态、显示器记忆、锁与预览。输入用例使用 libevdev，但不读取真实设备；seat 和 login1 用例借助私有总线及测试 login1 服务验证授权与撤权。测试构建也链接 libudev 和 libinput。 |
| [`build/test_input_overlay`](https://github.com/Nakanomk/Seekey/blob/main/tests/test_input_overlay.c) | 用合成设备事件驱动 poll 工作线程，走实际 GTK 渲染路径而不启动真实采集。检查可见气泡、滚动计数、合并与过期、Fn 动作、隐私模式、猫的按键高亮，以及撤权后清空队列与显示。显示服务器由 Xvfb 提供；这不是实际 Wayland 合成器测试。 |
| [`build/test_privacy_settings`](https://github.com/Nakanomk/Seekey/blob/main/tests/test_privacy_settings.c) | 使用临时 HOME/XDG 和私有 `GTestDBus` 的 GLib 测试。测试进程分别模拟确认、忽略或不支持隐私动作的浮层。验证写盘与实时确认互不等价，并通过真正的 `--print-config` 路径检查启动参数；还覆盖启动和停止行为。本程序不需要显示服务器或输入设备。 |

`make check` 还检查 `install.sh` 语法与中文 gettext 目录，有 `desktop-file-validate` 时也校验桌面入口。[CI](https://github.com/Nakanomk/Seekey/blob/main/.github/workflows/ci.yml) 先强制重新构建 `all`，再用 `xvfb-run -a dbus-run-session --` 运行 `make -B check`，最后用 `scan-build --status-bugs make -B seekey` 做静态分析。它不会安装补丁版合成器。

## 加一个测试

在对应的 `tests/test_*.c` 里定义 `static void test_name(void)`，断言用户或调用方能观察到的结果。在该文件 `run_*_tests(void)` 的 `UnityBegin(...)` 与 `return UnityEnd();` 之间加 `RUN_TEST(test_name);`。可参考[输入测试](https://github.com/Nakanomk/Seekey/blob/main/tests/test_input.c)。如果是**新增套件**，还需把源文件加入 `TEST_SRCS`，并在 [`tests/test_main.c`](https://github.com/Nakanomk/Seekey/blob/main/tests/test_main.c) 声明和调用其入口、累加失败数。独立的隐私测试程序用 `g_test_add_func` 或 `g_test_add_data_func` 注册，不用 Unity。使用合成输入与私有总线，不录制物理按键，也不向宿主查询真实登录状态。

## 可选的 niri 测试

以下测试不属于 `make check`。在仓库根目录运行：

```sh
python3 -B contrib/niri/test_installer.py
```

安装器测试在临时家目录中验证版本选择、拒绝覆盖外来文件、激活冲突及切回发行版启动路径，不向你的会话安装程序。

像素测试需要已构建的 Seekey、可工作的 `gtk4-layer-shell`，以及本地编译的补丁版 niri。除了传入其绝对路径，还要让 `PATH` 中的 `niri` 指向这个二进制：测试场景会调用 `niri msg`。包装脚本需要 Xvfb、`xauth`、D-Bus 工具、`bubblewrap`、`grim`，以及带 PyGObject/GTK 4、PyCairo 和 Pillow 的 Python。**只使用外层入口**：

```sh
bash contrib/niri/test-nested.sh /absolute/path/to/patched/niri
```

脚本创建私有 Xvfb、D-Bus 和 Wayland 会话、一次性背景窗口及没有 `/dev/input` 的设备命名空间。像素用例比较平面与光学胶囊、配色热更新，并检查**截图**遮蔽：受截图保护的背景窗口发生变化时，捕获图像中的玻璃不能泄露其内容。这不表示物理显示器也隐藏该窗口。不要单独运行 Python 像素脚本或调用包装脚本的内部模式。环境配置见 [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN)。
