# 우리들의 북로그 (BOOKLOG)

학생들이 자기 책장을 채우고, 서로의 독서노트를 보며 댓글을 나누는 우리들의 북로그 (BOOKLOG)입니다.

- **주소**: https://chaerrxc.github.io/bookshelf/
- **화면 파일**: `index.html` (HTML + CSS + JavaScript 한 파일)
- **데이터**: Google Sheets — Google Apps Script 웹앱의 JSON API 를 통해 읽고 씁니다.

## 구조

- 이 저장소(GitHub Pages)는 **화면만** 담당합니다.
- `index.html` 맨 위 `<head>` 의 어댑터가 `google.script.run` 이 없는 환경에서 호출을 Apps Script 웹앱의 JSON API(`POST { action, args }`)로 연결합니다.
- API 키·시트 ID 같은 민감한 정보와 서버 코드(`Code.gs`)는 이 저장소에 넣지 않습니다. 서버 코드는 Apps Script 프로젝트에서 관리합니다.

## 수정 방법

1. `index.html` 을 고쳐 `main` 브랜치에 push
2. GitHub Pages 반영(보통 1분 안팎) → https://chaerrxc.github.io/bookshelf/ 확인
