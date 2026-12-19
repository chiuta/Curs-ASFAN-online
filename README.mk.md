# Курс на ASFAN – Вовед во уфологијата (четврта серија)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · **Македонски** · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Верзија: 0.1.0 · Последно ажурирање: 2026-11-19

Веб-страница на бесплатниот онлајн курс **„Вовед во уфологијата“** (четврта серија, 18 ноември 2026 – 26 мај 2027, секоја среда од 19:00 до 21:00 по романско време, преку ZOOM), организиран од **ASFAN** – Здружението за проучување на неидентификувани воздухопловно-вселенски појави. Координатор: Dan D. Farcaș.

**Адреса:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Содржина

| Што | Каде |
|---|---|
| Статична страница, една страница за секој јазик (се услужува преку GitHub Pages) | корен на репозиториумот: `index.html` (делови: покана, програма, регистрација, QR) |
| Пренасочувања од старите адреси (`program.html`, `sesiune-N.html` итн.) и страницата 404 | `*.html` во коренот, `404.html` |
| Сопствен домен | `CNAME` (**не бришете**; `build.py` го создава повторно) |
| Останатите 7 јазици | `en/ fr/ it/ es/ pt/ de/ hu/` (иста структура; `hreflang` + `sitemap.xml`) |
| Издание во една HTML датотека (офлајн, сите јазици) | се создава во `dist/` (не се додава во репозиториумот); испорачаните варијанти се во гранката `variante` |
| Слики од плакатот, само за варијантата со плакат | `src/art/` |
| Слики, CSS, JS, фонтови, QR-кодови | `assets/` |
| Календари `.ics` (по еден за секоја сесија + целиот курс, за секој јазик) | `calendar/` |
| Извор на генераторот и преводи | `src/` |

Две теми за дизајн (**Moai** и **Anzi**, по основно Moai), кои ги репродуцираат плакатите на курсот на компјутер, со варијанти оптимизирани за таблет и мобилен уред.

## Повторно генерирање

```bash
pip install segno pillow
python3 src/build.py          # повторно го генерира сајтот (8 јазици) во коренот на репозиториумот
python3 src/build_single.py   # повторно го генерира dist/curs-asfan-online.html

# варијанти (по избор)
SIMPLE=1 python3 src/build.py   # без изведени наслови/ознаки: само текстот од планот
# POSTER=1: варијантата со страница на плакатот (прво копирајте го src/art/* во assets/)
python3 src/i18n/check.py en  # го проверува преводот во однос на ro.json
```

Текстовите се во `src/i18n/<code>.json` (извор: `ro.json`). За нов јазик: копирајте го `ro.json`, преведете ги вредностите (зачувувајќи ги HTML-ознаките и `{placeholders}`), додајте го кодот во `LANGS` во `src/build.py` и `src/build_single.py`.

## Заслуги и лиценци

Код (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, видете [LICENSE](LICENSE). Не се опфатени: текстовите на курсот, логото на ASFAN, имињата, графичките решенија на плакатите и фотографиите, кои се © ASFAN / нивните автори и се користат со дозвола.

Фонтови: **Montserrat** и **Source Sans 3**, под лиценцата SIL Open Font License 1.1 (текстови во `assets/fonts/OFL-*.txt`), вклучени преку пакетите на Fontsource. Сликите од плакатите и фотографијата им припаѓаат на ASFAN / нивните автори.

## Регистрација

По е-пошта на adrian.urzica@gmail.com, до 17 ноември 2026 (копчето на страницата ја отвора однапред пополнетата е-порака, на романски, за организаторите; алтернативи: Gmail и „Копирај ја пораката“).
