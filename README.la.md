# Cursus ASFAN – Introductio in ufologiam (series quarta)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Versio: 0.1.0 · Ultimum renovatum: die 19 mensis Novembris anni 2026

Situs interretialis cursus gratuiti per rete **„Introductio in ufologiam“** (series quarta, a die 18 Novembris 2026 usque ad diem 26 Maii 2027, diebus Mercurii ab hora 19:00 ad 21:00 tempore Romaniae, per ZOOM), ab **ASFAN** – Consociatione ad Phaenomena Aerospatialia Non Identificata Investiganda – ordinati. Moderator: Dan D. Farcaș.

**Inscriptio:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Contenta

| Quid | Ubi |
|---|---|
| Situs staticus, una pagina pro unaquaque lingua (a GitHub Pages praebitus) | radix repositorii: `index.html` (partes: invitatio, programma, nomina danda, QR) |
| Redirectiones a inscriptionibus veteribus (`program.html`, `sesiune-N.html`, et cetera) et pagina 404 | `*.html` in radice, `404.html` |
| Dominium proprium | `CNAME` (**noli delere**; `build.py` id denuo generat) |
| Reliquae 7 linguae | `en/ fr/ it/ es/ pt/ de/ hu/` (eadem structura; `hreflang` + `sitemap.xml`) |
| Editio HTML in uno fasciculo (sine nexu, omnes linguae) | in `dist/` generatur (non committitur); variantes traditae in ramo `variante` sunt |
| Imagines tabularum publicarum, solum pro variante cum tabula | `src/art/` |
| Imagines, CSS, JS, typographiae, codices QR | `assets/` |
| Kalendaria `.ics` (unum pro unaquaque sessione + totus cursus, pro unaquaque lingua) | `calendar/` |
| Codex fontis generatoris et translationes | `src/` |

Duo themata formae (**Moai** et **Anzi**, Moai praedefinitum), quae tabulas publicas cursus in computatro reddunt, cum variantibus ad tabulam digitalem et telephonum mobile aptatis.

## Regeneratio

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Textus in `src/i18n/<code>.json` sunt (fons: `ro.json`). Pro nova lingua: `ro.json` exscribe, valores verte (notis HTML et `{placeholders}` servatis), codicem ad `LANGS` in `src/build.py` et `src/build_single.py` adde.

## Gratiae et licentiae

Typographiae: **Montserrat** et **Source Sans 3**, sub licentia SIL Open Font License 1.1 (textus in `assets/fonts/OFL-*.txt`), per fasciculos Fontsource inclusae. Imagines tabularum publicarum et photographema ad ASFAN / auctores suos pertinent.

## Nomina danda

Per epistulam electronicam ad adrian.urzica@gmail.com, usque ad diem 17 Novembris 2026 (clavis in situ epistulam praeimpletam, Romanice, ad ordinatores aperit; alternativae: Gmail et „Nuntium exscribere“).
