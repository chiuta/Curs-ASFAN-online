# ASFAN Kursu – Ufolojiye Giriş (dördüncü seri)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.1.0 · Son güncelleme: 19.11.2026

**ASFAN** – Tanımlanamayan Havacılık ve Uzay Olaylarını İnceleme Derneği – tarafından düzenlenen ücretsiz çevrim içi **“Ufolojiye Giriş”** kursunun (dördüncü seri, 18 Kasım 2026 – 26 Mayıs 2027, çarşamba günleri Romanya saatiyle 19:00–21:00, ZOOM üzerinden) web sitesi. Koordinatör: Dan D. Farcaș.

**Adres:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## İçindekiler

| Ne | Nerede |
|---|---|
| Statik site, her dil için bir sayfa (GitHub Pages ile sunulur) | deponun kökü: `index.html` (bölümler: davet, program, kayıt, QR) |
| Eski adreslerden (`program.html`, `sesiune-N.html` vb.) yönlendirmeler ve 404 sayfası | kökteki `*.html`, `404.html` |
| Özel alan adı | `CNAME` (**silmeyin**; `build.py` yeniden oluşturur) |
| Diğer 7 dil | `en/ fr/ it/ es/ pt/ de/ hu/` (aynı yapı; `hreflang` + `sitemap.xml`) |
| Tek dosyalık HTML sürümü (çevrim dışı, tüm diller) | `dist/` içinde üretilir (commit edilmez); teslim edilen varyantlar `variante` dalındadır |
| Afiş görselleri, yalnızca afiş varyantı için | `src/art/` |
| Görseller, CSS, JS, yazı tipleri, QR kodları | `assets/` |
| `.ics` takvimleri (her oturum için bir tane + tüm kurs, her dil için) | `calendar/` |
| Üreteç kaynağı ve çeviriler | `src/` |

Masaüstünde kurs afişlerini yeniden üreten, tablet ve mobil için optimize edilmiş varyantlara sahip iki tasarım teması (**Moai** ve **Anzi**, varsayılan Moai).

## Yeniden oluşturma

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Metinler `src/i18n/<code>.json` içindedir (kaynak: `ro.json`). Yeni bir dil için: `ro.json` dosyasını kopyalayın, değerleri çevirin (HTML etiketlerini ve `{placeholders}` ifadelerini koruyarak), kodu `src/build.py` ve `src/build_single.py` içindeki `LANGS` listesine ekleyin.

## Katkılar ve lisanslar

Yazı tipleri: **Montserrat** ve **Source Sans 3**, SIL Open Font License 1.1 kapsamında (metinler `assets/fonts/OFL-*.txt` içinde), Fontsource paketleri aracılığıyla dahil edilmiştir. Afiş görselleri ve fotoğraf ASFAN’a / yazarlarına aittir.

## Kayıt

adrian.urzica@gmail.com adresine e-posta ile, 17 Kasım 2026’ya kadar (sitedeki düğme, organizatörler için Romence önceden doldurulmuş e-postayı açar; alternatifler: Gmail ve “Mesajı kopyala”).
