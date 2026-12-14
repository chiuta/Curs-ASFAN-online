# ASFAN־קורס – הקדמה צו אופֿאָלאָגיע (פֿערטע סעריע)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · **ייִדיש** · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

ווערסיע: 0.1.0 · לעצטע דערנײַערונג: 19.11.2026

וועבזײַט פֿון דעם פֿרײַען אָנליין־קורס **„הקדמה צו אופֿאָלאָגיע“** (פֿערטע סעריע, 18טן נאָוועמבער 2026 – 26סטן מײַ 2027, מיטוואָכן 19:00–21:00 לויט רומענישער צײַט, דורך ZOOM), אָרגאַניזירט דורך **ASFAN** – די פֿאַראײניקונג פֿאַר דער לערנונג פֿון ניט־אידענטיפֿיצירטע אַעראָקאָסמישע דערשײַנונגען. קאָאָרדינאַטאָר: Dan D. Farcaș.

**אַדרעס:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## אינהאַלט

| וואָס | וווּ |
|---|---|
| סטאַטישער זײַט, איין בלאַט פֿאַר יעדער שפּראַך (באַדינט דורך GitHub Pages) | וואָרצל פֿון דער רעפּאָזיטאָריע: `index.html` (אָפּטײלן: אײַנלאַדונג, פּראָגראַם, אײַנשרײַבונג, QR) |
| איבערפֿירונגען פֿון די אַלטע אַדרעסן (`program.html`, `sesiune-N.html` א״אַז״וו) און דער 404־בלאַט | `*.html` אין דער וואָרצל, `404.html` |
| אײגענער דאָמען | `CNAME` (**ניט אויסמעקן**; `build.py` שאַפֿט אים נאָכאַמאָל) |
| די איבעריקע 7 שפּראַכן | `en/ fr/ it/ es/ pt/ de/ hu/` (די זעלבע סטרוקטור; `hreflang` + `sitemap.xml`) |
| איין־טעקע HTML־אויסגאַבע (אָן אינטערנעץ, אַלע שפּראַכן) | ווערט געשאַפֿן אין `dist/` (ניט קאָמיטירט); די אָפּגעגעבענע וואַריאַנטן זענען אין דער צווײַג `variante` |
| בילדער פֿון פּלאַקאַטן, נאָר פֿאַרן פּלאַקאַט־וואַריאַנט | `src/art/` |
| בילדער, CSS, JS, שריפֿטן, QR־קאָדן | `assets/` |
| קאַלענדאַרן `.ics` (איינער פֿאַר יעדער סעסיע + דער גאַנצער קורס, פֿאַר יעדער שפּראַך) | `calendar/` |
| מקור־קאָד פֿון דעם גענעראַטאָר און איבערזעצונגען | `src/` |

צוויי דיזײַן־טעמעס (**Moai** און **Anzi**, סטאַנדאַרט איז Moai), וואָס שאַפֿן נאָך די פּלאַקאַטן פֿון קורס אויף אַ דעסקטאָפּ, מיט וואַריאַנטן אָפּטימיזירט פֿאַר טאַבלעט און מאָביל.

## נאָכאַמאָליקע שאַפֿונג

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

די טעקסטן געפֿינען זיך אין `src/i18n/<code>.json` (מקור: `ro.json`). פֿאַר אַ נײַע שפּראַך: קאָפּיעט `ro.json`, איבערזעצט די ווערטן (האַלטנדיק די HTML־טאַגס און `{placeholders}`), לייגט צו דעם קאָד אין `LANGS` אין `src/build.py` און `src/build_single.py`.

## קרעדיטן און ליצענצן

שריפֿטן: **Montserrat** און **Source Sans 3**, אונטער דער SIL Open Font License 1.1 (טעקסטן אין `assets/fonts/OFL-*.txt`), אײַנגעשלאָסן דורך די Fontsource־פּעקלעך. די בילדער פֿון די פּלאַקאַטן און די פֿאָטאָגראַפֿיע געהערן צו ASFAN / זייערע מחברים.

## אײַנשרײַבונג

דורך אימעיל צו adrian.urzica@gmail.com, ביז דעם 17טן נאָוועמבער 2026 (דער קנעפּל אויפֿן זײַט עפֿנט אַן פֿאָרויס־אָנגעפֿולטן אימעיל, אין רומענישער שפּראַך, פֿאַר די אָרגאַניזאַטאָרן; אַלטערנאַטיוון: Gmail און „קאָפּירן די מעלדונג“).
