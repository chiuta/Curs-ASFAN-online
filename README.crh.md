# ASFAN kursu – Ufologiyağa kirsiş (dördünci seriya)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versiya: 0.1.0 · Soñki yañartma: 19.11.2026

**ASFAN** – Tanıtılmağan aerokosmik hadiselerni üyrenüv cemiyeti – tarafından tertiplengen pulsuz onlayn **“Ufologiyağa kirsiş”** kursunıñ (dördünci seriya, 2026 senesi noyabrniñ 18’i – 2027 senesi mayısnıñ 26’sı, çarşenbe künleri Romaniya saatı ile 19:00–21:00, ZOOM vasıtasınen) web-saytı. Koordinator: Dan D. Farcaș.

**Adres:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Mündericesi

| Ne | Nerede |
|---|---|
| Statik sayt, er til içün bir sahife (GitHub Pages vasıtasınen sunula) | repozitoriyniñ kökü: `index.html` (bölümler: davet, program, yazılma, QR) |
| Eski adreslerden (`program.html`, `sesiune-N.html` ve ilh.) yönelmeler ve 404 sahifesi | kökte `*.html`, `404.html` |
| Şahsiy domen | `CNAME` (**silmeñiz**; `build.py` onı yañıdan yaratır) |
| Qalğan 7 til | `en/ fr/ it/ es/ pt/ de/ hu/` (aynı yapı; `hreflang` + `sitemap.xml`) |
| Bir dosyalı HTML neşri (oflayn, bütün tiller) | `dist/` içinde yaratıla (commit etilmey); teslim etilgen variantlar `variante` dalındadır |
| Afişa resimleri, yalıñız afişalı variant içün | `src/art/` |
| Resimler, CSS, JS, şriftler, QR kodları | `assets/` |
| `.ics` takvimleri (er oturım içün birer + bütün kurs, er til içün) | `calendar/` |
| Generator menba kodu ve tercimeler | `src/` |

Masaüstünde kurs afişalarını kene yaratqan, tablet ve mobil içün optimallaştırılğan variantlı eki dizayn temasi (**Moai** ve **Anzi**, original Moai).

## Yañıdan yaratuv

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Metinler `src/i18n/<code>.json` içindedir (menba: `ro.json`). Yañı til içün: `ro.json` dosyasını kopiyalañız, qıymetlerni tercime etiñiz (HTML teglerini ve `{placeholders}` ifadelerini saqlap), kodnı `src/build.py` ve `src/build_single.py` içindeki `LANGS` ğa ekleñiz.

## Minnetdarlıq ve lisenziyalar

Şriftler: **Montserrat** ve **Source Sans 3**, SIL Open Font License 1.1 astında (metinler `assets/fonts/OFL-*.txt` içinde), Fontsource paketleri vasıtasınen qoşulğandır. Afişa resimleri ve fotoğrafiya ASFAN’ğa / olarnıñ müelliflerine aittir.

## Yazılma

adrian.urzica@gmail.com adresine e-poçta ile, 2026 senesi noyabrniñ 17’sine qadar (saytta düğme, teşkilatçılar içün Romen tilinde ewelden doldurılğan e-poçtanı aça; alternativler: Gmail ve “Mesajnı kopiyalamaq”).
