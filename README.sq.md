# Kursi ASFAN – Hyrje në ufologji (seria e katërt)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.1.0 · Përditësuar së fundi: 19 nëntor 2026

Faqja e internetit e kursit falas në linjë **„Hyrje në ufologji“** (seria e katërt, 18 nëntor 2026 – 26 maj 2027, të mërkurat 19:00–21:00 sipas orës së Rumanisë, nëpërmjet ZOOM), organizuar nga **ASFAN** – Shoqata për Studimin e Dukurive Ajrore-Hapësinore të Paidentifikuara. Koordinatori: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Përmbajtja

| Çfarë | Ku |
|---|---|
| Faqe statike, një faqe për çdo gjuhë (shërbyer nga GitHub Pages) | rrënja e depozitës: `index.html` (seksionet: ftesa, programi, regjistrimi, QR) |
| Ridrejtime nga adresat e vjetra (`program.html`, `sesiune-N.html`, etj.) dhe faqja 404 | `*.html` në rrënjë, `404.html` |
| Domeni i personalizuar | `CNAME` (**mos e fshini**; `build.py` e rigjeneron) |
| 7 gjuhët e tjera | `en/ fr/ it/ es/ pt/ de/ hu/` (e njëjta strukturë; `hreflang` + `sitemap.xml`) |
| Botimi HTML në një skedar të vetëm (jashtë linje, të gjitha gjuhët) | gjenerohet në `dist/` (nuk ngarkohet në depozitë); variantet e dorëzuara ndodhen në degën `variante` |
| Imazhet e posterave, vetëm për variantin me poster | `src/art/` |
| Imazhe, CSS, JS, shkronja, kode QR | `assets/` |
| Kalendarë `.ics` (një për çdo sesion + i gjithë kursi, për çdo gjuhë) | `calendar/` |
| Kodi burimor i gjeneratorit dhe përkthimet | `src/` |

Dy tema dizajni (**Moai** dhe **Anzi**, si parazgjedhje Moai), që riprodhojnë posterat e kursit në kompjuter, me variante të optimizuara për tabletë dhe celular.

## Rigjenerimi

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Tekstet ndodhen në `src/i18n/<code>.json` (burimi: `ro.json`). Për një gjuhë të re: kopjoni `ro.json`, përktheni vlerat (duke ruajtur etiketat HTML dhe `{placeholders}`), shtoni kodin te `LANGS` në `src/build.py` dhe `src/build_single.py`.

## Kreditet dhe licencat

Shkronjat: **Montserrat** dhe **Source Sans 3**, nën licencën SIL Open Font License 1.1 (tekstet në `assets/fonts/OFL-*.txt`), të përfshira nëpërmjet paketave Fontsource. Imazhet e posterave dhe fotografia u përkasin ASFAN / autorëve të tyre.

## Regjistrimi

Me e-mail te adrian.urzica@gmail.com, deri më 17 nëntor 2026 (butoni në faqe hap e-mailin e plotësuar paraprakisht, në rumanisht, për organizatorët; alternativa: Gmail dhe „Kopjo mesazhin“).
