# ASFAN курс – Увод у уфологију (четврта серија)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · **Српски** · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Верзија: 0.1.0 · Последње ажурирање: 19. 11. 2026.

Веб-сајт бесплатног онлајн курса **„Увод у уфологију”** (четврта серија, 18. новембар 2026 – 26. мај 2027, средом, 19:00–21:00 по румунском времену, преко ZOOM-а), који организује **ASFAN** – Удружење за проучавање неидентификованих аеро-свемирских појава. Координатор: Dan D. Farcaș.

**Адреса:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Садржај

| Шта | Где |
|---|---|
| Статички сајт, једна страница по језику (служи га GitHub Pages) | корен репозиторијума: `index.html` (одељци: позив, програм, пријава, QR) |
| Преусмеравања са старих адреса (`program.html`, `sesiune-N.html` итд.) и страница 404 | `*.html` у корену, `404.html` |
| Сопствени домен | `CNAME` (**не бришите**; `build.py` га поново генерише) |
| Осталих 7 језика | `en/ fr/ it/ es/ pt/ de/ hu/` (иста структура; `hreflang` + `sitemap.xml`) |
| Издање као једна HTML датотека (ван мреже, сви језици) | генерише се у `dist/` (није у комиту); достављене варијанте су у грани `variante` |
| Слике плаката, само за варијанту са плакатом | `src/art/` |
| Слике, CSS, JS, фонтови, QR кодови | `assets/` |
| Календари `.ics` (по један за сваку сесију + цео курс, за сваки језик) | `calendar/` |
| Изворни код генератора и преводи | `src/` |

Две теме дизајна (**Moai** и **Anzi**, подразумевана је Moai), које дочаравају плакате курса на рачунару, са варијантама оптимизованим за таблет и мобилни.

## Поновно генерисање

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Текстови се налазе у `src/i18n/<code>.json` (извор: `ro.json`). За нови језик: копирајте `ro.json`, преведите вредности (задржавајући HTML ознаке и `{placeholders}`), додајте шифру у `LANGS` у `src/build.py` и `src/build_single.py`.

## Заслуге и лиценце

Фонтови: **Montserrat** и **Source Sans 3**, под лиценцом SIL Open Font License 1.1 (текстови у `assets/fonts/OFL-*.txt`), укључени преко пакета Fontsource. Слике плаката и фотографија припадају удружењу ASFAN / њиховим ауторима.

## Пријава

Путем е-поште на adrian.urzica@gmail.com, до 17. новембра 2026. (дугме на сајту отвара унапред попуњену е-пошту, на румунском, за организаторе; алтернативе: Gmail и „Копирај поруку”).
