# 스포츠 컨디셔닝 서폿 · 안산점 앱

스포츠 컨디셔닝 서폿 안산점의 Google Apps Script 웹앱을 휴대폰 홈 화면에서
앱처럼 열 수 있게 감싼 PWA 페이지입니다.

- 앱 주소: https://malin920726-spec.github.io/support-ansan-app/
- 안쪽 화면: Apps Script 웹앱(`/exec`)을 전체 화면 iframe으로 표시
- 홈 화면 추가: Android Chrome → 메뉴의 **앱 설치** / iPhone Safari → 공유 → **홈 화면에 추가**

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 전체 화면 iframe + 로딩 스플래시 + 안 뜰 때 새 창으로 여는 버튼 |
| `manifest.webmanifest` | 앱 이름(서폿 안산), 아이콘, 테마 색(#ffffff) |
| `sw.js` | 설치형 PWA 인식용 서비스 워커(앱 껍데기만 캐시, Apps Script 요청은 그대로 통과) |
| `icon-192.png` `icon-512.png` `apple-touch-icon.png` | 매장 로고, 흰 바탕, 여백 12% |
| `maskable-192.png` `maskable-512.png` | 원형 마스크에 잘리지 않게 여백을 더 준 버전 |

## 수정 방법

앱 화면(Apps Script)을 고치면 이 저장소는 건드릴 필요가 없습니다.
주소가 바뀌면 `index.html`의 iframe `src`와 아래쪽 새 창 열기 링크를 함께 바꾸고 커밋하세요.
