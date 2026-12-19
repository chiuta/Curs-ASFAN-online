# ASFANコース – UFO学入門（第4シリーズ）

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · **日本語** · [한국어](README.ko.md) · [中文](README.zh.md)

バージョン: 0.1.0 · 最終更新: 2026-11-19

無料オンラインコース「**UFO学入門**」（第4シリーズ、2026年11月18日～2027年5月26日、毎週水曜日19:00～21:00（ルーマニア時間）、ZOOMで開催）のウェブサイトです。主催は**ASFAN**（未確認航空宇宙現象研究協会）です。コーディネーター: Dan D. Farcaș。

**アドレス:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## 内容

| 項目 | 場所 |
|---|---|
| 静的サイト（言語ごとに1ページ、GitHub Pagesで配信） | リポジトリのルート: `index.html`（セクション: 招待、プログラム、登録、QR） |
| 旧アドレス（`program.html`、`sesiune-N.html` など）からのリダイレクトと404ページ | ルートの `*.html`、`404.html` |
| 独自ドメイン | `CNAME`（**削除しないでください**。`build.py` が再生成します） |
| ほかの7言語 | `en/ fr/ it/ es/ pt/ de/ hu/`（同じ構成。`hreflang` + `sitemap.xml`） |
| 単一HTMLファイル版（オフライン、全言語） | `dist/` に生成されます（コミットされません）。配布用のバリアントは `variante` ブランチにあります |
| ポスター画像（ポスター版のみ） | `src/art/` |
| 画像、CSS、JS、フォント、QRコード | `assets/` |
| `.ics` カレンダー（セッションごとに1つ＋コース全体、言語別） | `calendar/` |
| ジェネレーターのソースと翻訳 | `src/` |

デスクトップ向けにコースのポスターを再現した2つのデザインテーマ（**Moai** と **Anzi**、既定は Moai）があり、タブレットとモバイル向けに最適化したバリアントも用意しています。

## 再生成

```bash
pip install segno pillow
python3 src/build.py          # サイト（8言語）をリポジトリのルートに再生成します
python3 src/build_single.py   # dist/curs-asfan-online.html を再生成します

# バリアント（任意）
SIMPLE=1 python3 src/build.py   # 派生した見出し・ラベルなし: 計画のテキストのみ
# POSTER=1: ポスターページ付きのバリアント（先に src/art/* を assets/ にコピーします）
python3 src/i18n/check.py en  # 翻訳を ro.json と照合して検証します
```

テキストは `src/i18n/<code>.json` にあります（元: `ro.json`）。新しい言語を追加するには、`ro.json` をコピーし、値を翻訳して（HTMLタグと `{placeholders}` は残します）、`src/build.py` と `src/build_single.py` の `LANGS` にコードを追加してください。

## クレジットとライセンス

コード（`src/build.py`、`src/build_single.py`、`assets/app.js`、`assets/style.css`）: Apache-2.0、[LICENSE](LICENSE) を参照してください。対象外: コースのテキスト、ASFANのロゴ、名称、ポスターのアートワークと写真。これらは © ASFAN / 各作者に帰属し、許可を得て使用しています。

フォント: **Montserrat** と **Source Sans 3**（SIL Open Font License 1.1、ライセンス文は `assets/fonts/OFL-*.txt`）。Fontsource パッケージ経由で同梱しています。ポスター画像と写真は ASFAN / 各作者に帰属します。

## 登録

adrian.urzica@gmail.com へのメールで、2026年11月17日までにお申し込みください（サイト上のボタンを押すと、主催者宛てのルーマニア語で入力済みのメールが開きます。代替手段: Gmail と「メッセージをコピー」）。
