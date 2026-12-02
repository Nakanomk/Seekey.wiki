# 安装

**语言：** [English](Installation) · **简体中文**

在 Seekey 源码目录中，以桌面用户身份运行[安装脚本](https://github.com/Nakanomk/Seekey/blob/main/install.sh)。它只安装 Seekey，**不安装 niri**。平面气泡和 Bongo Cat 不需要合成器补丁；可选的光学气泡见 [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN)。

## 快速安装

两种安装位置任选其一：

```sh
./install.sh                # 用户安装（默认）-> ~/.local/bin
# 如需安装到 /usr/local/bin，改用：./install.sh --system
```

即使选择 `--user`，安装缺失的软件包、配置系统级 udev 规则时仍可能要求 `sudo`。如果依赖和权限已由管理员配置，可用 `--no-deps --no-input`；这只跳过自动装包与权限配置，不跳过编译依赖检查或运行时会话校验。

## 选项

| 选项 | 作用 |
|---|---|
| `--user` | 安装到 `$HOME/.local`（默认）|
| `--system` | 安装到 `/usr/local`（用 sudo）|
| `--no-input` | 跳过输入设备权限配置 |
| `--input-group` | 额外通过 `input` 组授予持久访问权限 |
| `--no-deps` | 不尝试安装编译依赖 |
| `--force` | 替换已有的 `70-seekey-input.rules`，即使没有 Seekey 标记；请先核对内容 |
| `--dry-run` | 只打印将要做什么，不实际执行 |
| `--uninstall` | 卸载一次之前的安装 |
| `-h`、`--help` | 显示帮助 |

## 它一步步做了什么

1. **识别包管理器** —— pacman / dnf / apt / zypper / apk / xbps-install。识别不到的话会打印依赖清单让你手动装。
2. **检查编译依赖**，包括 libinput ≥ 1.19、Wayland 客户端和扫描器、GLib 资源编译工具。各发行版包名见[从源码编译](Build-from-Source.zh-CN)。
3. **编译**时使用 `make -B PREFIX=…`，以便程序从所选前缀加载翻译。
4. **安装**二进制、配置示例、桌面设置入口、翻译和 [Bongo Cat 美术资源许可证](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/LICENSE-MIT)。
5. **配置输入权限**（除非加了 `--no-input`）：
   - 安装 `/etc/udev/rules.d/70-seekey-input.rules`。
   - 通过 `uaccess` 标签让 logind 为当前本地登录会话授予
     `/dev/input/event*` ACL。
   - 规则保留 `input` 组与 `0660` 模式作为兼容回退，但只有显式传入
     `--input-group` 时才会把用户加入这个持久组。
   - 只移除带 `# Seekey:` 或 `# seekey:` 标记的旧 `99-seekey.rules`；已有 `70-seekey-input.rules` 默认保留，只有 `--force` 才覆盖。随后重新加载规则并触发 input 子系统。
6. **打印桌面提示**。实际窗口定位取决于合成器和可用的 layer-shell 支持，见[合成器兼容性](Compositor-Compatibility.zh-CN)。

> 安装脚本**不会**加开机自启项。见 [[Autostart.zh-CN]]。

脚本会先切换到自身所在源码目录，所以可以从其他工作目录通过绝对路径调用。
`--no-deps` 只关闭自动安装，仍会检查所有编译工具和库是否齐全。

## 卸载

```sh
./install.sh --uninstall          # 默认的用户安装
# 如果安装时用了 --system，则改用 ./install.sh --system --uninstall。
```

卸载会移除已安装的文件及带 Seekey 标记的 udev 规则。若其他安装仍使用同一规则，可加 `--no-input` 保留它。个人配置和 `input` 组成员资格不会被移除。

## 输入权限（为什么第一次运行没有气泡）

读取设备需要通过两道独立的检查：

1. **设备读取权限。** 默认的 [udev 规则](https://github.com/Nakanomk/Seekey/blob/main/data/70-seekey-input.rules) 通过 `uaccess` 为活动的本地会话申请 ACL；正常时不用加组，也不用重新登录。
2. **运行时采集授权。** Seekey 还需要 systemd-logind 或 elogind（`org.freedesktop.login1`）确认会话属于运行用户、本地、活动且未锁定，只接受该会话所在 seat 的设备。授权失效时会关闭设备，清空待处理输入、已显示内容及猫键盘的按下状态。锁屏必须由桌面报告给 login1；Seekey 无法识别密码框或未报告的锁屏。

若 login1 会话正常、设备 ACL 却不可用，才考虑显式启用 `--input-group`。它只替代第一道检查的权限来源，不能绕过第二道：

```sh
./install.sh --input-group
# 只有脚本新增了组成员资格时才需要注销再登录。
```

手动编译时，先请管理员核对上面的规则及已有规则，再按需安装到 `/etc/udev/rules.d/70-seekey-input.rules`，重新加载 udev 规则并触发 `input` 子系统。`make install` 不做这一步。

`input` 组权限更宽：成员身份下运行的任何进程都能读取全部键盘和鼠标事件，
包括图形会话不活跃时。只在会话 ACL 不可用时使用它。不要执行
`chmod 644 /dev/input/event*`；这会向所有本地用户暴露输入事件，而且设备
重建后权限就会丢失。诊断方法见 [[Troubleshooting.zh-CN]]。
