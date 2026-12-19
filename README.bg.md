# Курс на ASFAN – Въведение в уфологията (четвърта серия)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · **Български** · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Версия: 0.1.0 · Последна актуализация: 2026-11-19

Уебсайт на безплатния онлайн курс **„Въведение в уфологията“** (четвърта серия, 18 ноември 2026 – 26 май 2027, всяка сряда от 19:00 до 21:00 румънско време, чрез ZOOM), организиран от **ASFAN** – Асоциацията за изучаване на неидентифицирани аерокосмически явления. Координатор: Dan D. Farcaș.

**Адрес:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Съдържание

| Какво | Къде |
|---|---|
| Статичен сайт, една страница за всеки език (обслужва се от GitHub Pages) | корен на хранилището: `index.html` (раздели: покана, програма, регистрация, QR) |
| Пренасочвания от старите адреси (`program.html`, `sesiune-N.html` и т.н.) и страницата 404 | `*.html` в корена, `404.html` |
| Собствен домейн | `CNAME` (**не изтривайте**; `build.py` го създава отново) |
| Останалите 7 езика | `en/ fr/ it/ es/ pt/ de/ hu/` (същата структура; `hreflang` + `sitemap.xml`) |
| Издание в един HTML файл (офлайн, всички езици) | създава се в `dist/` (не се добавя в хранилището); предоставените варианти са в клона `variante` |
| Изображения на плаката, само за варианта с плакат | `src/art/` |
| Изображения, CSS, JS, шрифтове, QR кодове | `assets/` |
| Календари `.ics` (по един за всяка сесия + целият курс, за всеки език) | `calendar/` |
| Изходен код на генератора и преводи | `src/` |

Две теми за дизайн (**Moai** и **Anzi**, по подразбиране Moai), които възпроизвеждат плакатите на курса на компютър, с варианти, оптимизирани за таблет и мобилно устройство.

## Повторно генериране

```bash
pip install segno pillow
python3 src/build.py          # генерира отново сайта (8 езика) в корена на хранилището
python3 src/build_single.py   # генерира отново dist/curs-asfan-online.html

# варианти (по избор)
SIMPLE=1 python3 src/build.py   # без производни заглавия/етикети: само текстът от плана
# POSTER=1: вариантът със страница на плаката (първо копирайте src/art/* в assets/)
python3 src/i18n/check.py en  # проверява превод спрямо ro.json
```

Текстовете са в `src/i18n/<code>.json` (източник: `ro.json`). За нов език: копирайте `ro.json`, преведете стойностите (запазвайки HTML таговете и `{placeholders}`), добавете кода в `LANGS` в `src/build.py` и `src/build_single.py`.

## Авторство и лицензи

Код (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, вж. [LICENSE](LICENSE). Не са обхванати: текстовете на курса, логото на ASFAN, имената, графичното оформление на плакатите и фотографиите, които са © ASFAN / техните автори и се използват с разрешение.

Шрифтове: **Montserrat** и **Source Sans 3** под лиценза SIL Open Font License 1.1 (текстове в `assets/fonts/OFL-*.txt`), включени чрез пакетите на Fontsource. Изображенията на плаката и фотографията принадлежат на ASFAN / техните автори.

## Регистрация

По имейл на adrian.urzica@gmail.com до 17 ноември 2026 (бутонът на сайта отваря предварително попълнен имейл на румънски за организаторите; алтернативи: Gmail и „Копиране на съобщението“).
