# Translations

**Language:** **English** · [简体中文](Translations.zh-CN)

English is the source language. [`po/LINGUAS`](https://github.com/Nakanomk/Seekey/blob/main/po/LINGUAS) currently selects only Simplified Chinese (`zh_CN`) for compilation. The [Makefile](https://github.com/Nakanomk/Seekey/blob/main/Makefile) builds listed languages, not every `.po` file in the directory. Untranslated messages fall back to the source text.

## Extract and translate

Mark messages with `_()` (or `N_()` to mark a static initializer for later translation). Put explanatory `TRANSLATORS:` comments next to the marked string and preserve format specifiers such as `%s` in translations. From the checkout, with GNU gettext installed:

```sh
make pot
```

`xgettext` scans the Makefile's `SRC` list with both keywords and includes translator comments in `po/seekey.pot`. Add a new translatable application source to `SRC`; editing `po/POTFILES.in` alone does not change extraction.

- **Existing language:** merge the template, then translate new messages and review fuzzy entries in the PO file. `make po/zh_CN.po` runs `msgmerge --update --backup=none --previous` when the POT is newer.
- **New language:** for example, run `msginit -l ja -i po/seekey.pot -o po/ja.po` **once**, translate the new file, and add `ja` as a separate entry in `po/LINGUAS`. Do not reinitialize an existing PO.

## Compile and try a catalog

```sh
make mo
make seekey
LC_ALL=zh_CN.UTF-8 LANGUAGE=zh_CN ./seekey --config seekey.ini.example --validate-config
```

Use a locale installed on your system (`locale -a`), and adjust the language for the catalog you are testing. The example validates an existing file and prints a localized status **before** GTK or input capture starts. It is not necessary to launch the overlay. `make mo` invokes `msgfmt` to write `locale/<lang>/LC_MESSAGES/seekey.mo`; `make all` also builds these catalogs.

The gettext domain is `seekey`. `make install` installs the catalogs under `$(DESTDIR)$(PREFIX)/share/locale/<lang>/LC_MESSAGES/seekey.mo`; `DESTDIR` is only a staging root. The normal user installer uses `~/.local/share/locale` by default. At runtime Seekey looks for a `locale/` directory beside the executable, then `share/locale` under its prefix, then the compiled-in `LOCALEDIR`. If a translation is missing, check which directory was selected as well as the locale and file name.
