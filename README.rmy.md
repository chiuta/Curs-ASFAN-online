# Kursos ASFAN – Anglal ando ufologia (o shtarto serialo)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 0.1.0 · Palutni neverdipe: 19.11.2026

O sajto le bilovengere online-kursosko **„Anglal ando ufologia“** (shtarto serialo, 18 noemvrie 2026 – 26 maiosko 2027, ando trito de kurkesko, 19:00–21:00 ando vakti la Rumuniakoro, prekal ZOOM), kerdo katar **ASFAN** – i Asociacia pala siklyovipe le ashunde aerokosmikone fenomenengo. Koordonatori: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## So si andre

| So | Kaj |
|---|---|
| Statikano sajto, jek patrin gasavi ek chhib (le GitHub Pages) | koreno le repozitoriosko: `index.html` (kotora: akharipe, programa, qhidipe, QR) |
| Fradipe katar le purane adrese (`program.html`, `sesiune-N.html` thaj aver) thaj i patrin 404 | `*.html` ando koreno, `404.html` |
| Kodralo domeno | `CNAME` (**ma chinde**; `build.py` les kerel palpale) |
| Le avre 7 chhiba | `en/ fr/ it/ es/ pt/ de/ hu/` (i ista struktura; `hreflang` + `sitemap.xml`) |
| Editia HTML ando jek fajlo (offline, sa le chhiba) | kerdi ando `dist/` (na si commit-isardi); le dine variante si ando `variante` |
| Fotografie le afishenge, numa le varianteske le afishesa | `src/art/` |
| Fotografie, CSS, JS, fontura, QR-kodura | `assets/` |
| Kalendara `.ics` (jek vash sa e sesia + o sasto kursos, vash sa e chhib) | `calendar/` |
| O kodo le kerutnesko thaj le prevodura | `src/` |

Duj themes le dizainosko (**Moai** thaj **Anzi**, sar kerdo-kerdo Moai), save kerena palpale le afishen le kursosko pe desktop, le variantenca optimizime vash tableta thaj mobili.

## Palpale kerdipe

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

O teksturi si ando `src/i18n/<code>.json` (rig: `ro.json`). Vash nevi chhib: kopiisar `ro.json`, prevodisar le valutura (rakhindoj le taguren HTML thaj `{placeholders}`), thav o kodo ando `LANGS` ando `src/build.py` thaj `src/build_single.py`.

## Kreditura thaj licenci

Fontura: **Montserrat** thaj **Source Sans 3**, tele SIL Open Font License 1.1 (teksturi ando `assets/fonts/OFL-*.txt`), inkerde prekal le pakecha Fontsource. E fotografie le afishenge thaj e fotografia si le ASFAN / lengere kerutnenge.

## Qhidipe

Prekal e-mail ko adrian.urzica@gmail.com, dji ko 17 noemvrie 2026 (o buton pe sajto putrel o e-mail kerdo angleder, ando rumunikani chhib, vash le organizatorura; avre droma: Gmail thaj „Kopiisar e mesaji“).
