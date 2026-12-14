# Курс ASFAN – Вступ до уфології (четверта серія)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · **Українська** · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Версія: 0.1.0 · Останнє оновлення: 19.11.2026

Вебсайт безкоштовного онлайн-курсу **«Вступ до уфології»** (четверта серія, 18 листопада 2026 – 26 травня 2027, середа, 19:00–21:00 за румунським часом, через ZOOM), організованого **ASFAN** – Асоціацією з вивчення невпізнаних аерокосмічних явищ. Координатор: Dan D. Farcaș.

**Адреса:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Зміст

| Що | Де |
|---|---|
| Статичний сайт, одна сторінка для кожної мови (на GitHub Pages) | корінь репозиторію: `index.html` (розділи: запрошення, програма, реєстрація, QR) |
| Перенаправлення зі старих адрес (`program.html`, `sesiune-N.html` тощо) і сторінка 404 | `*.html` у корені, `404.html` |
| Власний домен | `CNAME` (**не видаляти**; `build.py` відновлює його) |
| Решта 7 мов | `en/ fr/ it/ es/ pt/ de/ hu/` (та сама структура; `hreflang` + `sitemap.xml`) |
| Однофайлове HTML-видання (офлайн, усі мови) | генерується в `dist/` (не комітиться); передані варіанти є в гілці `variante` |
| Зображення плакатів, лише для варіанта з плакатом | `src/art/` |
| Зображення, CSS, JS, шрифти, QR-коди | `assets/` |
| Календарі `.ics` (по одному на кожну сесію + увесь курс, для кожної мови) | `calendar/` |
| Код генератора та переклади | `src/` |

Дві теми оформлення (**Moai** та **Anzi**, за замовчуванням Moai), що відтворюють плакати курсу на робочому столі, з варіантами, оптимізованими для планшета й мобільного пристрою.

## Відновлення (регенерація)

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Тексти містяться в `src/i18n/<code>.json` (джерело: `ro.json`). Для нової мови: скопіюйте `ro.json`, перекладіть значення (зберігаючи теги HTML і `{placeholders}`), додайте код до `LANGS` у `src/build.py` і `src/build_single.py`.

## Подяки та ліцензії

Шрифти: **Montserrat** і **Source Sans 3**, за ліцензією SIL Open Font License 1.1 (тексти в `assets/fonts/OFL-*.txt`), підключені через пакети Fontsource. Зображення плакатів і фотографія належать ASFAN / їхнім авторам.

## Реєстрація

Електронною поштою на adrian.urzica@gmail.com до 17 листопада 2026 (кнопка на сайті відкриває попередньо заповнений лист румунською мовою для організаторів; альтернативи: Gmail і «Копіювати повідомлення»).
