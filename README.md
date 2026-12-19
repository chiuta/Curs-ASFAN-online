# ASFAN Course – Introduction to Ufology (fourth series)

**English** · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Version: 0.1.0 · Last updated: 2026-11-19

Website of the free online course **“Introduction to Ufology”** (fourth series, 18 November 2026 – 26 May 2027, Wednesdays 19:00–21:00 Romania time, via ZOOM), organised by **ASFAN** – the Association for the Study of Unidentified Aerospace Phenomena. Coordinator: Dan D. Farcaș.

**Address:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Contents

| What | Where |
|---|---|
| Static site, one page per language (served by GitHub Pages) | repository root: `index.html` (sections: invitation, programme, registration, QR) |
| Redirects from the old addresses (`program.html`, `sesiune-N.html`, etc.) and the 404 page | `*.html` in the root, `404.html` |
| Custom domain | `CNAME` (**do not delete**; `build.py` regenerates it) |
| The other 7 languages | `en/ fr/ it/ es/ pt/ de/ hu/` (same structure; `hreflang` + `sitemap.xml`) |
| Single-file HTML edition (offline, all languages) | generated in `dist/` (not committed); the delivered variants are on the `variante` branch |
| Poster images, only for the poster variant | `src/art/` |
| Images, CSS, JS, fonts, QR codes | `assets/` |
| Calendars `.ics` (one per session + the full course, per language) | `calendar/` |
| Generator source and translations | `src/` |

Two design themes (**Moai** and **Anzi**, Moai by default), reproducing the course posters on desktop, with variants optimised for tablet and mobile.

## Regeneration

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

The texts are in `src/i18n/<code>.json` (source: `ro.json`). For a new language: copy `ro.json`, translate the values (keeping HTML tags and `{placeholders}`), add the code to `LANGS` in `src/build.py` and `src/build_single.py`.

## Credits and licences

Code (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, see [LICENSE](LICENSE). Not covered: the course texts, the ASFAN logo, names, poster artwork and photographs, which are © ASFAN / their authors and used with permission.

Fonts: **Montserrat** and **Source Sans 3**, under the SIL Open Font License 1.1 (texts in `assets/fonts/OFL-*.txt`), bundled through the Fontsource packages. The poster images and the photograph belong to ASFAN / their authors.

## Registration

By e-mail to adrian.urzica@gmail.com, until 17 November 2026 (the button on the site opens the pre-filled e-mail, in Romanian, for the organisers; alternatives: Gmail and “Copy the message”).
