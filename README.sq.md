# Kursi ASFAN – Hyrje në ufologji (seria e katërt)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versioni: 0.1.0 · Përditësimi i fundit: 2026-11-19

Faqja e internetit e kursit falas në internet **„Hyrje në ufologji“** (seria e katërt, 18 nëntor 2026 – 26 maj 2027, të mërkurat nga ora 19:00 deri në 21:00, sipas orës së Rumanisë, përmes ZOOM), organizuar nga **ASFAN** – Shoqata për Studimin e Dukurive Ajrore-Hapësinore të Paidentifikuara. Koordinator: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Përmbajtja

| Çfarë | Ku |
|---|---|
| Faqe statike, një faqe për çdo gjuhë (shërbehet nga GitHub Pages) | rrënja e depos: `index.html` (seksionet: ftesa, programi, regjistrimi, QR) |
| Ridrejtime nga adresat e vjetra (`program.html`, `sesiune-N.html` etj.) dhe faqja 404 | `*.html` në rrënjë, `404.html` |
| Domen i personalizuar | `CNAME` (**mos e fshini**; `build.py` e rikrijon) |
| 7 gjuhët e tjera | `en/ fr/ it/ es/ pt/ de/ hu/` (e njëjta strukturë; `hreflang` + `sitemap.xml`) |
| Botim në një skedar të vetëm HTML (offline, të gjitha gjuhët) | krijohet në `dist/` (nuk ngarkohet në depo); variantet e dorëzuara janë në degën `variante` |
| Imazhet e posterit, vetëm për variantin me poster | `src/art/` |
| Imazhe, CSS, JS, shkronja, kode QR | `assets/` |
| Kalendarë `.ics` (një për çdo seancë + i gjithë kursi, për çdo gjuhë) | `calendar/` |
| Burimi i gjeneratorit dhe përkthimet | `src/` |

Dy tema dizajni (**Moai** dhe **Anzi**, si parazgjedhje Moai), që riprodhojnë posterët e kursit në kompjuter, me variante të optimizuara për tablet dhe celular.

## Rigjenerimi

```bash
pip install segno pillow
python3 src/build.py          # rigjeneron faqen (8 gjuhë) në rrënjën e depos
python3 src/build_single.py   # rigjeneron dist/curs-asfan-online.html

# variante (opsionale)
SIMPLE=1 python3 src/build.py   # pa tituj/etiketa të derivuara: vetëm teksti nga plani
# POSTER=1: varianti me faqen e posterit (fillimisht kopjoni src/art/* te assets/)
python3 src/i18n/check.py en  # verifikon një përkthim kundrejt ro.json
```

Tekstet gjenden në `src/i18n/<code>.json` (burimi: `ro.json`). Për një gjuhë të re: kopjoni `ro.json`, përktheni vlerat (duke ruajtur etiketat HTML dhe `{placeholders}`), shtoni kodin te `LANGS` në `src/build.py` dhe `src/build_single.py`.

## Kreditet dhe licencat

Kodi (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, shihni [LICENSE](LICENSE). Nuk mbulohen: tekstet e kursit, logoja e ASFAN, emrat, veprat grafike të posterëve dhe fotografitë, të cilat janë © ASFAN / autorët e tyre dhe përdoren me leje.

Shkronjat: **Montserrat** dhe **Source Sans 3**, nën licencën SIL Open Font License 1.1 (tekstet në `assets/fonts/OFL-*.txt`), të përfshira përmes paketave Fontsource. Imazhet e posterëve dhe fotografia u përkasin ASFAN / autorëve të tyre.

## Regjistrimi

Me e-mail te adrian.urzica@gmail.com, deri më 17 nëntor 2026 (butoni në faqe hap e-mailin e plotësuar paraprakisht, në rumanisht, për organizatorët; alternativat: Gmail dhe „Kopjo mesazhin“).
