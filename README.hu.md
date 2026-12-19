# ASFAN-tanfolyam – Bevezetés az ufológiába (negyedik sorozat)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · **Magyar** · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Verzió: 0.1.0 · Utolsó frissítés: 2026-11-19

Az ingyenes online **„Bevezetés az ufológiába”** tanfolyam weboldala (negyedik sorozat, 2026. november 18. – 2027. május 26., szerdánként 19:00–21:00 romániai idő szerint, ZOOM-on), amelyet az **ASFAN** – az Azonosítatlan Légi és Űrjelenségeket Kutató Egyesület – szervez. Koordinátor: Dan D. Farcaș.

**Cím:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Tartalom

| Mi | Hol |
|---|---|
| Statikus oldal, nyelvenként egy oldal (a GitHub Pages szolgálja ki) | a tároló gyökere: `index.html` (szakaszok: meghívó, program, jelentkezés, QR) |
| Átirányítások a régi címekről (`program.html`, `sesiune-N.html` stb.) és a 404-es oldal | `*.html` a gyökérben, `404.html` |
| Saját tartomány | `CNAME` (**ne töröld**; a `build.py` újra előállítja) |
| A másik 7 nyelv | `en/ fr/ it/ es/ pt/ de/ hu/` (azonos szerkezet; `hreflang` + `sitemap.xml`) |
| Egyetlen HTML-fájlos változat (offline, minden nyelv) | a `dist/` mappában készül (nincs commitolva); a kiadott változatok a `variante` ágon vannak |
| A plakát képei, csak a plakátos változathoz | `src/art/` |
| Képek, CSS, JS, betűtípusok, QR-kódok | `assets/` |
| `.ics` naptárak (alkalmanként egy + a teljes tanfolyam, nyelvenként) | `calendar/` |
| A generátor forrása és a fordítások | `src/` |

Két dizájn-téma (**Moai** és **Anzi**, alapértelmezés szerint Moai), amelyek asztali gépen a tanfolyam plakátjait követik, táblagépre és mobilra optimalizált változatokkal.

## Újragenerálás

```bash
pip install segno pillow
python3 src/build.py          # újragenerálja az oldalt (8 nyelv) a tároló gyökerében
python3 src/build_single.py   # újragenerálja a dist/curs-asfan-online.html fájlt

# változatok (nem kötelező)
SIMPLE=1 python3 src/build.py   # származtatott címek/címkék nélkül: csak a tervben szereplő szöveg
# POSTER=1: a plakátoldalas változat (előbb másold a src/art/* tartalmát az assets/ mappába)
python3 src/i18n/check.py en  # egy fordítást ellenőriz a ro.json alapján
```

A szövegek a `src/i18n/<kód>.json` fájlokban vannak (forrás: `ro.json`). Új nyelvhez: másold a `ro.json` fájlt, fordítsd le az értékeket (a HTML-címkéket és a `{helyőrzőket}` megtartva), add hozzá a kódot a `LANGS` listához a `src/build.py` és a `src/build_single.py` fájlban.

## Köszönetnyilvánítás és licencek

Kód (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, lásd [LICENSE](LICENSE). Nem vonatkozik rá: a kurzus szövegei, az ASFAN logója, a nevek, a plakátgrafikák és a fényképek, amelyek © ASFAN / szerzőik, és engedéllyel szerepelnek.

Betűtípusok: **Montserrat** és **Source Sans 3**, SIL Open Font License 1.1 alatt (szövegek: `assets/fonts/OFL-*.txt`), a Fontsource csomagokon keresztül beépítve. A plakát képei és a fénykép az ASFAN-t / szerzőiket illetik.

## Jelentkezés

E-mailben az adrian.urzica@gmail.com címre, 2026. november 17-ig (az oldal gombja megnyitja az előre kitöltött, román nyelvű e-mailt a szervezőknek; alternatívák: Gmail és „Üzenet másolása”).
