# Kurz ASFAN – Úvod do ufológie (štvrtá séria)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.1.0 · Posledná aktualizácia: 19. 11. 2026

Webová stránka bezplatného online kurzu **„Úvod do ufológie“** (štvrtá séria, 18. novembra 2026 – 26. mája 2027, v stredu 19:00–21:00 rumunského času, cez ZOOM), ktorý organizuje **ASFAN** – Združenie pre štúdium neidentifikovaných aerokozmických javov. Koordinátor: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Obsah

| Čo | Kde |
|---|---|
| Statická stránka, jedna stránka pre každý jazyk (poskytuje GitHub Pages) | koreň repozitára: `index.html` (sekcie: pozvánka, program, registrácia, QR) |
| Presmerovania zo starých adries (`program.html`, `sesiune-N.html` atď.) a stránka 404 | `*.html` v koreni, `404.html` |
| Vlastná doména | `CNAME` (**nemazať**; `build.py` ho znovu vygeneruje) |
| Ďalších 7 jazykov | `en/ fr/ it/ es/ pt/ de/ hu/` (rovnaká štruktúra; `hreflang` + `sitemap.xml`) |
| Jednosúborové HTML vydanie (offline, všetky jazyky) | generuje sa v `dist/` (necommituje sa); dodané varianty sú vo vetve `variante` |
| Obrázky plagátov, iba pre variant s plagátom | `src/art/` |
| Obrázky, CSS, JS, písma, QR kódy | `assets/` |
| Kalendáre `.ics` (jeden na reláciu + celý kurz, pre každý jazyk) | `calendar/` |
| Zdrojový kód generátora a preklady | `src/` |

Dve dizajnové témy (**Moai** a **Anzi**, predvolená je Moai), ktoré na počítači reprodukujú plagáty kurzu, s variantmi optimalizovanými pre tablet a mobil.

## Opätovné generovanie

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Texty sú v `src/i18n/<code>.json` (zdroj: `ro.json`). Pre nový jazyk: skopírujte `ro.json`, preložte hodnoty (zachovajúc značky HTML a `{placeholders}`), pridajte kód do `LANGS` v `src/build.py` a `src/build_single.py`.

## Poďakovanie a licencie

Písma: **Montserrat** a **Source Sans 3**, pod licenciou SIL Open Font License 1.1 (texty v `assets/fonts/OFL-*.txt`), zahrnuté prostredníctvom balíkov Fontsource. Obrázky plagátov a fotografia patria združeniu ASFAN / ich autorom.

## Registrácia

E-mailom na adrian.urzica@gmail.com do 17. novembra 2026 (tlačidlo na stránke otvorí vopred vyplnený e-mail v rumunčine pre organizátorov; alternatívy: Gmail a „Kopírovať správu“).
