# ԱՍՖԱՆ դասընթաց – Ներածություն ուֆոլոգիա (չորրորդ շարք)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · **Հայերեն** · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Տարբերակ՝ 0.1.0 · Վերջին թարմացում՝ 2026 թ. նոյեմբերի 19

**«Ներածություն ուֆոլոգիա»** անվճար առցանց դասընթացի կայքը (չորրորդ շարք՝ 2026 թ. նոյեմբերի 18 – 2027 թ. մայիսի 26, չորեքշաբթի օրերին 19:00–21:00 Ռումինիայի ժամանակով, ZOOM-ի միջոցով), որը կազմակերպում է **ԱՍՖԱՆ**-ը՝ Անհայտ օդատիեզերական երևույթների ուսումնասիրության ասոցիացիան։ Համակարգող՝ Դան Դ. Ֆարկաշ։

**Հասցե՝** <https://curs.asfan.online> · **ԱՍՖԱՆ՝** <https://www.asfanufo.ro>

## Բովանդակություն

| Ինչ | Որտեղ |
|---|---|
| Ստատիկ կայք, մեկ էջ յուրաքանչյուր լեզվի համար (տեղադրված է GitHub Pages-ում) | պահոցի արմատ՝ `index.html` (բաժիններ՝ հրավեր, ծրագիր, գրանցում, QR) |
| Վերահասցեավորումներ հին հասցեներից (`program.html`, `sesiune-N.html` և այլն) և 404 էջը | `*.html` արմատում, `404.html` |
| Սեփական դոմեն | `CNAME` (**չջնջել**․ `build.py`-ը վերստեղծում է այն) |
| Մյուս 7 լեզուները | `en/ fr/ it/ es/ pt/ de/ hu/` (նույն կառուցվածքը․ `hreflang` + `sitemap.xml`) |
| Մեկ ֆայլով HTML տարբերակ (անցանց, բոլոր լեզուները) | ստեղծվում է `dist/`-ում (չի ներառվում commit-ում)․ տրամադրվող տարբերակները գտնվում են `variante` ճյուղում |
| Պաստառների պատկերներ, միայն պաստառային տարբերակի համար | `src/art/` |
| Պատկերներ, CSS, JS, տառատեսակներ, QR կոդեր | `assets/` |
| `.ics` օրացույցներ (մեկական յուրաքանչյուր նիստի համար + ամբողջ դասընթացը, յուրաքանչյուր լեզվով) | `calendar/` |
| Գեներատորի սկզբնական կոդ և թարգմանություններ | `src/` |

Երկու ձևավորման թեմա (**Moai** և **Anzi**, լռելյայն՝ Moai), որոնք համակարգչի վրա վերարտադրում են դասընթացի պաստառները, պլանշետի և բջջային հեռախոսի համար օպտիմալացված տարբերակներով։

## Վերստեղծում

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Տեքստերը գտնվում են `src/i18n/<code>.json`-ում (աղբյուրը՝ `ro.json`)։ Նոր լեզվի համար՝ պատճենեք `ro.json`-ը, թարգմանեք արժեքները (պահպանելով HTML պիտակները և `{placeholders}`), ավելացրեք կոդը `src/build.py`-ի և `src/build_single.py`-ի `LANGS`-ում։

## Հեղինակներ և արտոնագրեր

Տառատեսակներ՝ **Montserrat** և **Source Sans 3**՝ SIL Open Font License 1.1 արտոնագրով (տեքստերը՝ `assets/fonts/OFL-*.txt`-ում), ներառված Fontsource փաթեթների միջոցով։ Պաստառների պատկերները և լուսանկարը պատկանում են ԱՍՖԱՆ-ին / իրենց հեղինակներին։

## Գրանցում

Էլ. փոստով՝ adrian.urzica@gmail.com հասցեով, մինչև 2026 թ. նոյեմբերի 17-ը (կայքի կոճակը բացում է կազմակերպիչների համար նախապես լրացված էլ. նամակը՝ ռումիներեն․ այլընտրանքներ՝ Gmail և «Պատճենել նամակը»)։
