# 安装

**语言：** [English](Installation) · **简体中文**

仓库自带一个 `install.sh`，一条命令搞定全部：识别发行版、装编译依赖、编译 seekey、安装二进制，并配好输入权限，让它能读 `/dev/input/event*`。

## 快速安装

```sh
./install.sh                # 用户安装（默认）-> ~/.local/bin
./install.sh --system       # 系统安装 -> /usr/local/bin（用 sudo）
```

默认的当前会话 ACL 会立即生效；只有显式使用 `--input-group` 回退时才需要注销再登录。

## 选项

| 选项 | 作用 |
|---|---|
| `--user` | 安装到 `$HOME/.local`（默认）|
| `--system` | 安装到 `/usr/local`（用 sudo）|
| `--no-input` | 跳过输入设备权限配置 |
| `--input-group` | 额外通过 `input` 组授予持久访问权限 |
| `--no-deps` | 不尝试安装编译依赖 |
| `--force` | 覆盖已存在的 Seekey udev 规则 |
| `--dry-run` | 只打印将要做什么，不实际执行 |
| `--uninstall` | 卸载一次之前的安装 |
| `-h`、`--help` | 显示帮助 |

## 它一步步做了什么

1. **识别包管理器** —— pacman / dnf / apt / zypper / apk / xbps-install。识别不到的话会打印依赖清单让你手动装。
2. **装编译依赖** —— gtk4、libevdev、libinput、ncursesw、json-glib、gettext、pkg-config、gcc、make（外加可选的 `gtk4-layer-shell`，见 [[Build-from-Source.zh-CN]]）。
3. **编译** `make`。
4. **安装** 二进制、示例配置、desktop 文件和编译后的翻译到所选前缀。用户安装会把 locale 路径编译为 `$HOME/.local/share/locale`，系统安装则使用 `/usr/local/share/locale`。
5. **配置输入权限**（除非加了 `--no-input`）：
   - 安装 `/etc/udev/rules.d/70-seekey-input.rules`。
   - 通过 `uaccess` 标签让 logind 为当前本地登录会话授予
     `/dev/input/event*` ACL。
   - 规则保留 `input` 组与 `0660` 模式作为兼容回退，但只有显式传入
     `--input-group` 时才会把用户加入这个持久组。
   - 迁移旧的 `99-seekey.rules`，然后重新加载输入设备规则。
6. **打印合成器提示** —— 识别你的桌面；GNOME / KDE 会提示使用降级模式，若合成器支持 layer-shell 但当前构建缺少 `gtk4-layer-shell` 也会明确警告。

> 安装脚本**不会**加开机自启项。见 [[Autostart.zh-CN]]。

脚本会先切换到自身所在源码目录，所以可以从其他工作目录通过绝对路径调用。
`--no-deps` 只关闭自动安装，仍会检查所有编译工具和库是否齐全。

## 卸载

```sh
./install.sh --uninstall
```

会删除二进制、数据文件和带 Seekey 标记的 udev 规则。你的配置以及已有的
`input` 组成员资格会保留；其他输入工具也可能依赖该组，因此卸载器不会自动
移除组成员资格。

## 输入权限（为什么第一次运行没有气泡）

Seekey 直接读取内核输入设备，因此需要访问 `/dev/input/event*`。安装器默认
写入带 `TAG+="uaccess"` 的 seat-aware 规则；在使用 logind 的桌面上，权限只
授予当前本地登录会话，不需要持久的组成员资格。

如果安装器提示当前系统无法使用会话 ACL，再显式启用兼容回退：

```sh
./install.sh --input-group
# 只有脚本新增了组成员资格时才需要注销再登录。
```

手动编译时可安装同一条规则并重新加载 udev：

```sh
sudo install -Dm644 data/70-seekey-input.rules \
  /etc/udev/rules.d/70-seekey-input.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=input
```

`input` 组权限更宽：成员身份下运行的任何进程都能读取全部键盘和鼠标事件，
包括图形会话不活跃时。只在会话 ACL 不可用时使用它。不要执行
`chmod 644 /dev/input/event*`；这会向所有本地用户暴露输入事件，而且设备
重建后权限就会丢失。诊断方法见 [[Troubleshooting.zh-CN]]。
