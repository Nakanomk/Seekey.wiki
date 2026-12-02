# 多语言

**语言：** [English](Translations) · **简体中文**

源语言是英语。[`po/LINGUAS`](https://github.com/Nakanomk/Seekey/blob/main/po/LINGUAS) 当前只列出简体中文（`zh_CN`）。[Makefile](https://github.com/Nakanomk/Seekey/blob/main/Makefile) 按这个列表编译，不是把目录里的所有 `.po` 都打包。没有翻译的消息会显示英文原文。

## 提取与翻译

用 `_()` 标记消息；静态初始化时用 `N_()` 标记，留到显示时翻译。需要解释上下文时，在字符串旁写 `TRANSLATORS:` 注释；译文中要保留 `%s` 等格式占位符。安装 GNU gettext 后，从仓库根目录运行：

```sh
make pot
```

`xgettext` 按 Makefile 的 `SRC` 列表扫描 C 文件，识别上述两个宏，把消息及译者注释写入 `po/seekey.pot`。新增含可译字符串的程序源文件要加入 `SRC`；只改 `po/POTFILES.in` 不会影响提取结果。

- **更新现有语言：** 先合并新模板，再编辑 PO 中的新增消息、复核标为 fuzzy 的译文。POT 较新时，`make po/zh_CN.po` 会执行 `msgmerge --update --backup=none --previous`。
- **添加语言：** 以日语为例，**仅首次**运行 `msginit -l ja -i po/seekey.pot -o po/ja.po` 创建 PO，翻译该文件，并在 `po/LINGUAS` 单独加入 `ja`。已有 PO 不要重新初始化。

## 编译并试用消息目录

```sh
make mo
make seekey
LC_ALL=zh_CN.UTF-8 LANGUAGE=zh_CN ./seekey --config seekey.ini.example --validate-config
```

请使用系统上已安装的 locale（可用 `locale -a` 查看），测试其他语言时对应替换。示例校验仓库中已有的文件，在启动 GTK 或读取输入**之前**打印本地化结果并退出，不用开启浮层。`make mo` 通过 `msgfmt` 生成 `locale/<lang>/LC_MESSAGES/seekey.mo`；`make all` 也会构建这些消息目录。

gettext 域名是 `seekey`。`make install` 将目录文件安装到 `$(DESTDIR)$(PREFIX)/share/locale/<lang>/LC_MESSAGES/seekey.mo`；`DESTDIR` 只用于暂存打包。普通用户安装脚本默认使用 `~/.local/share/locale`。运行时先找可执行文件旁的 `locale/` 目录，再找该安装前缀下的 `share/locale`，最后回退到编译时的 `LOCALEDIR`。没有命中译文时，除了核对语言和文件名，也要检查实际选中了哪个目录。
