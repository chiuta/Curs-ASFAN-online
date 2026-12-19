# Курс ASFAN – Вступ до уфології (четверта серія)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · **Українська** · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Версія: 0.1.0 · Останнє оновлення: 2026-11-19

Вебсайт безкоштовного онлайн-курсу **«Вступ до уфології»** (четверта серія, 18 листопада 2026 – 26 травня 2027, щосереди з 19:00 до 21:00 за часом Румунії, через ZOOM), який організовує **ASFAN** – Асоціація з вивчення невпізнаних аерокосмічних явищ. Координатор: Dan D. Farcaș.

**Адреса:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Зміст

| Що | Де |
|---|---|
| Статичний сайт, одна сторінка для кожної мови (обслуговується GitHub Pages) | корінь репозиторію: `index.html` (розділи: запрошення, програма, реєстрація, QR) |
| Перенаправлення зі старих адрес (`program.html`, `sesiune-N.html` тощо) і сторінка 404 | `*.html` у корені, `404.html` |
| Власний домен | `CNAME` (**не видаляти**; `build.py` генерує його заново) |
| Інші 7 мов | `en/ fr/ it/ es/ pt/ de/ hu/` (та сама структура; `hreflang` + `sitemap.xml`) |
| Версія в одному HTML-файлі (офлайн, усі мови) | створюється в `dist/` (не комітиться); надані варіанти – у гілці `variante` |
| Зображення афіші, лише для варіанта з афішею | `src/art/` |
| Зображення, CSS, JS, шрифти, QR-коди | `assets/` |
| Календарі `.ics` (по одному на заняття + весь курс, для кожної мови) | `calendar/` |
| Джерело генератора та переклади | `src/` |

Дві теми оформлення (**Moai** і **Anzi**, за замовчуванням Moai), що відтворюють афіші курсу на комп’ютері, з варіантами, оптимізованими для планшета та мобільного пристрою.

## Повторна генерація

```bash
pip install segno pillow
python3 src/build.py          # повторно генерує сайт (8 мов) у корені репозиторію
python3 src/build_single.py   # повторно генерує dist/curs-asfan-online.html

# варіанти (необов’язково)
SIMPLE=1 python3 src/build.py   # без похідних заголовків і підписів: лише текст із плану
# POSTER=1: варіант зі сторінкою-афішею (спершу скопіюйте src/art/* до assets/)
python3 src/i18n/check.py en  # перевіряє переклад відносно ro.json
```

Тексти містяться в `src/i18n/<code>.json` (джерело: `ro.json`). Для нової мови: скопіюйте `ro.json`, перекладіть значення (зберігаючи теги HTML і `{placeholders}`), додайте код до `LANGS` у `src/build.py` і `src/build_single.py`.

## Авторство та ліцензії

Код (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, див. [LICENSE](LICENSE). Не охоплено: тексти курсу, логотип ASFAN, назви, графіка афіш і фотографії, які є © ASFAN / їхніх авторів і використовуються з дозволу.

Шрифти: **Montserrat** і **Source Sans 3**, за ліцензією SIL Open Font License 1.1 (тексти в `assets/fonts/OFL-*.txt`), підключені через пакети Fontsource. Зображення афіш і фотографія належать ASFAN / їхнім авторам.

## Реєстрація

Електронною поштою на adrian.urzica@gmail.com до 17 листопада 2026 (кнопка на сайті відкриває попередньо заповнений лист румунською мовою для організаторів; альтернативи: Gmail і «Скопіювати повідомлення»).
