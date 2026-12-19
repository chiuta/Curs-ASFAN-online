# Curso ASFAN – Introducción a la ufología (cuarta serie)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versión: 0.1.0 · Última actualización: 2026-11-19

Sitio del curso en línea gratuito **«Introducción a la ufología»** (cuarta serie, del 18 de noviembre de 2026 al 26 de mayo de 2027, los miércoles de 19:00 a 21:00, hora de Rumanía, por ZOOM), organizado por **ASFAN** – la Asociación para el estudio de los fenómenos aeroespaciales no identificados. Coordinador: Dan D. Farcaș.

**Dirección:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Contenido

| Qué | Dónde |
|---|---|
| Sitio estático, una página por idioma (servido por GitHub Pages) | raíz del repositorio: `index.html` (secciones: invitación, programa, inscripción, QR) |
| Redirecciones desde las direcciones antiguas (`program.html`, `sesiune-N.html`, etc.) y página 404 | `*.html` en la raíz, `404.html` |
| Dominio propio | `CNAME` (**no se borra**; `build.py` lo regenera) |
| Los otros 7 idiomas | `en/ fr/ it/ es/ pt/ de/ hu/` (misma estructura; `hreflang` + `sitemap.xml`) |
| Variante en un solo archivo HTML (sin conexión, todos los idiomas) | se genera en `dist/` (sin confirmar); las variantes entregadas están en la rama `variante` |
| Imágenes del cartel, solo para la variante con cartel | `src/art/` |
| Imágenes, CSS, JS, fuentes, códigos QR | `assets/` |
| Calendarios `.ics` (uno por sesión + el curso completo, por idioma) | `calendar/` |
| Código del generador y traducciones | `src/` |

Dos temas de diseño (**Moai** y **Anzi**, Moai por defecto), que reproducen los carteles del curso en escritorio, con variantes optimizadas para tableta y móvil.

## Regeneración

```bash
pip install segno pillow
python3 src/build.py          # regenera el sitio (8 idiomas) en la raíz del repositorio
python3 src/build_single.py   # regenera dist/curs-asfan-online.html

# variantes (opcional)
SIMPLE=1 python3 src/build.py   # sin títulos/etiquetas derivados: solo el texto del plan
# POSTER=1: la variante con la página-cartel (copia antes src/art/* en assets/)
python3 src/i18n/check.py en  # valida una traducción frente a ro.json
```

Los textos están en `src/i18n/<código>.json` (fuente: `ro.json`). Para un idioma nuevo: copia `ro.json`, traduce los valores (conservando las etiquetas HTML y los `{marcadores}`), añade el código en `LANGS` de `src/build.py` y `src/build_single.py`.

## Créditos y licencias

Código (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, véase [LICENSE](LICENSE). No quedan cubiertos: los textos del curso, el logotipo de ASFAN, los nombres, los carteles y las fotografías, que son © ASFAN / sus autores y se usan con permiso.

Fuentes: **Montserrat** y **Source Sans 3**, con licencia SIL Open Font License 1.1 (textos en `assets/fonts/OFL-*.txt`), incluidas mediante los paquetes de Fontsource. Las imágenes del cartel y la fotografía pertenecen a ASFAN / a sus autores.

## Inscripción

Por correo electrónico a adrian.urzica@gmail.com, hasta el 17 de noviembre de 2026 (el botón del sitio abre el correo prellenado, en rumano, para los organizadores; alternativas: Gmail y «Copiar el mensaje»).
