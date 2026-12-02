# niri 上的 StackLife 光学材质

**语言：** [English](StackLife-on-niri) · **简体中文**

**使用 Seekey 不必给 niri 打补丁。** [普通安装](Installation.zh-CN)不会安装或替换合成器。原版 niri 已经可以用 layer-shell 锚定平面胶囊气泡。如果你希望透过气泡看到后面真实窗口的折射，才需要 Seekey `main` 上的可选移植。它需要从源码构建 niri，不是主题或插件，也不代表稳定版 Seekey 软件包已经提供这项功能。

![测试窗口上的 StackLife 胶囊气泡](https://raw.githubusercontent.com/Nakanomk/Seekey/main/docs/images/bubbles-stacklife.png)

*补丁版 niri 在私有测试窗口上渲染合成输入，不是用户桌面截图。*

## 玻璃里的内容来自哪里？

移植的是 [StackLife](https://github.com/Nakanomk/StackLife) 静止状态的光学材质：`StackLifeSurface.kt` 定义表面，`DockLens.kt` 定义圆角透镜，`GlassLight.kt` 定义光照。niri 在 **Seekey 图层下方**采样已经合成好的场景，做模糊、折射，再叠加阴影和两道边缘光。没有复制 Android 界面或动效，也不是让 Seekey 读取壁纸再绘制一张背景。

文字仍由 Seekey 绘制。[私有 Wayland 协议](https://github.com/Nakanomk/Seekey/blob/main/protocols/seekey-stacklife-v1.xml)只传几何、颜色和透明度，不传按键码或标签，也没有向 Seekey 返回像素的接口。[隔离截图测试](Testing.zh-CN)检查的是：被排除在屏幕捕获之外的窗口，其内容不会借透镜出现在**该截图**中。这不意味着它在物理显示器上被隐藏，也不会把屏幕上可见的按键文字变成私密信息。

使用 `visual-mode=bubbles`，启用 layer-shell，并保留 `[style] liquid-glass=true`（默认请求这条路径）。原版 niri、其他合成器、普通降级窗口、`--no-liquid-glass`、高对比度或节能模式下都会保留平面气泡。Bongo Cat 是另一种渲染模式。平面圆角、玻璃着色、填充与描边的设置见[主题与图标](Themes-and-Icons.zh-CN)。

## 选择下次登录使用的版本

先确认发行版自带的 niri 会话可以使用，准备好 [niri 构建依赖](https://niri-wm.github.io/niri/Getting-Started.html)和 [Seekey 构建依赖](Build-from-Source.zh-CN)。工具需要 Rust/Cargo、Git、Bash、GNU patch/coreutils、GNU make、gettext，以及带 `tomllib` 和 tar 解包过滤器的 Python 3.11.4+；下载归档时还需 curl。请为 release 构建留出磁盘空间。在克隆的 Seekey `main` 仓库根目录，**以桌面用户身份运行，不要用 root**：

1. **先查看状态**：`bash contrib/niri/install.sh status` 会列出发行版二进制、保留的构建以及公开启动链接的归属。既要看构建名称，也要看链接状态；它们说明的是**未来如何启动**，不是正在运行哪个 niri。
2. **安装可选补丁**：`bash contrib/niri/install.sh install` 会一起构建 Seekey 和补丁版 niri。构建成功、二进制版本与配置校验通过后，才会选中新一代构建。工具不覆盖外来的文件或服务配置。普通用户安装的 Seekey 可能已占用 `~/.local/bin/seekey` 或桌面入口；请先处理冲突，不要强行接管。`--adopt-legacy` 只适用于工具能识别的旧版移植布局。
3. **发行版更新后**：运行 `bash contrib/niri/install.sh update`，重新核对发行版二进制并构建。如果还想使用较新的补丁源码，从更新后的 Seekey 仓库运行。版本匹配、应用补丁、构建或校验失败都会保留原选择。若补丁已不适用，可以先用发行版 niri，等移植更新。
4. **恢复发行版启动路径**：`bash contrib/niri/install.sh stock` 只移除工具自己的启动链接，保留各代构建和 `current` 选择器。`rollback` 是 `stock` 的别名，**不是**切换到上一次自编译版本。

各代构建保存在 `${XDG_DATA_HOME:-$HOME/.local/share}/seekey-stacklife-releases`。用户目录里的链接选择 `niri`、`seekey`、Seekey 桌面入口和用户级 `niri.service` 的补充配置，不覆盖发行版软件包。希望终端也选用本地构建时，`PATH` 中的 `~/.local/bin` 应在 `/usr/bin` 之前。工具不授予设备权限，不修改 Seekey 设置或 niri 配置，也不重启服务。设备访问权限以及活动、未锁定的本地 login1 会话和 seat 检查仍然是必要条件。如果常驻的用户服务管理器需要重读配置，可以手动执行 `systemctl --user daemon-reload`，**不用重启当前 niri**；下次正常登录时再使用所选启动路径。

## 根据什么选择源码？

工具默认读取 **`/usr/bin/niri --version`**，不按 `PATH` 猜测发行版二进制。移植固定的源码基线为 26.04。如果没有显式指定 revision 或归档，且发行版报告的提交与已保存的固定版本或基线不匹配，才会查找该版本精确对应的官方发布 tag；解析出的完整提交必须与软件包报告的哈希相符。不会以 `HEAD`、`main` 或“最新版”代替。匹配到上游源码并不代表能还原发行版私有补丁，也不保证之后每个版本都能打上补丁。

若无法验证 tag，或新装、已变动的发行版二进制没有可靠提交哈希，应先核对可信的软件包构建配方，再提供匹配的完整 `--revision` **和**可信归档 `--sha256`。不能仅凭一份来历不明的下载计算校验和，就认定其可信。对于未变化、仍是同一份二进制的无哈希软件包，可以复用先前验证的固定版本。手工固定、离线归档、Cargo/Skia 选项与恢复步骤统一见[安装器手册](https://github.com/Nakanomk/Seekey/blob/main/contrib/niri/README.md)。

## 来源与许可

Seekey 本体采用 [MIT](https://github.com/Nakanomk/Seekey/blob/main/LICENSE)，另行构建的 [niri 合成器采用 GPLv3](https://github.com/niri-wm/niri/blob/main/LICENSE)。[光学移植来源与许可说明](https://github.com/Nakanomk/Seekey/blob/main/contrib/niri/licenses/StackLife-optics-NOTICE.txt)列出了 Miuix、来自 BiliPai/Kyant0 的透镜及 AndroidX Compose 阴影流程（Apache-2.0），以及 rust-skia（MIT）和原生 Skia（BSD-3-Clause）。这些声明和许可随移植保留，不因 Seekey 采用 MIT 而改变。
