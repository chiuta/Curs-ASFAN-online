# Corso ASFAN – Introduzione all’ufologia (quarta serie)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versione: 0.1.0 · Ultimo aggiornamento: 2026-11-19

Sito del corso online gratuito **«Introduzione all’ufologia»** (quarta serie, dal 18 novembre 2026 al 26 maggio 2027, il mercoledì dalle 19:00 alle 21:00, ora della Romania, via ZOOM), organizzato da **ASFAN** – l’Associazione per lo studio dei fenomeni aerospaziali non identificati. Coordinatore: Dan D. Farcaș.

**Indirizzo:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Contenuto

| Cosa | Dove |
|---|---|
| Sito statico, una pagina per lingua (servito da GitHub Pages) | radice del repository: `index.html` (sezioni: invito, programma, iscrizione, QR) |
| Reindirizzamenti dai vecchi indirizzi (`program.html`, `sesiune-N.html`, ecc.) e pagina 404 | `*.html` nella radice, `404.html` |
| Dominio proprio | `CNAME` (**non eliminare**; `build.py` lo rigenera) |
| Le altre 7 lingue | `en/ fr/ it/ es/ pt/ de/ hu/` (stessa struttura; `hreflang` + `sitemap.xml`) |
| Variante in un unico file HTML (offline, tutte le lingue) | generata in `dist/` (non committata); le varianti consegnate sono sul ramo `variante` |
| Immagini del manifesto, solo per la variante con manifesto | `src/art/` |
| Immagini, CSS, JS, font, codici QR | `assets/` |
| Calendari `.ics` (uno per sessione + il corso completo, per lingua) | `calendar/` |
| Sorgente del generatore e traduzioni | `src/` |

Due temi grafici (**Moai** e **Anzi**, Moai predefinito), che riproducono i manifesti del corso su desktop, con varianti ottimizzate per tablet e cellulare.

## Rigenerazione

```bash
pip install segno pillow
python3 src/build.py          # rigenera il sito (8 lingue) nella radice del repository
python3 src/build_single.py   # rigenera dist/curs-asfan-online.html

# varianti (facoltativo)
SIMPLE=1 python3 src/build.py   # senza titoli/etichette derivati: solo il testo del piano
# POSTER=1: la variante con la pagina-manifesto (copia prima src/art/* in assets/)
python3 src/i18n/check.py en  # convalida una traduzione rispetto a ro.json
```

I testi sono in `src/i18n/<codice>.json` (sorgente: `ro.json`). Per una nuova lingua: copia `ro.json`, traduci i valori (mantenendo i tag HTML e i `{segnaposto}`), aggiungi il codice in `LANGS` di `src/build.py` e `src/build_single.py`.

## Crediti e licenze

Codice (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, vedi [LICENSE](LICENSE). Non sono coperti: i testi del corso, il logo ASFAN, i nomi, le grafiche del manifesto e le fotografie, che sono © ASFAN / i rispettivi autori e usati con permesso.

Font: **Montserrat** e **Source Sans 3**, con licenza SIL Open Font License 1.1 (testi in `assets/fonts/OFL-*.txt`), inclusi tramite i pacchetti Fontsource. Le immagini del manifesto e la fotografia appartengono ad ASFAN / ai rispettivi autori.

## Iscrizione

Via e-mail a adrian.urzica@gmail.com, entro il 17 novembre 2026 (il pulsante nel sito apre l’e-mail precompilata, in rumeno, per gli organizzatori; alternative: Gmail e «Copia il messaggio»).
