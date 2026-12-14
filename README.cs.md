# Kurz ASFAN – Úvod do ufologie (čtvrtá řada)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.1.0 · Poslední aktualizace: 19. 11. 2026

Web bezplatného online kurzu **„Úvod do ufologie“** (čtvrtá řada, 18. listopadu 2026 – 26. května 2027, ve středu 19:00–21:00 rumunského času, přes ZOOM), který pořádá **ASFAN** – Asociace pro studium neidentifikovaných aerokosmických jevů. Koordinátor: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Obsah

| Co | Kde |
|---|---|
| Statický web, jedna stránka pro každý jazyk (poskytuje GitHub Pages) | kořen repozitáře: `index.html` (sekce: pozvánka, program, registrace, QR) |
| Přesměrování ze starých adres (`program.html`, `sesiune-N.html` atd.) a stránka 404 | `*.html` v kořeni, `404.html` |
| Vlastní doména | `CNAME` (**nemazat**; `build.py` jej znovu vygeneruje) |
| Dalších 7 jazyků | `en/ fr/ it/ es/ pt/ de/ hu/` (stejná struktura; `hreflang` + `sitemap.xml`) |
| Jednosouborové HTML vydání (offline, všechny jazyky) | generuje se v `dist/` (necommituje se); dodané varianty jsou ve větvi `variante` |
| Obrázky plakátů, pouze pro variantu s plakátem | `src/art/` |
| Obrázky, CSS, JS, písma, QR kódy | `assets/` |
| Kalendáře `.ics` (jeden pro každou relaci + celý kurz, pro každý jazyk) | `calendar/` |
| Zdrojový kód generátoru a překlady | `src/` |

Dvě designová témata (**Moai** a **Anzi**, výchozí je Moai), která na počítači reprodukují plakáty kurzu, s variantami optimalizovanými pro tablet a mobil.

## Opětovné generování

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Texty jsou v `src/i18n/<code>.json` (zdroj: `ro.json`). Pro nový jazyk: zkopírujte `ro.json`, přeložte hodnoty (při zachování značek HTML a `{placeholders}`), přidejte kód do `LANGS` v `src/build.py` a `src/build_single.py`.

## Poděkování a licence

Písma: **Montserrat** a **Source Sans 3**, pod licencí SIL Open Font License 1.1 (texty v `assets/fonts/OFL-*.txt`), zahrnutá prostřednictvím balíčků Fontsource. Obrázky plakátů a fotografie patří sdružení ASFAN / jejich autorům.

## Registrace

E-mailem na adrian.urzica@gmail.com do 17. listopadu 2026 (tlačítko na webu otevře předvyplněný e-mail v rumunštině pro organizátory; alternativy: Gmail a „Kopírovat zprávu“).
