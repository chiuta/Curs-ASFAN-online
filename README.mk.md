# Курс на АСФАН – Вовед во уфологијата (четврта серија)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · **Македонски** · [Esperanto](README.eo.md) · [Latina](README.la.md)

Верзија: 0.1.0 · Последно ажурирање: 19 ноември 2026

Веб-страница на бесплатниот онлајн курс **„Вовед во уфологијата“** (четврта серија, 18 ноември 2026 – 26 мај 2027, средите од 19:00 до 21:00 по румунско време, преку ZOOM), организиран од **АСФАН** – Здружението за проучување на неидентификувани воздушно-вселенски појави. Координатор: Дан Д. Фарчаш.

**Адреса:** <https://curs.asfan.online> · **АСФАН:** <https://www.asfanufo.ro>

## Содржина

| Што | Каде |
|---|---|
| Статична страница, по една страница за секој јазик (се послужува преку GitHub Pages) | корен на репозиториумот: `index.html` (делови: покана, програма, пријавување, QR) |
| Пренасочувања од старите адреси (`program.html`, `sesiune-N.html` итн.) и страницата 404 | `*.html` во коренот, `404.html` |
| Сопствен домен | `CNAME` (**не го бришете**; `build.py` повторно го создава) |
| Останатите 7 јазици | `en/ fr/ it/ es/ pt/ de/ hu/` (иста структура; `hreflang` + `sitemap.xml`) |
| Изданието HTML во една датотека (офлајн, сите јазици) | се создава во `dist/` (не се вклучува во commit); испорачаните варијанти се во гранката `variante` |
| Слики од плакатите, само за варијантата со плакат | `src/art/` |
| Слики, CSS, JS, фонтови, QR-кодови | `assets/` |
| Календари `.ics` (по еден за секоја сесија + целиот курс, за секој јазик) | `calendar/` |
| Изворен код на генераторот и преводи | `src/` |

Две теми на дизајн (**Moai** и **Anzi**, стандардно Moai), кои ги репродуцираат плакатите на курсот на компјутер, со варијанти оптимизирани за таблет и мобилен телефон.

## Повторно создавање

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Текстовите се во `src/i18n/<code>.json` (извор: `ro.json`). За нов јазик: копирајте го `ro.json`, преведете ги вредностите (задржувајќи ги HTML-таговите и `{placeholders}`), додајте го кодот во `LANGS` во `src/build.py` и `src/build_single.py`.

## Заслуги и лиценци

Фонтови: **Montserrat** и **Source Sans 3**, под лиценцата SIL Open Font License 1.1 (текстовите во `assets/fonts/OFL-*.txt`), вклучени преку пакетите Fontsource. Сликите од плакатите и фотографијата им припаѓаат на АСФАН / на нивните автори.

## Пријавување

По е-пошта на adrian.urzica@gmail.com, до 17 ноември 2026 (копчето на страницата отвора однапред пополнета е-порака, на румунски, за организаторите; алтернативи: Gmail и „Копирај ја пораката“).
