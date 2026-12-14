# Курс ASFAN – Введение в уфологию (четвёртая серия)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · **Русский** · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Версия: 0.1.0 · Последнее обновление: 19.11.2026

Сайт бесплатного онлайн-курса **«Введение в уфологию»** (четвёртая серия, 18 ноября 2026 – 26 мая 2027, по средам, 19:00–21:00 по румынскому времени, через ZOOM), организованного **ASFAN** – Ассоциацией по изучению неопознанных аэрокосмических явлений. Координатор: Dan D. Farcaș.

**Адрес:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Содержание

| Что | Где |
|---|---|
| Статический сайт, одна страница на каждый язык (размещён на GitHub Pages) | корень репозитория: `index.html` (разделы: приглашение, программа, регистрация, QR) |
| Перенаправления со старых адресов (`program.html`, `sesiune-N.html` и т. д.) и страница 404 | `*.html` в корне, `404.html` |
| Собственный домен | `CNAME` (**не удалять**; `build.py` создаёт его заново) |
| Остальные 7 языков | `en/ fr/ it/ es/ pt/ de/ hu/` (та же структура; `hreflang` + `sitemap.xml`) |
| Однофайловое HTML-издание (офлайн, все языки) | генерируется в `dist/` (не коммитится); переданные варианты находятся в ветке `variante` |
| Изображения плакатов, только для варианта с плакатом | `src/art/` |
| Изображения, CSS, JS, шрифты, QR-коды | `assets/` |
| Календари `.ics` (по одному на каждое занятие + весь курс, для каждого языка) | `calendar/` |
| Исходный код генератора и переводы | `src/` |

Две темы оформления (**Moai** и **Anzi**, по умолчанию Moai), воспроизводящие плакаты курса на настольных компьютерах, с вариантами, оптимизированными для планшета и мобильных устройств.

## Повторная генерация

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Тексты находятся в `src/i18n/<code>.json` (источник: `ro.json`). Для нового языка: скопируйте `ro.json`, переведите значения (сохраняя HTML-теги и `{placeholders}`), добавьте код в `LANGS` в `src/build.py` и `src/build_single.py`.

## Благодарности и лицензии

Шрифты: **Montserrat** и **Source Sans 3**, по лицензии SIL Open Font License 1.1 (тексты в `assets/fonts/OFL-*.txt`), подключены через пакеты Fontsource. Изображения плакатов и фотография принадлежат ASFAN / их авторам.

## Регистрация

По электронной почте на adrian.urzica@gmail.com до 17 ноября 2026 (кнопка на сайте открывает заранее заполненное письмо на румынском языке для организаторов; альтернативы: Gmail и «Скопировать сообщение»).
