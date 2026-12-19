# Kurso de ASFAN – Enkonduko al ufologio (kvara serio)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versio: 0.1.0 · Lasta ĝisdatigo: 2026-11-19

Retejo de la senpaga reta kurso **„Enkonduko al ufologio“** (kvara serio, de la 18-a de novembro 2026 ĝis la 26-a de majo 2027, ĉiumerkrede de 19:00 ĝis 21:00 laŭ la rumana tempo, per ZOOM), organizata de **ASFAN** – la Asocio por Studado de Neidentigitaj Aerspacaj Fenomenoj. Kunordiganto: Dan D. Farcaș.

**Adreso:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Enhavo

| Kio | Kie |
|---|---|
| Statika retejo, unu paĝo por ĉiu lingvo (servata de GitHub Pages) | radiko de la deponejo: `index.html` (sekcioj: invito, programo, registriĝo, QR) |
| Alidirektoj de la malnovaj adresoj (`program.html`, `sesiune-N.html`, ktp.) kaj la paĝo 404 | `*.html` en la radiko, `404.html` |
| Propra domajno | `CNAME` (**ne forigu**; `build.py` regeneras ĝin) |
| La aliaj 7 lingvoj | `en/ fr/ it/ es/ pt/ de/ hu/` (sama strukturo; `hreflang` + `sitemap.xml`) |
| Eldono en unu HTML-dosiero (senkonekta, ĉiuj lingvoj) | generita en `dist/` (ne enmetata en la deponejon); la liveritaj variantoj troviĝas en la branĉo `variante` |
| Afiŝaj bildoj, nur por la varianto kun afiŝo | `src/art/` |
| Bildoj, CSS, JS, tiparoj, QR-kodoj | `assets/` |
| Kalendaroj `.ics` (unu por ĉiu sesio + la tuta kurso, por ĉiu lingvo) | `calendar/` |
| Fonto de la generilo kaj tradukoj | `src/` |

Du desegnaj temoj (**Moai** kaj **Anzi**, implicite Moai), kiuj reproduktas la afiŝojn de la kurso sur komputilo, kun variantoj optimumigitaj por tabulkomputilo kaj poŝtelefono.

## Regenerado

```bash
pip install segno pillow
python3 src/build.py          # regeneras la retejon (8 lingvoj) en la radiko de la deponejo
python3 src/build_single.py   # regeneras dist/curs-asfan-online.html

# variantoj (laŭvole)
SIMPLE=1 python3 src/build.py   # sen derivitaj titoloj/etikedoj: nur la teksto el la plano
# POSTER=1: la varianto kun la afiŝa paĝo (unue kopiu src/art/* al assets/)
python3 src/i18n/check.py en  # validigas tradukon kontraŭ ro.json
```

La tekstoj troviĝas en `src/i18n/<code>.json` (fonto: `ro.json`). Por nova lingvo: kopiu `ro.json`, tradukru la valorojn (konservante la HTML-etikedojn kaj `{placeholders}`), aldonu la kodon al `LANGS` en `src/build.py` kaj `src/build_single.py`.

## Atribuoj kaj licencoj

Kodo (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, vidu [LICENSE](LICENSE). Ne kovritaj: la tekstoj de la kurso, la emblemo de ASFAN, nomoj, afiŝa arto kaj fotoj, kiuj estas © ASFAN / iliaj aŭtoroj kaj uzataj kun permeso.

Tiparoj: **Montserrat** kaj **Source Sans 3**, sub la licenco SIL Open Font License 1.1 (tekstoj en `assets/fonts/OFL-*.txt`), inkluzivitaj per la pakaĵoj Fontsource. La afiŝaj bildoj kaj la foto apartenas al ASFAN / iliaj aŭtoroj.

## Registriĝo

Per retpoŝto al adrian.urzica@gmail.com, ĝis la 17-a de novembro 2026 (la butono en la retejo malfermas la antaŭplenigitan retpoŝton, en la rumana, por la organizantoj; alternativoj: Gmail kaj „Kopii la mesaĝon“).
