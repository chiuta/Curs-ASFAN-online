# Cursus ASFAN – Introductio in ufologiam (series quarta)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina** · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versio: 0.1.0 · Ultima renovatio: 2026-11-19

Situs interretialis cursus gratuiti et online **„Introductio in ufologiam“** (series quarta, a die 18 Novembris 2026 ad diem 26 Maii 2027, feria quarta ab hora 19:00 ad 21:00 secundum tempus Romaniae, per ZOOM), ab **ASFAN** ordinati – Consociatione ad studium phaenomenorum aerospatialium non identificatorum. Moderator: Dan D. Farcaș.

**Locus interretialis:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Contenta

| Quid | Ubi |
|---|---|
| Situs staticus, una pagina pro unaquaque lingua (a GitHub Pages praebetur) | radix repositorii: `index.html` (partes: invitatio, programma, inscriptio, QR) |
| Redirectiones a veteribus URL (`program.html`, `sesiune-N.html`, etc.) et pagina 404 | `*.html` in radice, `404.html` |
| Dominium proprium | `CNAME` (**noli delere**; `build.py` id iterum generat) |
| Aliae 7 linguae | `en/ fr/ it/ es/ pt/ de/ hu/` (eadem structura; `hreflang` + `sitemap.xml`) |
| Editio in uno fasciculo HTML (sine nexu ad rete, omnes linguae) | in `dist/` generatur (non in repositorium additur); formae traditae in ramo `variante` inveniuntur |
| Imagines tabulae affixae, tantum pro forma cum tabula affixa | `src/art/` |
| Imagines, CSS, JS, typi litterarum, codices QR | `assets/` |
| Calendaria `.ics` (unum pro unaquaque sessione + totus cursus, pro unaquaque lingua) | `calendar/` |
| Fons generatoris et translationes | `src/` |

Duo themata designationis (**Moai** et **Anzi**, Moai ex defectu), quae tabulas affixas cursus in computatro reddunt, cum formis ad tabulam et telephonum optimatis.

## Regeneratio

```bash
pip install segno pillow
python3 src/build.py          # situm (8 linguae) in radice repositorii iterum generat
python3 src/build_single.py   # dist/curs-asfan-online.html iterum generat

# formae (optionale)
SIMPLE=1 python3 src/build.py   # sine titulis/etiquettis derivatis: solus textus ex consilio
# POSTER=1: forma cum pagina tabulae affixae (prius src/art/* in assets/ describe)
python3 src/i18n/check.py en  # translationem cum ro.json comparat
```

Textus in `src/i18n/<code>.json` inveniuntur (fons: `ro.json`). Pro nova lingua: describe `ro.json`, valores transfer (etiquettas HTML et `{placeholders}` servans), codicem ad `LANGS` in `src/build.py` et `src/build_single.py` adde.

## Auctores et licentiae

Codex (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, vide [LICENSE](LICENSE). Non comprehenduntur: textus cursus, signum ASFAN, nomina, opera graphica tabularum affixarum et photographiae, quae sunt © ASFAN / auctorum suorum et cum venia adhibentur.

Typi litterarum: **Montserrat** et **Source Sans 3**, sub licentia SIL Open Font License 1.1 (textus in `assets/fonts/OFL-*.txt`), per fasciculos Fontsource inclusi. Imagines tabularum affixarum et photographia ad ASFAN / auctores suos pertinent.

## Inscriptio

Per epistulam electronicam ad adrian.urzica@gmail.com, usque ad diem 17 Novembris 2026 (clavis in situ epistulam electronicam praeparatam, Romanice, pro ordinatoribus aperit; alternativae: Gmail et „Nuntium describere“).
