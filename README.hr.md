# Tečaj ASFAN – Uvod u ufologiju (četvrta serija)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Verzija: 0.1.0 · Posljednje ažuriranje: 2026-11-19

Web-stranica besplatnog online tečaja **„Uvod u ufologiju“** (četvrta serija, 18. studenoga 2026. – 26. svibnja 2027., srijedom od 19:00 do 21:00 po rumunjskom vremenu, putem ZOOM-a), koji organizira **ASFAN** – Udruga za proučavanje neidentificiranih zrakoplovno-svemirskih pojava. Koordinator: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Sadržaj

| Što | Gdje |
|---|---|
| Statična web-stranica, jedna stranica po jeziku (poslužuje GitHub Pages) | korijen repozitorija: `index.html` (odjeljci: poziv, program, prijava, QR) |
| Preusmjeravanja sa starih adresa (`program.html`, `sesiune-N.html` itd.) i stranica 404 | `*.html` u korijenu, `404.html` |
| Vlastita domena | `CNAME` (**ne brisati**; `build.py` ga ponovno stvara) |
| Ostalih 7 jezika | `en/ fr/ it/ es/ pt/ de/ hu/` (ista struktura; `hreflang` + `sitemap.xml`) |
| Inačica u jednoj HTML datoteci (izvan mreže, svi jezici) | stvara se u `dist/` (ne dodaje se u repozitorij); isporučene varijante nalaze se u grani `variante` |
| Slike plakata, samo za varijantu s plakatom | `src/art/` |
| Slike, CSS, JS, fontovi, QR kodovi | `assets/` |
| Kalendari `.ics` (po jedan za svaki termin + cijeli tečaj, po jeziku) | `calendar/` |
| Izvor generatora i prijevodi | `src/` |

Dvije dizajnerske teme (**Moai** i **Anzi**, zadano Moai), koje na računalu reproduciraju plakate tečaja, s varijantama optimiziranima za tablet i mobitel.

## Ponovno generiranje

```bash
pip install segno pillow
python3 src/build.py          # ponovno generira web-stranicu (8 jezika) u korijenu repozitorija
python3 src/build_single.py   # ponovno generira dist/curs-asfan-online.html

# varijante (neobavezno)
SIMPLE=1 python3 src/build.py   # bez izvedenih naslova/oznaka: samo tekst iz plana
# POSTER=1: varijanta sa stranicom plakata (prvo kopirajte src/art/* u assets/)
python3 src/i18n/check.py en  # provjerava prijevod u odnosu na ro.json
```

Tekstovi su u `src/i18n/<code>.json` (izvor: `ro.json`). Za novi jezik: kopirajte `ro.json`, prevedite vrijednosti (zadržavajući HTML oznake i `{placeholders}`), dodajte kôd u `LANGS` u `src/build.py` i `src/build_single.py`.

## Zasluge i licencije

Kôd (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, vidi [LICENSE](LICENSE). Nisu obuhvaćeni: tekstovi tečaja, logotip ASFAN-a, imena, grafička rješenja plakata i fotografije, koji su © ASFAN / njihovih autora i koriste se uz dopuštenje.

Fontovi: **Montserrat** i **Source Sans 3**, pod licencijom SIL Open Font License 1.1 (tekstovi u `assets/fonts/OFL-*.txt`), uključeni putem paketa Fontsource. Slike plakata i fotografija pripadaju ASFAN-u / njihovim autorima.

## Prijava

E-poštom na adrian.urzica@gmail.com do 17. studenoga 2026. (gumb na stranici otvara unaprijed ispunjenu e-poštu, na rumunjskom, za organizatore; alternative: Gmail i „Kopiraj poruku“).
