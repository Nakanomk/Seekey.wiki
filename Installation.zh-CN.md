# 安装

**语言：** [English](Installation) · **简体中文**

用自己的桌面账号运行仓库里的[安装脚本](https://github.com/Nakanomk/Seekey/blob/v0.3.3/install.sh)。它负责编译 Seekey 和安装设置入口，不授予输入设备权限，也不替换合成器。想手动编译可看[从源码编译](Build-from-Source.zh-CN)。平面气泡和 Bongo Cat 不需要可选的 [niri 光学材质补丁](StackLife-on-niri.zh-CN)。

## 快速安装

进入 [v0.3.3 源码](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.3)目录，选择安装位置：

```sh
./install.sh                # 用户安装（默认）-> ~/.local/bin
# 如需安装到 /usr/local/bin，改用：./install.sh --system
```

在 Seekey 的桌面入口选**打开设置**，也可以在默认用户安装后运行：

```sh
"$HOME/.local/bin/seekey" --xdg --config-gui
```

设置和合成输入预览都不需要读取设备。即使装到用户目录，安装缺失依赖或移除旧版 Seekey 的原样规则时也可能需要 `sudo`。可以先用 `--dry-run` 看脚本打算做什么。

## 选项

| 选项 | 作用 |
|---|---|
| `--user` | 安装到 `$HOME/.local`（默认）|
| `--system` | 安装到 `/usr/local`（用 sudo）|
| `--no-input` | 不检查、不移除 Seekey 的旧输入规则 |
| `--no-deps` | 不尝试安装编译依赖 |
| `--dry-run` | 只打印将要做什么，不实际执行 |
| `--uninstall` | 卸载一次之前的安装 |
| `-h`、`--help` | 显示帮助 |

## 它一步步做了什么

1. **检查编译依赖**，包括 libinput ≥ 1.19、Wayland 客户端和扫描器、GLib 资源编译工具。在支持的发行版上可以自动安装缺少的包；包名见[从源码编译](Build-from-Source.zh-CN)。
2. **检查旧版规则**，除非加了 `--no-input`。脚本不会安装新规则或授予输入设备权限。
3. 用所选安装前缀**编译**，让程序从正确的位置加载翻译。
4. **安装**二进制、配置示例、桌面设置入口、翻译和 [Bongo Cat 美术资源许可证](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/LICENSE-MIT)。

> 安装脚本**不会**开启自启动。想在图形登录后启动 Seekey？见[登录自启动](Autostart.zh-CN)。

脚本会先切换到自身所在源码目录，所以可以从其他工作目录通过绝对路径调用。
`--no-deps` 只关闭自动安装，仍会检查所有编译工具和库是否齐全。

## 卸载

```sh
./install.sh --uninstall          # 默认的用户安装
# 如果安装时用了 --system，则改用 ./install.sh --system --uninstall。
```

卸载会移除已安装的文件，并按安装时相同的方式清理旧版输入规则。加 `--no-input` 可跳过这项清理。个人配置和组成员资格都不会被改动。

## 输入权限（为什么第一次运行没有气泡）

要显示真实输入，下面两个条件缺一不可：

1. **系统独立授予设备读取权限。** Seekey 不安装 udev 规则、不改 ACL，也不把用户加入任何组。如果确实需要显示真实输入，但没有设备访问权限，请向管理员了解本机策略。不要用 root 运行 Seekey，也不要为了临时解决问题把设备设为所有人可读或加入 `input` 组：放宽设备权限也会让其他程序读到你的按键。
2. **采集进程本身属于获准的会话。** 请从自己的图形登录会话启动。systemd-logind 或 elogind（`org.freedesktop.login1`）须确认进程所属会话是本地、活动且未锁定的，并确认设备属于它的 seat。环境变量里的会话 ID 不能给不属于该会话的进程授权。失去授权后，Seekey 会关闭设备并清除待处理输入、屏上内容和猫的按键状态。桌面必须向 login1 报告锁屏；Seekey 不识别密码框或未报告的锁屏。

预览正常但真实浮层没输入？见[问题排查](Troubleshooting.zh-CN)。

## 从 v0.3.2 或更早版本升级

1. **检查本地规则。** `install.sh` 只会移除与旧版原样文件完全一致的 `/etc/udev/rules.d/70-seekey-input.rules` 或 `/etc/udev/rules.d/99-seekey.rules`。安装器不再接受 `--input-group` 和 `--force`。修改过的规则、符号链接和组成员资格会保留；`--no-input` 跳过检查。不要仅凭文件名删规则，有自定义规则时请与管理员核对。
2. **由包管理器处理包内规则。** 如果 `/usr/lib/udev/rules.d/` 也有旧版软件包的规则，升级到不再附带规则的包，或通过包管理器卸载旧包。v0.3.3 是 GitHub 正式版，不是 AUR 更新。
3. **移除所有旧规则后重启系统。** 删规则不一定清除现有设备的 ACL；重载 udev 或移除 ACL 也不能关闭其他程序已经打开的输入设备句柄。重启会关闭旧句柄并按当前策略重建设备。独立的系统规则、ACL 和组成员资格仍可能授予访问权限。
