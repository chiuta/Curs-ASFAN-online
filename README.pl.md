# Kurs ASFAN – Wprowadzenie do ufologii (czwarta seria)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Wersja: 0.1.0 · Ostatnia aktualizacja: 2026-11-19

Strona internetowa bezpłatnego kursu online **„Wprowadzenie do ufologii”** (czwarta seria, 18 listopada 2026 – 26 maja 2027, w środy od 19:00 do 21:00 czasu rumuńskiego, przez ZOOM), organizowanego przez **ASFAN** – Stowarzyszenie Badań nad Niezidentyfikowanymi Zjawiskami Aerokosmicznymi. Koordynator: Dan D. Farcaș.

**Adres:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Zawartość

| Co | Gdzie |
|---|---|
| Statyczna strona, jedna strona dla każdego języka (udostępniana przez GitHub Pages) | katalog główny repozytorium: `index.html` (sekcje: zaproszenie, program, rejestracja, QR) |
| Przekierowania ze starych adresów (`program.html`, `sesiune-N.html` itd.) i strona 404 | `*.html` w katalogu głównym, `404.html` |
| Własna domena | `CNAME` (**nie usuwać**; `build.py` generuje go ponownie) |
| Pozostałe 7 języków | `en/ fr/ it/ es/ pt/ de/ hu/` (ta sama struktura; `hreflang` + `sitemap.xml`) |
| Wersja w jednym pliku HTML (offline, wszystkie języki) | generowana w `dist/` (nie jest w repozytorium); dostarczone warianty znajdują się w gałęzi `variante` |
| Obrazy plakatu, tylko dla wariantu z plakatem | `src/art/` |
| Obrazy, CSS, JS, czcionki, kody QR | `assets/` |
| Kalendarze `.ics` (po jednym dla każdej sesji + cały kurs, dla każdego języka) | `calendar/` |
| Źródła generatora i tłumaczenia | `src/` |

Dwa motywy graficzne (**Moai** i **Anzi**, domyślnie Moai), odtwarzające plakaty kursu na komputerze, z wariantami zoptymalizowanymi pod tablet i telefon.

## Ponowne generowanie

```bash
pip install segno pillow
python3 src/build.py          # ponownie generuje stronę (8 języków) w katalogu głównym repozytorium
python3 src/build_single.py   # ponownie generuje dist/curs-asfan-online.html

# warianty (opcjonalnie)
SIMPLE=1 python3 src/build.py   # bez wyprowadzonych tytułów/etykiet: tylko tekst z planu
# POSTER=1: wariant ze stroną plakatu (najpierw skopiuj src/art/* do assets/)
python3 src/i18n/check.py en  # sprawdza tłumaczenie względem ro.json
```

Teksty znajdują się w `src/i18n/<code>.json` (źródło: `ro.json`). Aby dodać nowy język: skopiuj `ro.json`, przetłumacz wartości (zachowując znaczniki HTML i `{placeholders}`), dodaj kod do `LANGS` w `src/build.py` i `src/build_single.py`.

## Autorzy i licencje

Kod (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, zob. [LICENSE](LICENSE). Nie obejmuje: tekstów kursu, logo ASFAN, nazw, grafik plakatów i fotografii, które są © ASFAN / ich autorów i są używane za zgodą.

Czcionki: **Montserrat** i **Source Sans 3** na licencji SIL Open Font License 1.1 (teksty w `assets/fonts/OFL-*.txt`), dołączone za pośrednictwem pakietów Fontsource. Obrazy plakatów i fotografia należą do ASFAN / ich autorów.

## Rejestracja

E-mailem na adres adrian.urzica@gmail.com do 17 listopada 2026 (przycisk na stronie otwiera wstępnie wypełnioną wiadomość e-mail, po rumuńsku, dla organizatorów; alternatywy: Gmail i „Kopiuj wiadomość”).
