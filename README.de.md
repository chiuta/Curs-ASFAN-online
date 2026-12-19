# ASFAN-Kurs – Einführung in die Ufologie (vierte Reihe)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · **Deutsch** · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Version: 0.1.0 · Letzte Aktualisierung: 2026-11-19

Website des kostenlosen Online-Kurses **„Einführung in die Ufologie“** (vierte Reihe, 18. November 2026 – 26. Mai 2027, mittwochs 19:00–21:00 Uhr rumänischer Zeit, über ZOOM), veranstaltet von **ASFAN** – dem Verein zur Erforschung unidentifizierter Luft- und Raumfahrterscheinungen. Koordinator: Dan D. Farcaș.

**Adresse:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Inhalt

| Was | Wo |
|---|---|
| Statische Website, eine Seite pro Sprache (von GitHub Pages ausgeliefert) | Wurzel des Repositorys: `index.html` (Abschnitte: Einladung, Programm, Anmeldung, QR) |
| Weiterleitungen von den alten Adressen (`program.html`, `sesiune-N.html` usw.) und 404-Seite | `*.html` im Wurzelverzeichnis, `404.html` |
| Eigene Domain | `CNAME` (**nicht löschen**; `build.py` erzeugt sie neu) |
| Die anderen 7 Sprachen | `en/ fr/ it/ es/ pt/ de/ hu/` (gleiche Struktur; `hreflang` + `sitemap.xml`) |
| Variante in einer einzigen HTML-Datei (offline, alle Sprachen) | wird in `dist/` erzeugt (nicht eingecheckt); die gelieferten Varianten liegen im Zweig `variante` |
| Plakatbilder, nur für die Variante mit Plakat | `src/art/` |
| Bilder, CSS, JS, Schriften, QR-Codes | `assets/` |
| Kalender `.ics` (einer pro Sitzung + der gesamte Kurs, je Sprache) | `calendar/` |
| Quelle des Generators und Übersetzungen | `src/` |

Zwei Design-Themen (**Moai** und **Anzi**, standardmäßig Moai), die die Kursplakate am Desktop nachbilden, mit für Tablet und Smartphone optimierten Varianten.

## Neu erzeugen

```bash
pip install segno pillow
python3 src/build.py          # erzeugt die Website (8 Sprachen) im Wurzelverzeichnis neu
python3 src/build_single.py   # erzeugt dist/curs-asfan-online.html neu

# Varianten (optional)
SIMPLE=1 python3 src/build.py   # ohne abgeleitete Titel/Beschriftungen: nur der Text aus dem Plan
# POSTER=1: die Variante mit der Plakatseite (zuerst src/art/* nach assets/ kopieren)
python3 src/i18n/check.py en  # prüft eine Übersetzung gegen ro.json
```

Die Texte stehen in `src/i18n/<Code>.json` (Quelle: `ro.json`). Für eine neue Sprache: `ro.json` kopieren, die Werte übersetzen (HTML-Tags und `{Platzhalter}` beibehalten), den Code in `LANGS` in `src/build.py` und `src/build_single.py` ergänzen.

## Danksagungen und Lizenzen

Code (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, siehe [LICENSE](LICENSE). Nicht abgedeckt: die Kurstexte, das ASFAN-Logo, Namen, Plakatgrafiken und Fotografien, die © ASFAN / ihren Urhebern gehören und mit Erlaubnis verwendet werden.

Schriften: **Montserrat** und **Source Sans 3** unter der SIL Open Font License 1.1 (Texte in `assets/fonts/OFL-*.txt`), über die Fontsource-Pakete eingebunden. Die Plakatbilder und das Foto gehören ASFAN / ihren Urhebern.

## Anmeldung

Per E-Mail an adrian.urzica@gmail.com, bis zum 17. November 2026 (die Schaltfläche auf der Website öffnet die vorausgefüllte E-Mail, auf Rumänisch, für die Veranstalter; Alternativen: Gmail und „Nachricht kopieren“).
