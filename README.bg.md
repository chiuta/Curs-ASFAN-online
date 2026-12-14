# Курс на ASFAN – Въведение в уфологията (четвърта серия)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · **Български** · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Версия: 0.1.0 · Последна актуализация: 19.11.2026 г.

Уебсайт на безплатния онлайн курс **„Въведение в уфологията“** (четвърта серия, 18 ноември 2026 – 26 май 2027 г., сряда, 19:00–21:00 румънско време, чрез ZOOM), организиран от **ASFAN** – Асоциацията за изучаване на неидентифицирани аерокосмически явления. Координатор: Dan D. Farcaș.

**Адрес:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Съдържание

| Какво | Къде |
|---|---|
| Статичен сайт, една страница за всеки език (предоставя се от GitHub Pages) | корен на хранилището: `index.html` (раздели: покана, програма, записване, QR) |
| Пренасочвания от старите адреси (`program.html`, `sesiune-N.html` и др.) и страницата 404 | `*.html` в корена, `404.html` |
| Собствен домейн | `CNAME` (**не изтривайте**; `build.py` го генерира наново) |
| Останалите 7 езика | `en/ fr/ it/ es/ pt/ de/ hu/` (същата структура; `hreflang` + `sitemap.xml`) |
| Издание като един HTML файл (офлайн, всички езици) | генерира се в `dist/` (не се комитва); доставените варианти са в клона `variante` |
| Изображения на плакати, само за варианта с плакат | `src/art/` |
| Изображения, CSS, JS, шрифтове, QR кодове | `assets/` |
| Календари `.ics` (по един за всяка сесия + целият курс, за всеки език) | `calendar/` |
| Изходен код на генератора и преводи | `src/` |

Две теми на дизайна (**Moai** и **Anzi**, по подразбиране Moai), които възпроизвеждат плакатите на курса на настолен компютър, с варианти, оптимизирани за таблет и мобилно устройство.

## Повторно генериране

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Текстовете са в `src/i18n/<code>.json` (източник: `ro.json`). За нов език: копирайте `ro.json`, преведете стойностите (запазвайки HTML таговете и `{placeholders}`), добавете кода в `LANGS` в `src/build.py` и `src/build_single.py`.

## Благодарности и лицензи

Шрифтове: **Montserrat** и **Source Sans 3**, под лиценза SIL Open Font License 1.1 (текстове в `assets/fonts/OFL-*.txt`), включени чрез пакетите на Fontsource. Изображенията на плакатите и фотографията принадлежат на ASFAN / техните автори.

## Записване

По имейл на adrian.urzica@gmail.com до 17 ноември 2026 г. (бутонът на сайта отваря предварително попълнен имейл на румънски за организаторите; алтернативи: Gmail и „Копиране на съобщението“).
