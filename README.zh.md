# ASFAN 课程 – UFO 学入门（第四期）

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **中文**

版本: 0.1.0 · 最后更新: 2026-11-19

免费在线课程“**UFO 学入门**”（第四期，2026 年 11 月 18 日至 2027 年 5 月 26 日，每周三 19:00–21:00 罗马尼亚时间，通过 ZOOM 进行）的网站，由 **ASFAN**（不明空天现象研究协会）主办。协调人：Dan D. Farcaș。

**地址:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## 内容

| 项目 | 位置 |
|---|---|
| 静态网站，每种语言一个页面（由 GitHub Pages 提供服务） | 仓库根目录：`index.html`（部分：邀请、课程安排、报名、QR 码） |
| 旧地址（`program.html`、`sesiune-N.html` 等）的重定向和 404 页面 | 根目录中的 `*.html`、`404.html` |
| 自定义域名 | `CNAME`（**请勿删除**；`build.py` 会重新生成它） |
| 其他 7 种语言 | `en/ fr/ it/ es/ pt/ de/ hu/`（结构相同；`hreflang` + `sitemap.xml`） |
| 单文件 HTML 版本（离线，包含所有语言） | 生成在 `dist/` 中（不提交到仓库）；交付的变体位于 `variante` 分支 |
| 海报图片，仅用于海报变体 | `src/art/` |
| 图片、CSS、JS、字体、QR 码 | `assets/` |
| `.ics` 日历（每节课一个 + 完整课程，按语言） | `calendar/` |
| 生成器源码和翻译 | `src/` |

两套设计主题（**Moai** 和 **Anzi**，默认为 Moai），在桌面端还原课程海报，并提供针对平板和手机优化的变体。

## 重新生成

```bash
pip install segno pillow
python3 src/build.py          # 在仓库根目录重新生成网站（8 种语言）
python3 src/build_single.py   # 重新生成 dist/curs-asfan-online.html

# 变体（可选）
SIMPLE=1 python3 src/build.py   # 不含派生的标题/标签：仅保留计划中的文本
# POSTER=1：带海报页面的变体（先将 src/art/* 复制到 assets/）
python3 src/i18n/check.py en  # 对照 ro.json 验证翻译
```

文本位于 `src/i18n/<code>.json`（源文件：`ro.json`）。添加新语言时：复制 `ro.json`，翻译其中的值（保留 HTML 标签和 `{placeholders}`），并在 `src/build.py` 和 `src/build_single.py` 的 `LANGS` 中添加该语言代码。

## 版权与许可

代码（`src/build.py`、`src/build_single.py`、`assets/app.js`、`assets/style.css`）：Apache-2.0，参见 [LICENSE](LICENSE)。不在此范围内的有：课程文本、ASFAN 标志、名称、海报图稿和照片，这些内容的版权 © 归 ASFAN / 各自作者所有，并经许可使用。

字体：**Montserrat** 和 **Source Sans 3**，采用 SIL Open Font License 1.1（许可文本位于 `assets/fonts/OFL-*.txt`），通过 Fontsource 软件包引入。海报图片和照片属于 ASFAN / 各自作者。

## 报名

请发送电子邮件至 adrian.urzica@gmail.com，截止日期为 2026 年 11 月 17 日（网站上的按钮会为组织者打开预先填写好的罗马尼亚语电子邮件；备选方式：Gmail 和“复制消息”）。
