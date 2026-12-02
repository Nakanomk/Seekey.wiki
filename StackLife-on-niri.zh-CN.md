# niri 上的 StackLife 光学材质

**语言：** [English](StackLife-on-niri) · **简体中文**

想让气泡真正折射身后的窗口？这需要**另外从源码构建带补丁的 niri**，不是在原版 niri 里打开一个选项。原版已经可以用 layer-shell 锚定平面胶囊气泡；[普通安装 Seekey](Installation.zh-CN) 不会改动合成器。

![测试窗口上的 StackLife 胶囊气泡](https://raw.githubusercontent.com/Nakanomk/Seekey/main/docs/images/bubbles-stacklife.png)

*补丁版 niri 在私有测试窗口上渲染合成输入，不是用户桌面截图。*

## 玻璃里的内容来自哪里？

移植的是 [StackLife](https://github.com/Nakanomk/StackLife) 静止状态的光学材质：`StackLifeSurface.kt` 定义表面，`DockLens.kt` 定义圆角透镜，`GlassLight.kt` 定义光照。niri 在 **Seekey 图层下方**采样已经合成好的场景，做模糊、折射，再叠加阴影和两道边缘光。没有复制 Android 界面或动效，也不是让 Seekey 读取壁纸再绘制一张背景。

文字仍由 Seekey 绘制。[私有 Wayland 协议](https://github.com/Nakanomk/Seekey/blob/main/protocols/seekey-stacklife-v1.xml)只传几何、颜色和透明度，不传按键码或标签，也没有向 Seekey 返回像素的接口。[隔离截图测试](Testing.zh-CN)检查的是：被排除在屏幕捕获之外的窗口，其内容不会借透镜出现在**该截图**中。这不意味着它在物理显示器上被隐藏，也不会把屏幕上可见的按键文字变成私密信息。

使用 `visual-mode=bubbles`，启用 layer-shell，并保留 `[style] liquid-glass=true`（默认请求这条路径）。原版 niri、其他合成器、普通降级窗口、`--no-liquid-glass`、高对比度或节能模式下都会保留平面气泡。Bongo Cat 是另一种渲染模式。平面圆角、玻璃着色、填充与描边的设置见[主题与图标](Themes-and-Icons.zh-CN)。

## 选择下次登录使用的版本

先确认发行版自带的 niri 会话能用，准备可信的 [Seekey v0.3.3 源码](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.3)、[niri 构建依赖](https://niri-wm.github.io/niri/Getting-Started.html)和 [Seekey 构建依赖](Build-from-Source.zh-CN)。工具需要 Rust/Cargo、Git、Bash、GNU patch/coreutils、GNU make、gettext，以及带 `tomllib` 和 tar 解包过滤器的 Python 3.11.4+；下载归档还需 curl。

请为构建留出磁盘空间，将发布存储和构建缓存放在自己控制的路径中，不用符号链接，也不要允许其他用户或组成员写入。在源码根目录**以桌面用户身份运行，不要用 root**：

1. **先查看状态**：`bash contrib/niri/install.sh status` 会列出发行版二进制、保留的构建以及公开启动链接的归属。既要看构建名称，也要看链接状态；它们说明的是**未来如何启动**，不是正在运行哪个 niri。
2. **安装可选补丁**：`bash contrib/niri/install.sh install` 会一起构建 Seekey 和补丁版 niri。构建成功、二进制版本与配置校验通过后，才会选中新一代构建。工具不覆盖外来的文件或服务配置。普通用户安装的 Seekey 可能已占用 `~/.local/bin/seekey` 或桌面入口；请先处理冲突，不要强行接管。`--adopt-legacy` 只适用于工具能识别的旧版移植布局。
3. **发行版更新后**：运行 `bash contrib/niri/install.sh update`，重新核对发行版二进制并构建。如果还想使用较新的补丁源码，从更新后的 Seekey 仓库运行。版本匹配、应用补丁、构建或校验失败都会保留原选择。若补丁已不适用，可以先用发行版 niri，等移植更新。
4. **恢复发行版启动路径**：`bash contrib/niri/install.sh stock` 只移除工具自己的启动链接，保留各代构建和 `current` 选择器。`rollback` 是 `stock` 的别名，**不是**切换到上一次自编译版本。

各代构建保存在 `${XDG_DATA_HOME:-$HOME/.local/share}/seekey-stacklife-releases`。用户目录里的链接选择 `niri`、`seekey`、Seekey 桌面入口和用户级 `niri.service` 的补充配置，不覆盖发行版软件包。希望终端也选用本地构建时，`PATH` 中的 `~/.local/bin` 应在 `/usr/bin` 之前。工具不授予设备权限，不修改 Seekey 设置或 niri 配置，也不重启服务。设备访问权限以及活动、未锁定的本地 login1 会话和 seat 检查仍然是必要条件。如果常驻的用户服务管理器需要重读配置，可以手动执行 `systemctl --user daemon-reload`，**不用重启当前 niri**；下次正常登录时再使用所选启动路径。

## 根据什么选择源码？

工具默认读取 **`/usr/bin/niri --version`**，不按 `PATH` 找 niri。先用已保存的固定版本，初次安装则以 26.04 为基线。没有指定 `--revision` 或 `--archive`，且发行版报告了不同的提交时，才从官方上游（或显式指定的可信本地 niri 仓库）查找该版本**精确对应的发布 tag**。tag 的提交须匹配软件包上报的哈希，不会以 `HEAD`、`main` 或“最新版”代替。匹配到 tag 不代表能复现发行版的私有改动，也不保证补丁还能成功构建。

**无法验证 tag，或新装／更新的包没有上报提交？** 先查阅可信的发行版构建配方。必须同时传入匹配的完整 `--revision` 和可信归档的 `--sha256`。从独立可信的渠道获取校验和，或按手册从可信的本地 niri 仓库导出已验证的提交，再计算自己导出的归档的校验和。给来历不明的下载计算校验和，不能证明它的来源。先前已验证且未发生变化的无哈希二进制可以复用已保存的固定版本。如果不能验证源码，就继续用原版 niri 和平面气泡。

固定源码版本、可信本地归档、Cargo/Skia 选项和恢复方法见[安装器手册](https://github.com/Nakanomk/Seekey/blob/main/contrib/niri/README.md)。更新旧版移植时，请从可信的新版 Seekey 源码运行 `update`，以使用新版工具和构建输入检查。

## 来源与许可

Seekey 本体采用 [MIT](https://github.com/Nakanomk/Seekey/blob/main/LICENSE)，另行构建的 [niri 合成器采用 GPLv3](https://github.com/niri-wm/niri/blob/main/LICENSE)。[光学移植来源与许可说明](https://github.com/Nakanomk/Seekey/blob/main/contrib/niri/licenses/StackLife-optics-NOTICE.txt)列出了 Miuix、来自 BiliPai/Kyant0 的透镜及 AndroidX Compose 阴影流程（Apache-2.0），以及 rust-skia（MIT）和原生 Skia（BSD-3-Clause）。这些声明和许可随移植保留，不因 Seekey 采用 MIT 而改变。
