# Kurso de ASFAN – Enkonduko en ufologion (kvara serio)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.1.0 · Laste ĝisdatigita: 19 novembro 2026

Retejo de la senpaga reta kurso **„Enkonduko en ufologion“** (kvara serio, 18 novembro 2026 – 26 majo 2027, merkredoj 19:00–21:00 laŭ rumana tempo, per ZOOM), organizata de **ASFAN** – la Asocio por la Studado de Neidentigitaj Aerospacaj Fenomenoj. Kunordiganto: Dan D. Farcaș.

**Adreso:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Enhavo

| Kio | Kie |
|---|---|
| Statika retejo, unu paĝo por ĉiu lingvo (servata de GitHub Pages) | radiko de la deponejo: `index.html` (sekcioj: invito, programo, registriĝo, QR) |
| Alidirektoj el la malnovaj adresoj (`program.html`, `sesiune-N.html`, ktp.) kaj la paĝo 404 | `*.html` en la radiko, `404.html` |
| Propra domajno | `CNAME` (**ne forigu**; `build.py` regeneras ĝin) |
| La aliaj 7 lingvoj | `en/ fr/ it/ es/ pt/ de/ hu/` (sama strukturo; `hreflang` + `sitemap.xml`) |
| Eldono HTML en unu dosiero (senkonekta, ĉiuj lingvoj) | generita en `dist/` (ne enkomitita); la liveritaj variantoj troviĝas en la branĉo `variante` |
| Afiŝaj bildoj, nur por la afiŝa varianto | `src/art/` |
| Bildoj, CSS, JS, tiparoj, QR-kodoj | `assets/` |
| Kalendaroj `.ics` (unu por ĉiu sesio + la tuta kurso, por ĉiu lingvo) | `calendar/` |
| Fontkodo de la generilo kaj tradukoj | `src/` |

Du desegnaj temoj (**Moai** kaj **Anzi**, implicite Moai), kiuj reproduktas la kursajn afiŝojn sur komputilo, kun variantoj optimumigitaj por tabulkomputilo kaj poŝtelefono.

## Regenerado

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

La tekstoj troviĝas en `src/i18n/<code>.json` (fonto: `ro.json`). Por nova lingvo: kopiu `ro.json`, tradukatu la valorojn (konservante la HTML-etikedojn kaj `{placeholders}`), aldonu la kodon al `LANGS` en `src/build.py` kaj `src/build_single.py`.

## Dankoj kaj permesiloj

Tiparoj: **Montserrat** kaj **Source Sans 3**, sub la licenco SIL Open Font License 1.1 (tekstoj en `assets/fonts/OFL-*.txt`), inkluditaj per la pakaĵoj Fontsource. La afiŝaj bildoj kaj la fotografaĵo apartenas al ASFAN / iliaj aŭtoroj.

## Registriĝo

Per retpoŝto al adrian.urzica@gmail.com, ĝis la 17-a de novembro 2026 (la butono en la retejo malfermas la antaŭplenigitan retpoŝton, en la rumana, por la organizantoj; alternativoj: Gmail kaj „Kopii la mesaĝon“).
