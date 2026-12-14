# Курс АСФАН – Вступ до уфолоґії (штварта серія)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · **Русиньскый язык** · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Верзія: 0.1.0 · Остатнє актуалізованя: 19. новембра 2026

Веб-сайт беззаплатного онлайн курсу **„Вступ до уфолоґії“** (штварта серія, 18. новембра 2026 – 26. мая 2027, в середы 19:00–21:00 по румунскым часу, през ZOOM), котрый орґанізує **АСФАН** – Асоціація про дослідженя неідентифікованых аеровесмірных явів. Координатор: Дан Д. Фарчаш.

**Адреса:** <https://curs.asfan.online> · **АСФАН:** <https://www.asfanufo.ro>

## Зміст

| Што | Дє |
|---|---|
| Статічный сайт, єдна сторінка про кажды язык (достаєся през GitHub Pages) | корінь репозіторія: `index.html` (секції: запрошіня, програм, записованя, QR) |
| Переспрямованя зо старых адрес (`program.html`, `sesiune-N.html` і далей) і сторінка 404 | `*.html` в корені, `404.html` |
| Властна домена | `CNAME` (**не змазовати**; `build.py` го знова ґенерує) |
| Другых 7 языків | `en/ fr/ it/ es/ pt/ de/ hu/` (тота сама структура; `hreflang` + `sitemap.xml`) |
| Едіція HTML в єдным файлі (офлайн, вшыткы языкы) | ґенеруєся в `dist/` (не комітуєся); доставлены варіанты суть на ветві `variante` |
| Образы плакатів, лем про варіант з плакатом | `src/art/` |
| Образы, CSS, JS, шріфты, QR коды | `assets/` |
| Календаре `.ics` (єден на сесію + цілый курс, про кажды язык) | `calendar/` |
| Выходный код ґенератора і переклады | `src/` |

Двє теми дізайну (**Moai** і **Anzi**, предвыбрана Moai), котры на компʼутері репродукують плакаты курсу, з варіантами оптімалізованыма про таблет і мобіл.

## Реґенерація

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Тексты суть в `src/i18n/<code>.json` (жерело: `ro.json`). Про новый язык: скопіруйте `ro.json`, переложте значіня (зохабляючі HTML теґы і `{placeholders}`), додайте код до `LANGS` в `src/build.py` і `src/build_single.py`.

## Подякы і ліцензії

Шріфты: **Montserrat** і **Source Sans 3**, під ліцензіёв SIL Open Font License 1.1 (тексты в `assets/fonts/OFL-*.txt`), включены през пакеты Fontsource. Образы плакатів і фотоґрафія належать АСФАН / їх авторам.

## Записованя

Електронічнов поштов на adrian.urzica@gmail.com, до 17. новембра 2026 (кнопка на сайті отворят наперед выповнєный імейл, по румунскы, про орґанізаторів; альтернатівы: Gmail і „Копіровати повідомліня“).
