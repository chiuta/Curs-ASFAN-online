# Μάθημα ASFAN – Εισαγωγή στην ουφολογία (τέταρτη σειρά)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · **Ελληνικά** · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Έκδοση: 0.1.0 · Τελευταία ενημέρωση: 19.11.2026

Ιστότοπος του δωρεάν διαδικτυακού μαθήματος **«Εισαγωγή στην ουφολογία»** (τέταρτη σειρά, 18 Νοεμβρίου 2026 – 26 Μαΐου 2027, Τετάρτες 19:00–21:00 ώρα Ρουμανίας, μέσω ZOOM), που διοργανώνεται από την **ASFAN** – Ένωση για τη Μελέτη των Αναγνώριστων Αεροδιαστημικών Φαινομένων. Συντονιστής: Dan D. Farcaș.

**Διεύθυνση:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Περιεχόμενα

| Τι | Πού |
|---|---|
| Στατικός ιστότοπος, μία σελίδα ανά γλώσσα (εξυπηρετείται από το GitHub Pages) | ρίζα του αποθετηρίου: `index.html` (ενότητες: πρόσκληση, πρόγραμμα, εγγραφή, QR) |
| Ανακατευθύνσεις από τις παλιές διευθύνσεις (`program.html`, `sesiune-N.html` κ.λπ.) και η σελίδα 404 | `*.html` στη ρίζα, `404.html` |
| Προσαρμοσμένος τομέας | `CNAME` (**να μη διαγραφεί**· το `build.py` το αναδημιουργεί) |
| Οι υπόλοιπες 7 γλώσσες | `en/ fr/ it/ es/ pt/ de/ hu/` (ίδια δομή· `hreflang` + `sitemap.xml`) |
| Έκδοση HTML σε ένα αρχείο (χωρίς σύνδεση, όλες οι γλώσσες) | παράγεται στο `dist/` (δεν γίνεται commit)· οι παραδοθείσες παραλλαγές βρίσκονται στον κλάδο `variante` |
| Εικόνες αφισών, μόνο για την παραλλαγή με αφίσα | `src/art/` |
| Εικόνες, CSS, JS, γραμματοσειρές, κωδικοί QR | `assets/` |
| Ημερολόγια `.ics` (ένα ανά συνεδρία + ολόκληρο το μάθημα, ανά γλώσσα) | `calendar/` |
| Πηγαίος κώδικας της γεννήτριας και μεταφράσεις | `src/` |

Δύο θέματα σχεδίασης (**Moai** και **Anzi**, προεπιλογή το Moai), που αναπαράγουν τις αφίσες του μαθήματος σε υπολογιστή, με παραλλαγές βελτιστοποιημένες για tablet και κινητό.

## Αναδημιουργία

```bash
pip install segno pillow
python3 src/build.py          # regenerates the site (8 languages) in the repository root
python3 src/build_single.py   # regenerates dist/curs-asfan-online.html

# variants (optional)
SIMPLE=1 python3 src/build.py   # without derived titles/labels: only the text from the plan
# POSTER=1: the variant with the poster page (first copy src/art/* into assets/)
python3 src/i18n/check.py en  # validates a translation against ro.json
```

Τα κείμενα βρίσκονται στο `src/i18n/<code>.json` (πηγή: `ro.json`). Για νέα γλώσσα: αντιγράψτε το `ro.json`, μεταφράστε τις τιμές (διατηρώντας τις ετικέτες HTML και τα `{placeholders}`), προσθέστε τον κωδικό στο `LANGS` στα `src/build.py` και `src/build_single.py`.

## Πιστώσεις και άδειες

Γραμματοσειρές: **Montserrat** και **Source Sans 3**, υπό την άδεια SIL Open Font License 1.1 (κείμενα στο `assets/fonts/OFL-*.txt`), ενσωματωμένες μέσω των πακέτων Fontsource. Οι εικόνες των αφισών και η φωτογραφία ανήκουν στην ASFAN / στους δημιουργούς τους.

## Εγγραφή

Με e-mail στο adrian.urzica@gmail.com, έως τις 17 Νοεμβρίου 2026 (το κουμπί στον ιστότοπο ανοίγει το προσυμπληρωμένο e-mail, στα ρουμανικά, για τους διοργανωτές· εναλλακτικές: Gmail και «Αντιγραφή του μηνύματος»).
