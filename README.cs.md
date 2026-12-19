# Kurz ASFAN – Úvod do ufologie (čtvrtá série)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Verze: 0.1.0 · Poslední aktualizace: 2026-11-19

Web bezplatného online kurzu **„Úvod do ufologie“** (čtvrtá série, 18. listopadu 2026 – 26. května 2027, ve středu od 19:00 do 21:00 rumunského času, přes ZOOM), který pořádá **ASFAN** – Asociace pro studium neidentifikovaných aerokosmických jevů. Koordinátor: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Obsah

| Co | Kde |
|---|---|
| Statický web, jedna stránka pro každý jazyk (provozuje GitHub Pages) | kořen repozitáře: `index.html` (sekce: pozvánka, program, registrace, QR) |
| Přesměrování ze starých adres (`program.html`, `sesiune-N.html` atd.) a stránka 404 | `*.html` v kořeni, `404.html` |
| Vlastní doména | `CNAME` (**nemazat**; `build.py` jej znovu vytváří) |
| Ostatních 7 jazyků | `en/ fr/ it/ es/ pt/ de/ hu/` (stejná struktura; `hreflang` + `sitemap.xml`) |
| Edice v jediném souboru HTML (offline, všechny jazyky) | vytváří se v `dist/` (není v repozitáři); dodané varianty jsou ve větvi `variante` |
| Obrázky plakátu, pouze pro variantu s plakátem | `src/art/` |
| Obrázky, CSS, JS, písma, QR kódy | `assets/` |
| Kalendáře `.ics` (jeden pro každou lekci + celý kurz, pro každý jazyk) | `calendar/` |
| Zdroj generátoru a překlady | `src/` |

Dvě grafická témata (**Moai** a **Anzi**, výchozí je Moai), která na počítači reprodukují plakáty kurzu, s variantami optimalizovanými pro tablet a mobil.

## Opětovné generování

```bash
pip install segno pillow
python3 src/build.py          # znovu vygeneruje web (8 jazyků) v kořeni repozitáře
python3 src/build_single.py   # znovu vygeneruje dist/curs-asfan-online.html

# varianty (volitelné)
SIMPLE=1 python3 src/build.py   # bez odvozených nadpisů/popisků: pouze text z plánu
# POSTER=1: varianta se stránkou plakátu (nejprve zkopírujte src/art/* do assets/)
python3 src/i18n/check.py en  # ověří překlad vůči ro.json
```

Texty jsou v `src/i18n/<code>.json` (zdroj: `ro.json`). Pro nový jazyk: zkopírujte `ro.json`, přeložte hodnoty (zachovejte značky HTML a `{placeholders}`), přidejte kód do `LANGS` v `src/build.py` a `src/build_single.py`.

## Autorství a licence

Kód (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, viz [LICENSE](LICENSE). Nevztahuje se na: texty kurzu, logo ASFAN, jména, grafiku plakátů a fotografie, které jsou © ASFAN / jejich autorů a používají se se svolením.

Písma: **Montserrat** a **Source Sans 3** pod licencí SIL Open Font License 1.1 (texty v `assets/fonts/OFL-*.txt`), zahrnutá prostřednictvím balíčků Fontsource. Obrázky plakátů a fotografie patří ASFAN / jejich autorům.

## Registrace

E-mailem na adrian.urzica@gmail.com do 17. listopadu 2026 (tlačítko na webu otevře předvyplněný e-mail v rumunštině pro organizátory; alternativy: Gmail a „Zkopírovat zprávu“).
