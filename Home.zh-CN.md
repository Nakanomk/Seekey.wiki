# Seekey Wiki

**语言：** [English](Home) · **简体中文**

Seekey 可以用**气泡**显示按键、鼠标及触控板动作，也可以用 **Bongo Cat** 表现敲键动作。本 Wiki 说明的是 `main` 分支；[正式版 v0.3.1](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.1) 和稳定包不一定包含这里的全部功能。

```
[ Ctrl + C ]  [ Ctrl + C x3 ]  [ hello world ]
```

先看[安装](Installation.zh-CN)，需要手动编译则看[从源码编译](Build-from-Source.zh-CN)。默认用户安装完成后，在自己的 Wayland 会话中打开设置：

```sh
"$HOME/.local/bin/seekey" --xdg --config-gui
```

可以先用合成输入预览，再启动读取真实输入的覆盖层。桌面菜单同样使用 `--xdg`；终端编辑器用 `--xdg --config-tui`。

采集需要**同时**满足两个条件：有事件设备的读取权限；login1 确认本地会话属于当前用户、处于活动且未锁定状态，设备也在同一 seat。没有输入时先看[故障排查](Troubleshooting.zh-CN)，不要急于放宽权限。Seekey 不识别密码框；共享屏幕前先看[配置](Configuration.zh-CN)，如果连有无操作都不能暴露，就停止覆盖层。

---

## 页面索引

**入门**
- [[Installation.zh-CN]] —— `install.sh` 选项、各发行版依赖、输入权限
- [[Build-from-Source.zh-CN]] —— 手动编译、各发行版依赖、Makefile 目标
- [[Configuration.zh-CN]] —— 配置文件、查找顺序、常用设置
- [[Configuration-Reference.zh-CN]] —— 每个键的类型、范围和默认值
- [[GUI-Editor.zh-CN]] —— 可搜索图形编辑器和 desktop 启动行为
- [[TUI-Editor.zh-CN]] —— `--config-tui` 的快捷键

**行为与兼容性**
- [[Compositor-Compatibility.zh-CN]] —— 各桌面的 layer-shell 与降级情况
- [[Window-Position.zh-CN]] —— layer-shell 锚定、输出选择与普通窗口的限制
- [[Autostart.zh-CN]] —— 让 seekey 跟你的合成器一起启动

**外观**
- [[Themes-and-Icons.zh-CN]] —— 预设、自定义颜色、自定义按键字形
- [[Matugen-Integration.zh-CN]] —— 跟随壁纸的配色
- [niri 上的 StackLife 光学材质](StackLife-on-niri.zh-CN) —— 可选的合成器气泡材质；原版 niri 显示平面气泡

**给贡献者**
- [[Architecture.zh-CN]] —— 代码是怎么组织的（看不懂源码就先看这个）
- [[Testing.zh-CN]] —— 跑测试、理解单元测试
- [[Translations.zh-CN]] —— 添加新翻译

**参考**
- [[Troubleshooting.zh-CN]] —— 输入权限、降级模式、没有气泡等
