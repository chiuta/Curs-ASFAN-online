# Curso ASFAN – Introdução à ufologia (quarta série)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Português** · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versão: 0.1.0 · Última atualização: 2026-11-19

Site do curso online gratuito **«Introdução à ufologia»** (quarta série, de 18 de novembro de 2026 a 26 de maio de 2027, às quartas-feiras das 19:00 às 21:00, hora da Roménia, por ZOOM), organizado pela **ASFAN** – Associação para o Estudo dos Fenómenos Aeroespaciais Não Identificados. Coordenador: Dan D. Farcaș.

**Endereço:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## Conteúdo

| O quê | Onde |
|---|---|
| Site estático, uma página por idioma (servido pelo GitHub Pages) | raiz do repositório: `index.html` (secções: convite, programa, inscrição, QR) |
| Redirecionamentos dos endereços antigos (`program.html`, `sesiune-N.html`, etc.) e página 404 | `*.html` na raiz, `404.html` |
| Domínio próprio | `CNAME` (**não apagar**; `build.py` regenera-o) |
| Os outros 7 idiomas | `en/ fr/ it/ es/ pt/ de/ hu/` (mesma estrutura; `hreflang` + `sitemap.xml`) |
| Variante num único ficheiro HTML (offline, todos os idiomas) | gerada em `dist/` (não versionada); as variantes entregues estão no ramo `variante` |
| Imagens do cartaz, só para a variante com cartaz | `src/art/` |
| Imagens, CSS, JS, tipos de letra, códigos QR | `assets/` |
| Calendários `.ics` (um por sessão + o curso completo, por idioma) | `calendar/` |
| Código do gerador e traduções | `src/` |

Dois temas de design (**Moai** e **Anzi**, Moai por omissão), que reproduzem os cartazes do curso no computador, com variantes otimizadas para tablet e telemóvel.

## Regeneração

```bash
pip install segno pillow
python3 src/build.py          # regenera o site (8 idiomas) na raiz do repositório
python3 src/build_single.py   # regenera dist/curs-asfan-online.html

# variantes (opcional)
SIMPLE=1 python3 src/build.py   # sem títulos/etiquetas derivados: só o texto do plano
# POSTER=1: a variante com a página-cartaz (copie antes src/art/* para assets/)
python3 src/i18n/check.py en  # valida uma tradução face a ro.json
```

Os textos estão em `src/i18n/<código>.json` (fonte: `ro.json`). Para um idioma novo: copie `ro.json`, traduza os valores (mantendo as etiquetas HTML e os `{marcadores}`), adicione o código em `LANGS` de `src/build.py` e `src/build_single.py`.

## Créditos e licenças

Código (`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, ver [LICENSE](LICENSE). Não abrangidos: os textos do curso, o logótipo da ASFAN, os nomes, as artes do cartaz e as fotografias, que são © ASFAN / os respetivos autores e usados com autorização.

Tipos de letra: **Montserrat** e **Source Sans 3**, sob a licença SIL Open Font License 1.1 (textos em `assets/fonts/OFL-*.txt`), incluídos através dos pacotes Fontsource. As imagens do cartaz e a fotografia pertencem à ASFAN / aos respetivos autores.

## Inscrição

Por e-mail para adrian.urzica@gmail.com, até 17 de novembro de 2026 (o botão do site abre o e-mail pré-preenchido, em romeno, para os organizadores; alternativas: Gmail e «Copiar a mensagem»).
