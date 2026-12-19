# ASFAN kursı – Ufologiyağa kirişüv (dördünci seriya)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versiya: 0.1.0 · Soñki yañartuv: 2026-11-19

Bedava onlayn **“Ufologiyağa kirişüv”** kursınıñ internet saytı (dördünci seriya, 2026 senesi 18 noyabr – 2027 senesi 26 mayıs, Romaniya saatı ile çarşenbe künlerinde 19:00–21:00, ZOOM vastasınen). Ayarlayıcı: **ASFAN** – Añlaşılmağan Aerokosmos Hadiselerini Tedqiq Etüv Cemiyeti. Koordinator: Dan D. Farcaș.

**Adres:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Münderice

| Ne | Ne yerde |
|---|---|
| Statik sayt, er til içün bir sayfa (GitHub Pages vastasınen hızmet ete) | depo kökü: `index.html` (bölükler: davet, program, yazılma, QR) |
| Eski adreslerden yollamalar (`program.html`, `sesiune-N.html` ve ilh.) ve 404 sayfası | kökte `*.html`, `404.html` |
| Öz domen adı | `CNAME` (**silmeñiz**; `build.py` onı yañıdan yarata) |
| Diger 7 til | `en/ fr/ it/ es/ pt/ de/ hu/` (aynı yapı; `hreflang` + `sitemap.xml`) |
| Bir HTML dosyasından ibaret nusha (oflayn, bütün tiller) | `dist/` içinde yaratıla (depoğa kirsetilmey); teslim etilgen variantlar `variante` dalındadır |
| Afişa resimleri, yalñız afişalı variant içün | `src/art/` |
| Resimler, CSS, JS, şriftler, QR kodları | `assets/` |
| `.ics` takvimleri (er oturım içün bir + bütün kurs, er til içün) | `calendar/` |
| Yaratıcı menbası ve tercimeler | `src/` |

Eki dizayn teması (**Moai** ve **Anzi**, ög vaziyette Moai), kompyuterde kurs afişalarını tekrarlay; planşet ve telefon içün eñ yahşı ayarlanğan variantlar da bar.

## Yañıdan yaratuv

```bash
pip install segno pillow
python3 src/build.py          # saytnı (8 til) depo kökünde yañıdan yarata
python3 src/build_single.py   # dist/curs-asfan-online.html dosyasını yañıdan yarata

# variantlar (ihtiyariy)
SIMPLE=1 python3 src/build.py   # türetilgen serlevalar/etiketler olmadan: yalñız plandaki metin
# POSTER=1: afişa sayfalı variant (evel src/art/* dosyalarını assets/ içine kopiyalañız)
python3 src/i18n/check.py en  # bir tercimeni ro.json ile teşkerip tasdiqlay
```

Metinler `src/i18n/<code>.json` içindedir (menba: `ro.json`). Yañı til içün: `ro.json` dosyasını kopiyalañız, deñerlerni tercime etiñiz (HTML teglerini ve `{placeholders}` saqlap), kodnı `src/build.py` ve `src/build_single.py` içindeki `LANGS` ğa ilâve etiñiz.

## Müelliflik ve lisenziyalar

Kod (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, bak: [LICENSE](LICENSE). Şümulge kirmegenler: kurs metinleri, ASFAN logotipi, adlar, afişa sanatı ve fotoğraflar; olar © ASFAN / olarnıñ müelliflerine aittir ve izin ile qullanıla.

Şriftler: **Montserrat** ve **Source Sans 3**, SIL Open Font License 1.1 altında (metinler `assets/fonts/OFL-*.txt` içinde), Fontsource paketleri vastasınen qoşulğan. Afişa resimleri ve fotoğraf ASFAN / müelliflerine aittir.

## Yazılma

adrian.urzica@gmail.com adresine e-poçta ile, 2026 senesi 17 noyabrge qadar (sayttaki töğme teşkilâtçılar içün Romen tilinde ögünden toldurılğan e-poçtanı aça; alternativler: Gmail ve “Mektüpni nusha et”).
