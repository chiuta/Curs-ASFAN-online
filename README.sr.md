# ASFAN курс – Увод у уфологију (четврта серија)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · **Српски** · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Верзија: 0.1.0 · Последње ажурирање: 2026-11-19

Веб-сајт бесплатног онлајн курса **„Увод у уфологију“** (четврта серија, од 18. новембра 2026. до 26. маја 2027, средом од 19:00 до 21:00 по румунском времену, путем платформе ZOOM), који организује **ASFAN** – Удружење за проучавање неидентификованих аеросвемирских појава. Координатор: Dan D. Farcaș.

**Адреса:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Садржај

| Шта | Где |
|---|---|
| Статички сајт, једна страница по језику (сервира GitHub Pages) | корен репозиторијума: `index.html` (одељци: позив, програм, пријава, QR) |
| Преусмеравања са старих адреса (`program.html`, `sesiune-N.html` итд.) и страница 404 | `*.html` у корену, `404.html` |
| Сопствени домен | `CNAME` (**не бришите**; `build.py` га поново ствара) |
| Осталих 7 језика | `en/ fr/ it/ es/ pt/ de/ hu/` (иста структура; `hreflang` + `sitemap.xml`) |
| Издање у једној HTML датотеци (офлајн, сви језици) | ствара се у `dist/` (не додаје се у репозиторијум); испоручене варијанте налазе се у грани `variante` |
| Слике плаката, само за варијанту са плакатом | `src/art/` |
| Слике, CSS, JS, фонтови, QR кодови | `assets/` |
| Календари `.ics` (по један за сваки термин + цео курс, по језику) | `calendar/` |
| Извор генератора и преводи | `src/` |

Две теме дизајна (**Moai** и **Anzi**, подразумевано Moai), које на рачунару репродукују плакате курса, са варијантама оптимизованим за таблет и мобилни уређај.

## Поновно генерисање

```bash
pip install segno pillow
python3 src/build.py          # поново генерише сајт (8 језика) у корену репозиторијума
python3 src/build_single.py   # поново генерише dist/curs-asfan-online.html

# варијанте (необавезно)
SIMPLE=1 python3 src/build.py   # без изведених наслова/ознака: само текст из плана
# POSTER=1: варијанта са страницом плаката (прво копирајте src/art/* у assets/)
python3 src/i18n/check.py en  # проверава превод у односу на ro.json
```

Текстови се налазе у `src/i18n/<code>.json` (извор: `ro.json`). За нови језик: копирајте `ro.json`, преведите вредности (задржавајући HTML ознаке и `{placeholders}`), додајте код у `LANGS` у `src/build.py` и `src/build_single.py`.

## Заслуге и лиценце

Код (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, погледајте [LICENSE](LICENSE). Нису обухваћени: текстови курса, логотип ASFAN, имена, ликовна решења плаката и фотографије, који су © ASFAN / њихових аутора и користе се уз дозволу.

Фонтови: **Montserrat** и **Source Sans 3**, под лиценцом SIL Open Font License 1.1 (текстови у `assets/fonts/OFL-*.txt`), укључени преко пакета Fontsource. Слике плаката и фотографија припадају ASFAN / њиховим ауторима.

## Пријава

Путем е-поште на adrian.urzica@gmail.com, до 17. новембра 2026. (дугме на сајту отвара унапред попуњену е-поруку, на румунском, за организаторе; алтернативе: Gmail и „Копирај поруку“).
