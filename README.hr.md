# Tečaj ASFAN-a – Uvod u ufologiju (četvrta serija)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.1.0 · Zadnje ažuriranje: 19. 11. 2026.

Web-stranica besplatnog online tečaja **„Uvod u ufologiju“** (četvrta serija, 18. studenoga 2026. – 26. svibnja 2027., srijedom 19:00–21:00 po rumunjskom vremenu, putem ZOOM-a), koji organizira **ASFAN** – Udruga za proučavanje neidentificiranih aerokozmičkih pojava. Koordinator: Dan D. Farcaș.

**Adresa:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Sadržaj

| Što | Gdje |
|---|---|
| Statična stranica, jedna stranica po jeziku (poslužuje GitHub Pages) | korijen repozitorija: `index.html` (odjeljci: poziv, program, prijava, QR) |
| Preusmjeravanja sa starih adresa (`program.html`, `sesiune-N.html` itd.) i stranica 404 | `*.html` u korijenu, `404.html` |
| Vlastita domena | `CNAME` (**ne brisati**; `build.py` ga ponovno generira) |
| Ostalih 7 jezika | `en/ fr/ it/ es/ pt/ de/ hu/` (ista struktura; `hreflang` + `sitemap.xml`) |
| Izdanje u jednoj HTML datoteci (izvan mreže, svi jezici) | generira se u `dist/` (nije u commitu); isporučene varijante nalaze se u grani `variante` |
| Slike plakata, samo za varijantu s plakatom | `src/art/` |
| Slike, CSS, JS, fontovi, QR kodovi | `assets/` |
| Kalendari `.ics` (po jedan za svaku sesiju + cijeli tečaj, za svaki jezik) | `calendar/` |
| Izvorni kod generatora i prijevodi | `src/` |

Dvije dizajnerske teme (**Moai** i **Anzi**, zadana je Moai), koje na računalu reproduciraju plakate tečaja, s varijantama optimiziranima za tablet i mobitel.

## Ponovno generiranje

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Tekstovi se nalaze u `src/i18n/<code>.json` (izvor: `ro.json`). Za novi jezik: kopirajte `ro.json`, prevedite vrijednosti (zadržavajući HTML oznake i `{placeholders}`), dodajte kod u `LANGS` u `src/build.py` i `src/build_single.py`.

## Zasluge i licencije

Fontovi: **Montserrat** i **Source Sans 3**, pod licencijom SIL Open Font License 1.1 (tekstovi u `assets/fonts/OFL-*.txt`), uključeni putem paketa Fontsource. Slike plakata i fotografija pripadaju udruzi ASFAN / njihovim autorima.

## Prijava

E-poštom na adrian.urzica@gmail.com, do 17. studenoga 2026. (gumb na stranici otvara unaprijed ispunjenu e-poštu, na rumunjskom, za organizatore; alternative: Gmail i „Kopiraj poruku“).
