# Курс ASFAN – Уведжіня до уфолоґії (штварта серія)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · **Русиньскый язык** · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Верзія: 0.1.0 · Остатнє обновлїня: 2026-11-19

Веб-сторінка безплатного онлайн курсу **«Уведжіня до уфолоґії»** (штварта серія, 18. новембра 2026 – 26. мая 2027, в середы од 19:00 до 21:00 по румуньскім часї, через ZOOM), котрый орґанізує **ASFAN** – Асоціація про вивчованя неідентіфікованых аерокосмічных явищ. Координатор: Dan D. Farcaș.

**Адреса:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Змист

| Што | Де |
|---|---|
| Статічна сторінка, єдна сторінка про кажду мову (ся обслугує через GitHub Pages) | корінь репозіторія: `index.html` (части: запрошіня, програма, реґістрація, QR) |
| Переспрямованя зо старых адрес (`program.html`, `sesiune-N.html` і т. д.) і сторінка 404 | `*.html` в корени, `404.html` |
| Властна доміна | `CNAME` (**не вымазуйте**; `build.py` го наново створює) |
| Іншых 7 мов | `en/ fr/ it/ es/ pt/ de/ hu/` (тота сама структура; `hreflang` + `sitemap.xml`) |
| Верзія в єднім HTML файлї (офлайн, вшыткы мовы) | ся створює в `dist/` (не додає ся до репозіторія); достачены варіанты суть в ґілцї `variante` |
| Образкы плаката, лем про варіант з плакатом | `src/art/` |
| Образкы, CSS, JS, пісма, QR кодикы | `assets/` |
| Календаре `.ics` (по єден про каждый термін + цілый курс, про кажду мову) | `calendar/` |
| Жрідло ґенератора і переклады | `src/` |

Дві темы выгляду (**Moai** і **Anzi**, по основнім наставліню Moai), котры на компютері воспроізводжують плакаты курсу, з варіантами оптімалізованыма про таблет і мобіл.

## Наново ґенеруваня

```bash
pip install segno pillow
python3 src/build.py          # наново ґенерує сайт (8 мов) в корени репозіторія
python3 src/build_single.py   # наново ґенерує dist/curs-asfan-online.html

# варіанты (не конче)
SIMPLE=1 python3 src/build.py   # без одвоженых надписів/етікет: лем текст з плану
# POSTER=1: варіант зо сторінков плаката (наперед скопіруйте src/art/* до assets/)
python3 src/i18n/check.py en  # проверює переклад проти ro.json
```

Тексты суть в `src/i18n/<code>.json` (жрідло: `ro.json`). Про нову мову: скопіруйте `ro.json`, переложте значіня (зберіжте теґы HTML і `{placeholders}`), додайте код до `LANGS` в `src/build.py` і `src/build_single.py`.

## Авторы і ліценції

Код (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, позрите [LICENSE](LICENSE). Не обсяговані: тексты курсу, лого ASFAN, мена, ґрафіка плакатів і фотоґрафії, котры суть © ASFAN / іх авторів і хоснуются з позволіном.

Пісма: **Montserrat** і **Source Sans 3** під ліценціёв SIL Open Font License 1.1 (тексты в `assets/fonts/OFL-*.txt`), включены през пакеты Fontsource. Образкы плакатів і фотоґрафія належать ASFAN / іх авторам.

## Реґістрація

Через е-пошту на adrian.urzica@gmail.com до 17. новембра 2026 (кнопка на сторінцї отворює наперед выповненый е-лист, по румуньскы, про орґанізаторів; альтернативы: Gmail і «Копіровати повідомлїня»).
