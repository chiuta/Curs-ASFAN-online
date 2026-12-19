# ASFAN Kursu – Ufolojiye Giriş (dördüncü seri)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Sürüm: 0.1.0 · Son güncelleme: 2026-11-19

Ücretsiz çevrimiçi **“Ufolojiye Giriş”** kursunun web sitesi (dördüncü seri, 18 Kasım 2026 – 26 Mayıs 2027, Romanya saatiyle çarşamba günleri 19:00–21:00, ZOOM üzerinden). Kursu **ASFAN** – Tanımlanamayan Havacılık ve Uzay Olaylarını İnceleme Derneği düzenlemektedir. Koordinatör: Dan D. Farcaș.

**Adres:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## İçindekiler

| Ne | Nerede |
|---|---|
| Statik site, her dil için bir sayfa (GitHub Pages ile sunulur) | deponun kök dizini: `index.html` (bölümler: davet, program, kayıt, QR) |
| Eski adreslerden yönlendirmeler (`program.html`, `sesiune-N.html` vb.) ve 404 sayfası | kökteki `*.html`, `404.html` |
| Özel alan adı | `CNAME` (**silmeyin**; `build.py` yeniden oluşturur) |
| Diğer 7 dil | `en/ fr/ it/ es/ pt/ de/ hu/` (aynı yapı; `hreflang` + `sitemap.xml`) |
| Tek dosyalık HTML sürümü (çevrimdışı, tüm diller) | `dist/` içinde üretilir (depoya eklenmez); teslim edilen varyantlar `variante` dalındadır |
| Afiş görselleri, yalnızca afişli varyant için | `src/art/` |
| Görseller, CSS, JS, yazı tipleri, QR kodları | `assets/` |
| `.ics` takvimleri (her oturum için bir tane + tüm kurs, dil başına) | `calendar/` |
| Üreteç kaynağı ve çeviriler | `src/` |

İki tasarım teması (**Moai** ve **Anzi**, varsayılan Moai), bilgisayarda kurs afişlerini yeniden üretir; ayrıca tablet ve mobil için optimize edilmiş varyantlar da vardır.

## Yeniden üretme

```bash
pip install segno pillow
python3 src/build.py          # siteyi (8 dil) deponun kök dizininde yeniden üretir
python3 src/build_single.py   # dist/curs-asfan-online.html dosyasını yeniden üretir

# varyantlar (isteğe bağlı)
SIMPLE=1 python3 src/build.py   # türetilmiş başlıklar/etiketler olmadan: yalnızca plandaki metin
# POSTER=1: afiş sayfalı varyant (önce src/art/* dosyalarını assets/ içine kopyalayın)
python3 src/i18n/check.py en  # bir çeviriyi ro.json ile karşılaştırarak doğrular
```

Metinler `src/i18n/<code>.json` içindedir (kaynak: `ro.json`). Yeni bir dil için: `ro.json` dosyasını kopyalayın, değerleri çevirin (HTML etiketlerini ve `{placeholders}` ifadelerini koruyarak), kodu `src/build.py` ve `src/build_single.py` içindeki `LANGS` listesine ekleyin.

## Katkılar ve lisanslar

Kod (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, bkz. [LICENSE](LICENSE). Kapsam dışında: kurs metinleri, ASFAN logosu, adlar, afiş çizimleri ve fotoğraflar; bunlar © ASFAN / yazarlarına aittir ve izinle kullanılmaktadır.

Yazı tipleri: **Montserrat** ve **Source Sans 3**, SIL Open Font License 1.1 kapsamında (metinler `assets/fonts/OFL-*.txt` içinde), Fontsource paketleri aracılığıyla dahil edilmiştir. Afiş görselleri ve fotoğraf ASFAN / yazarlarına aittir.

## Kayıt

adrian.urzica@gmail.com adresine e-posta ile, 17 Kasım 2026'ya kadar (sitedeki düğme, düzenleyiciler için Romence önceden doldurulmuş e-postayı açar; alternatifler: Gmail ve “İletiyi kopyala”).
