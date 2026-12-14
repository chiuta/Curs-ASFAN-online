# Kurs ASFAN – Wprowadzenie do ufologii (czwarta edycja)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.1.0 · Ostatnia aktualizacja: 19 listopada 2026

Strona internetowa bezpłatnego kursu online **„Wprowadzenie do ufologii”** (czwarta edycja, 18 listopada 2026 – 26 maja 2027, środy 19:00–21:00 czasu rumuńskiego, przez ZOOM), organizowanego przez **ASFAN** – Stowarzyszenie Badania Niezidentyfikowanych Zjawisk Lotniczo-Kosmicznych. Koordynator: Dan D. Farcaș.

**Adres:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Zawartość

| Co | Gdzie |
|---|---|
| Strona statyczna, jedna strona na język (udostępniana przez GitHub Pages) | katalog główny repozytorium: `index.html` (sekcje: zaproszenie, program, zapisy, QR) |
| Przekierowania ze starych adresów (`program.html`, `sesiune-N.html` itd.) i strona 404 | `*.html` w katalogu głównym, `404.html` |
| Domena własna | `CNAME` (**nie usuwać**; `build.py` generuje go ponownie) |
| Pozostałe 7 języków | `en/ fr/ it/ es/ pt/ de/ hu/` (ta sama struktura; `hreflang` + `sitemap.xml`) |
| Edycja HTML w jednym pliku (offline, wszystkie języki) | generowana w `dist/` (nie jest zatwierdzana w repozytorium); dostarczone warianty znajdują się w gałęzi `variante` |
| Obrazy plakatów, tylko dla wariantu plakatowego | `src/art/` |
| Obrazy, CSS, JS, czcionki, kody QR | `assets/` |
| Kalendarze `.ics` (jeden na sesję + cały kurs, dla każdego języka) | `calendar/` |
| Kod źródłowy generatora i tłumaczenia | `src/` |

Dwa motywy graficzne (**Moai** i **Anzi**, domyślnie Moai), odtwarzające plakaty kursu na komputerach, z wariantami zoptymalizowanymi dla tabletów i telefonów.

## Regeneracja

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Teksty znajdują się w `src/i18n/<code>.json` (źródło: `ro.json`). Aby dodać nowy język: skopiuj `ro.json`, przetłumacz wartości (zachowując znaczniki HTML i `{placeholders}`), dodaj kod do `LANGS` w `src/build.py` i `src/build_single.py`.

## Autorzy i licencje

Czcionki: **Montserrat** i **Source Sans 3**, na licencji SIL Open Font License 1.1 (teksty w `assets/fonts/OFL-*.txt`), dołączone za pośrednictwem pakietów Fontsource. Obrazy plakatów i fotografia należą do ASFAN / ich autorów.

## Zapisy

Pocztą elektroniczną na adres adrian.urzica@gmail.com, do 17 listopada 2026 (przycisk na stronie otwiera wstępnie wypełnioną wiadomość e-mail, po rumuńsku, do organizatorów; alternatywy: Gmail i „Kopiuj wiadomość”).
