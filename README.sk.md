# Kurz ASFAN – Úvod do ufológie (štvrtá séria)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Verzia: 0.1.0 · Posledná aktualizácia: 2026-11-19

Webová stránka bezplatného online kurzu **„Úvod do ufológie“** (štvrtá séria, 18. novembra 2026 – 26. mája 2027, v stredu od 19:00 do 21:00 rumunského času, cez ZOOM), ktorý organizuje **ASFAN** – Asociácia pre štúdium neidentifikovaných aerokozmických javov. Koordinátor: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Obsah

| Čo | Kde |
|---|---|
| Statická stránka, jedna stránka pre každý jazyk (poskytuje GitHub Pages) | koreň repozitára: `index.html` (sekcie: pozvánka, program, registrácia, QR) |
| Presmerovania zo starých adries (`program.html`, `sesiune-N.html` atď.) a stránka 404 | `*.html` v koreni, `404.html` |
| Vlastná doména | `CNAME` (**nemazať**; `build.py` ho znova vytvára) |
| Ďalších 7 jazykov | `en/ fr/ it/ es/ pt/ de/ hu/` (rovnaká štruktúra; `hreflang` + `sitemap.xml`) |
| Edícia v jedinom súbore HTML (offline, všetky jazyky) | vytvára sa v `dist/` (nie je v repozitári); dodané varianty sú vo vetve `variante` |
| Obrázky plagátu, iba pre variant s plagátom | `src/art/` |
| Obrázky, CSS, JS, písma, QR kódy | `assets/` |
| Kalendáre `.ics` (jeden pre každé stretnutie + celý kurz, pre každý jazyk) | `calendar/` |
| Zdroj generátora a preklady | `src/` |

Dve dizajnové témy (**Moai** a **Anzi**, predvolene Moai), ktoré na počítači reprodukujú plagáty kurzu, s variantmi optimalizovanými pre tablet a mobil.

## Opätovné generovanie

```bash
pip install segno pillow
python3 src/build.py          # znova generuje stránku (8 jazykov) v koreni repozitára
python3 src/build_single.py   # znova generuje dist/curs-asfan-online.html

# varianty (voliteľné)
SIMPLE=1 python3 src/build.py   # bez odvodených nadpisov/popisiek: iba text z plánu
# POSTER=1: variant so stránkou plagátu (najprv skopírujte src/art/* do assets/)
python3 src/i18n/check.py en  # overuje preklad voči ro.json
```

Texty sú v `src/i18n/<code>.json` (zdroj: `ro.json`). Pre nový jazyk: skopírujte `ro.json`, preložte hodnoty (zachovajúc značky HTML a `{placeholders}`), pridajte kód do `LANGS` v `src/build.py` a `src/build_single.py`.

## Autorstvo a licencie

Kód (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, pozri [LICENSE](LICENSE). Nevzťahuje sa na: texty kurzu, logo ASFAN, mená, grafiku plagátov a fotografie, ktoré sú © ASFAN / ich autorov a používajú sa s povolením.

Písma: **Montserrat** a **Source Sans 3** pod licenciou SIL Open Font License 1.1 (texty v `assets/fonts/OFL-*.txt`), zahrnuté cez balíky Fontsource. Obrázky plagátu a fotografia patria ASFAN / ich autorom.

## Registrácia

E-mailom na adrian.urzica@gmail.com do 17. novembra 2026 (tlačidlo na stránke otvorí vopred vyplnený e-mail v rumunčine pre organizátorov; alternatívy: Gmail a „Kopírovať správu“).
