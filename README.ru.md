# Курс ASFAN – Введение в уфологию (четвёртая серия)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · **Русский** · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Версия: 0.1.0 · Последнее обновление: 2026-11-19

Сайт бесплатного онлайн-курса **«Введение в уфологию»** (четвёртая серия, 18 ноября 2026 – 26 мая 2027, по средам с 19:00 до 21:00 по времени Румынии, через ZOOM), организованного **ASFAN** – Ассоциацией по изучению неопознанных аэрокосмических явлений. Координатор: Dan D. Farcaș.

**Адрес:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Содержание

| Что | Где |
|---|---|
| Статический сайт, по одной странице на каждый язык (размещён на GitHub Pages) | корень репозитория: `index.html` (разделы: приглашение, программа, регистрация, QR) |
| Перенаправления со старых адресов (`program.html`, `sesiune-N.html` и т. д.) и страница 404 | `*.html` в корне, `404.html` |
| Собственный домен | `CNAME` (**не удалять**; `build.py` создаёт его заново) |
| Остальные 7 языков | `en/ fr/ it/ es/ pt/ de/ hu/` (та же структура; `hreflang` + `sitemap.xml`) |
| Версия в одном HTML-файле (офлайн, все языки) | создаётся в `dist/` (не коммитится); готовые варианты находятся в ветке `variante` |
| Изображения афиши, только для варианта с афишей | `src/art/` |
| Изображения, CSS, JS, шрифты, QR-коды | `assets/` |
| Календари `.ics` (по одному на каждое занятие + весь курс, для каждого языка) | `calendar/` |
| Исходники генератора и переводы | `src/` |

Две темы оформления (**Moai** и **Anzi**, по умолчанию Moai), воспроизводящие афиши курса на компьютере, с вариантами, оптимизированными для планшета и мобильного устройства.

## Повторная генерация

```bash
pip install segno pillow
python3 src/build.py          # заново генерирует сайт (8 языков) в корне репозитория
python3 src/build_single.py   # заново генерирует dist/curs-asfan-online.html

# варианты (необязательно)
SIMPLE=1 python3 src/build.py   # без производных заголовков и подписей: только текст из плана
# POSTER=1: вариант со страницей-афишей (сначала скопируйте src/art/* в assets/)
python3 src/i18n/check.py en  # проверяет перевод по ro.json
```

Тексты находятся в `src/i18n/<code>.json` (источник: `ro.json`). Для нового языка: скопируйте `ro.json`, переведите значения (сохраняя теги HTML и `{placeholders}`), добавьте код в `LANGS` в `src/build.py` и `src/build_single.py`.

## Авторство и лицензии

Код (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, см. [LICENSE](LICENSE). Не охватываются: тексты курса, логотип ASFAN, имена, оформление афиш и фотографии, которые являются © ASFAN / их авторов и используются с разрешения.

Шрифты: **Montserrat** и **Source Sans 3** по лицензии SIL Open Font License 1.1 (тексты в `assets/fonts/OFL-*.txt`), подключены через пакеты Fontsource. Изображения афиш и фотография принадлежат ASFAN / их авторам.

## Регистрация

По электронной почте на adrian.urzica@gmail.com до 17 ноября 2026 (кнопка на сайте открывает заранее заполненное письмо на румынском языке для организаторов; альтернативы: Gmail и «Скопировать сообщение»).
