# Kurso ASFAN – Introdukcija ando ufologija (štarto serija)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versija: 0.1.0 · Palutni nevikerdi: 2026-11-19

Sajto vaš o online kurso bi love **“Introdukcija ando ufologija”** (štarto serija, 18 novembri 2026 – 26 maji 2027, ande kada Merkuri katar 19:00 dži ki 21:00 pala e vrama e Rumunijakiri, prekal ZOOM), kerdo katar **ASFAN** – e Asociacija vaš o sikljovipen e na-pindžardne aerokosmikane fenomenengoro. Koordinatoris: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## So si ande

| So | Kaj |
|---|---|
| Statiko sajto, jekh pajin vaš sako čhib (si dino katar GitHub Pages) | o mujal e repozitorijumosko: `index.html` (kotora: akharipen, program, ramosaripen, QR) |
| Aver-bičhaldipena katar e purane adresi (`program.html`, `sesiune-N.html` thaj aver) thaj e pajin 404 | `*.html` ando mujal, `404.html` |
| Pesko domeno | `CNAME` (**ma našav**; `build.py` kerel les palpale) |
| Aver 7 čhiba | `en/ fr/ it/ es/ pt/ de/ hu/` (jekh struktura; `hreflang` + `sitemap.xml`) |
| Editija ande jekh HTML file (bi internetosko, sa e čhiba) | kerdo ando `dist/` (nane ande repozitorijumo); e dine variantura si ando brančo `variante` |
| Fotografiji e plakatosqe, numa vaš o varianto e plakatosa | `src/art/` |
| Fotografiji, CSS, JS, fonturja, QR kodurja | `assets/` |
| Kalendarurja `.ics` (jekh vaš sako sesija + sa o kurso, vaš sako čhib) | `calendar/` |
| O sorsa e generatoroskoro thaj e prevodurja | `src/` |

Duj dizajnoskere temi (**Moai** thaj **Anzi**, sar anglal si Moai), save kerena palpale e plakatura e kursosqe pe kompjuteri, thaj si variantura optimizime vaš tableto thaj mobilo.

## Palpale kerdipen

```bash
pip install segno pillow
python3 src/build.py          # kerel palpale o sajto (8 čhiba) ando mujal e repozitorijumosko
python3 src/build_single.py   # kerel palpale dist/curs-asfan-online.html

# variantura (opcionalno)
SIMPLE=1 python3 src/build.py   # bi derivime titluri/etikete: numa o lav andar o plano
# POSTER=1: o varianto e pajinasa-plakat (anglal kopiril src/art/* ande assets/)
python3 src/i18n/check.py en  # kontrolirinel jekh prevodo pala ro.json
```

E lava si ande `src/i18n/<code>.json` (sorsa: `ro.json`). Vaš nevi čhib: te kopirin `ro.json`, te prevodin e vrednostja (rakhen e HTML tagurja thaj `{placeholders}`), te thoven o kodo ando `LANGS` ande `src/build.py` thaj `src/build_single.py`.

## Kreditura thaj licenci

Kodo (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, dikh [LICENSE](LICENSE). Nane ande: e lava e kursosqere, o logo e ASFAN, e anava, o arto e plakaturengo thaj e fotografiji, so si © ASFAN / lengere autora thaj hasnol pe e dozvolaha.

Fonturja: **Montserrat** thaj **Source Sans 3**, tela e licenca SIL Open Font License 1.1 (lava ande `assets/fonts/OFL-*.txt`), ande pe prekal e Fontsource pakeci. E fotografiji e plakaturengere thaj e fotografija si e ASFAN / lengere autoronge.

## Ramosaripen

Prekal e-mail ki adrian.urzica@gmail.com, dži ko 17 novembri 2026 (o buton ando sajto putarel o e-mail so si užo pherdo, ande rumunikani čhib, vaš e organizatora; alternativi: Gmail thaj “Kopiril o mesajo”).
