# Cours ASFAN – Introduction à l’ufologie (quatrième série)

[English](README.md) · [Română](README.ro.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Version : 0.1.0 · Dernière mise à jour : 2026-11-19

Site du cours en ligne gratuit **« Introduction à l’ufologie »** (quatrième série, du 18 novembre 2026 au 26 mai 2027, le mercredi de 19 h à 21 h, heure de Roumanie, via ZOOM), organisé par **ASFAN** – l’Association pour l’étude des phénomènes aérospatiaux non identifiés. Coordinateur : Dan D. Farcaș.

**Adresse :** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Contenu

| Quoi | Où |
|---|---|
| Site statique, une page par langue (servi par GitHub Pages) | racine du dépôt : `index.html` (sections : invitation, programme, inscription, QR) |
| Redirections depuis les anciennes adresses (`program.html`, `sesiune-N.html`, etc.) et page 404 | `*.html` à la racine, `404.html` |
| Domaine propre | `CNAME` (**à ne pas supprimer** ; `build.py` le régénère) |
| Les 7 autres langues | `en/ fr/ it/ es/ pt/ de/ hu/` (même structure ; `hreflang` + `sitemap.xml`) |
| Variante en un seul fichier HTML (hors ligne, toutes les langues) | générée dans `dist/` (non versionnée) ; les variantes livrées sont sur la branche `variante` |
| Images de l’affiche, uniquement pour la variante avec affiche | `src/art/` |
| Images, CSS, JS, polices, codes QR | `assets/` |
| Calendriers `.ics` (un par séance + le cours complet, par langue) | `calendar/` |
| Source du générateur et traductions | `src/` |

Deux thèmes graphiques (**Moai** et **Anzi**, Moai par défaut), reproduisant les affiches du cours sur ordinateur, avec des variantes optimisées pour tablette et mobile.

## Régénération

```bash
pip install segno pillow
python3 src/build.py          # régénère le site (8 langues) à la racine du dépôt
python3 src/build_single.py   # régénère dist/curs-asfan-online.html

# variantes (facultatif)
SIMPLE=1 python3 src/build.py   # sans titres/étiquettes dérivés : seulement le texte du plan
# POSTER=1: la variante avec la page-affiche (copiez d’abord src/art/* dans assets/)
python3 src/i18n/check.py en  # valide une traduction par rapport à ro.json
```

Les textes se trouvent dans `src/i18n/<code>.json` (source : `ro.json`). Pour une nouvelle langue : copiez `ro.json`, traduisez les valeurs (en conservant les balises HTML et les `{espaces réservés}`), ajoutez le code dans `LANGS` de `src/build.py` et `src/build_single.py`.

## Crédits et licences

Code (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`) : Apache-2.0, voir [LICENSE](LICENSE). Ne sont pas couverts : les textes du cours, le logo d’ASFAN, les noms, les visuels d’affiche et les photographies, qui sont © ASFAN / leurs auteurs et utilisés avec autorisation.

Polices : **Montserrat** et **Source Sans 3**, sous licence SIL Open Font License 1.1 (textes dans `assets/fonts/OFL-*.txt`), intégrées via les paquets Fontsource. Les images de l’affiche et la photographie appartiennent à ASFAN / à leurs auteurs.

## Inscription

Par e-mail à adrian.urzica@gmail.com, jusqu’au 17 novembre 2026 (le bouton du site ouvre l’e-mail prérempli, en roumain, pour les organisateurs ; alternatives : Gmail et « Copier le message »).
