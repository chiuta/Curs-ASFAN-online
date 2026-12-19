# ASFAN 강좌 – UFO학 입문(네 번째 시리즈)

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · **한국어** · [中文](README.zh.md)

버전: 0.1.0 · 마지막 업데이트: 2026-11-19

무료 온라인 강좌 “**UFO학 입문**”(네 번째 시리즈, 2026년 11월 18일 ~ 2027년 5월 26일, 매주 수요일 19:00~21:00 루마니아 시간, ZOOM으로 진행)의 웹사이트입니다. 주최는 **ASFAN**(미확인 항공우주 현상 연구 협회)입니다. 코디네이터: Dan D. Farcaș.

**주소:** <https://curs.asfan.online> · **ASFAN:** <https://www.asfanufo.ro>

## 내용

| 항목 | 위치 |
|---|---|
| 정적 사이트, 언어별로 한 페이지(GitHub Pages로 제공) | 저장소 루트: `index.html`(섹션: 초대, 프로그램, 등록, QR) |
| 이전 주소(`program.html`, `sesiune-N.html` 등)에서의 리디렉션과 404 페이지 | 루트의 `*.html`, `404.html` |
| 사용자 지정 도메인 | `CNAME`(**삭제하지 마십시오**. `build.py`가 다시 생성합니다) |
| 나머지 7개 언어 | `en/ fr/ it/ es/ pt/ de/ hu/`(같은 구조. `hreflang` + `sitemap.xml`) |
| 단일 HTML 파일 버전(오프라인, 모든 언어) | `dist/`에 생성됩니다(커밋하지 않음). 배포된 변형은 `variante` 브랜치에 있습니다 |
| 포스터 이미지(포스터 변형 전용) | `src/art/` |
| 이미지, CSS, JS, 글꼴, QR 코드 | `assets/` |
| `.ics` 캘린더(세션마다 하나 + 전체 강좌, 언어별) | `calendar/` |
| 생성기 소스와 번역 | `src/` |

데스크톱에서 강좌 포스터를 재현하는 두 가지 디자인 테마(**Moai**와 **Anzi**, 기본값은 Moai)가 있으며, 태블릿과 모바일에 맞게 최적화한 변형도 제공합니다.

## 재생성

```bash
pip install segno pillow
python3 src/build.py          # 사이트(8개 언어)를 저장소 루트에 다시 생성합니다
python3 src/build_single.py   # dist/curs-asfan-online.html을 다시 생성합니다

# 변형(선택 사항)
SIMPLE=1 python3 src/build.py   # 파생된 제목/라벨 없이: 계획의 텍스트만
# POSTER=1: 포스터 페이지가 있는 변형(먼저 src/art/*를 assets/로 복사합니다)
python3 src/i18n/check.py en  # 번역을 ro.json과 대조해 검증합니다
```

텍스트는 `src/i18n/<code>.json`에 있습니다(원본: `ro.json`). 새 언어를 추가하려면 `ro.json`을 복사하고, 값을 번역한 다음(HTML 태그와 `{placeholders}`는 그대로 둡니다), `src/build.py`와 `src/build_single.py`의 `LANGS`에 코드를 추가하십시오.

## 크레딧 및 라이선스

코드(`src/build.py`, `src/build_single.py`, `assets/app.js`, `assets/style.css`): Apache-2.0, [LICENSE](LICENSE)를 참조하십시오. 적용 대상이 아닌 것: 강좌 텍스트, ASFAN 로고, 이름, 포스터 아트워크와 사진은 © ASFAN / 각 저작자에게 있으며 허락을 받아 사용합니다.

글꼴: **Montserrat**와 **Source Sans 3**, SIL Open Font License 1.1 적용(라이선스 문서는 `assets/fonts/OFL-*.txt`), Fontsource 패키지를 통해 포함했습니다. 포스터 이미지와 사진은 ASFAN / 각 저작자의 소유입니다.

## 등록

adrian.urzica@gmail.com으로 이메일을 보내 주십시오. 마감은 2026년 11월 17일입니다(사이트의 버튼을 누르면 주최 측을 위해 루마니아어로 미리 작성된 이메일이 열립니다. 대안: Gmail과 “메시지 복사”).
