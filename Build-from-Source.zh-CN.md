# 从源码编译

**语言：** [English](Build-from-Source) · **简体中文**

以下步骤用于编译当前 `main` 分支的 Seekey。若需要安装器一并配置设备读取权限，见[安装](Installation.zh-CN)。

## 1. 安装依赖

需要 C 工具链、make、pkg-config、gettext、`glib-compile-resources` 和 `wayland-scanner`。[Makefile](https://github.com/Nakanomk/Seekey/blob/main/Makefile) 使用 GTK 4、Wayland 客户端、GLib/GIO Unix、libevdev、**libinput ≥ 1.19**、libudev、ncursesw 和 JSON-GLib 的开发文件。

| 发行版 | 命令 |
|---|---|
| Arch | `sudo pacman -S gtk4 glib2 wayland libevdev libinput systemd-libs json-glib ncurses gettext pkgconf gcc make` |
| Fedora | `sudo dnf install gtk4-devel glib2-devel wayland-devel libevdev-devel libinput-devel systemd-devel json-glib-devel ncurses-devel gettext pkgconf-pkg-config gcc make` |
| Debian / Ubuntu | `sudo apt install libgtk-4-dev libglib2.0-dev-bin libwayland-dev libevdev-dev libinput-dev libudev-dev libjson-glib-dev libncurses-dev gettext pkg-config build-essential` |
| openSUSE | `sudo zypper install gtk4-devel glib2-devel wayland-devel libevdev-devel libinput-devel libudev-devel ncurses-devel json-glib-devel gettext-tools pkg-config gcc make` |
| Alpine | `sudo apk add gtk4.0-dev glib-dev wayland-dev libevdev-dev libinput-dev eudev-dev ncurses-dev json-glib-dev gettext pkgconf gcc make musl-dev` |
| Void | `sudo xbps-install gtk4-devel glib-devel wayland-devel libevdev-devel libinput-devel libudev-devel ncurses-devel json-glib-devel gettext pkg-config gcc make` |

### 可选：`gtk4-layer-shell`

需要锚定覆盖层时，**编译前**安装此库的开发包，并使用支持 layer-shell 的 Wayland 合成器。否则 Seekey 可降级为普通透明窗口，位置由桌面决定。仅具备 layer-shell 不等于能显示光学气泡；见[合成器兼容性](Compositor-Compatibility.zh-CN)和 [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN)。

```sh
# Arch
sudo pacman -S gtk4-layer-shell
# Fedora
sudo dnf install gtk4-layer-shell-devel
```

开发包是否可用取决于发行版版本。没有合适软件包时，可参考 [gtk4-layer-shell 上游编译说明](https://github.com/wmww/gtk4-layer-shell)。

## 2. 编译

```sh
make                # 编译 seekey
```

`wayland-scanner` 根据 [StackLife 协议 XML](https://github.com/Nakanomk/Seekey/blob/main/protocols/seekey-stacklife-v1.xml) 生成客户端头文件和协议代码；`glib-compile-resources` 根据[资源清单](https://github.com/Nakanomk/Seekey/blob/main/data/seekey.gresource.xml)把 Bongo Cat 素材嵌入程序。即使只用平面渲染，也需要这两个构建步骤。

Makefile 会通过 pkg-config 自动检测 `gtk4-layer-shell`（同时探测 `gtk4-layer-shell` 和 `gtk4-layer-shell-0` 两个 pc 文件名），并把它链接在 **GTK4 之前**。这个顺序是必须的：gtk4-layer-shell 注册的静态构造函数必须在 libwayland-client 初始化前运行，否则 `gtk_layer_init_for_window()` 会失败。

## 3. 校验与配置

```sh
./seekey --config seekey.ini.example --validate-config
./seekey --xdg --config-gui
```

校验不会启动覆盖层或读取输入设备。准备好后，可在自己活动且未锁定的图形会话中运行 `./seekey --xdg`。设备读取权限与 login1 会话、seat 校验缺一不可，见[安装](Installation.zh-CN)和[配置](Configuration.zh-CN)。

## 4.（可选）手动安装

`PREFIX` 是最终运行时前缀（默认 `/usr/local`），翻译目录会编译进程序。已编译后若要换前缀，先强制重新构建，安装、卸载都使用同一前缀：

```sh
make -B PREFIX="$HOME/.local"
make install PREFIX="$HOME/.local"
# 日后卸载：make uninstall PREFIX="$HOME/.local"
```

制作软件包时，用 `DESTDIR` 暂存文件，而不改变程序最终使用的前缀：

```sh
make -B PREFIX=/usr
make install PREFIX=/usr DESTDIR="$PWD/pkg"
```

`make install` 在前缀下安装 `bin/seekey`、`share/seekey/seekey.ini.example`、桌面入口、翻译及 Bongo Cat 美术资源许可证；**不安装 udev 规则**，不授予设备访问权限，也不安装合成器补丁。

## Makefile 目标

| 目标 | 作用 |
|---|---|
| `make` / `make all` | 编译 `seekey` + 编译翻译（`.mo`）|
| `make check` | 编译并运行核心、隐私设置与覆盖层测试 |
| `make install` | 安装二进制、配置示例、桌面入口、翻译及美术资源许可证 |
| `make uninstall` | 删除已安装文件 |
| `make pot` | 从源码重新生成 `po/seekey.pot`（需要 `xgettext`）|
| `make mo` | 把 `.po` 编译成 `.mo`，放到 `locale/` |
| `make format` | 对 `src/` 和 `tests/` 跑 `clang-format`（若已安装）|
| `make clean` | 清理编译产物 + `locale/` |

测试见 [[Testing.zh-CN]]，i18n 流程见 [[Translations.zh-CN]]。
