# 대림 비서실 · AI 오피스

대림님의 AI 오피스 대시보드 PWA입니다. 휴대폰(갤럭시 폴드 등)과 데스크톱에서 사용할 수 있습니다.

- 라이브: https://jdlguy1004-create.github.io/daelim-office/
- 설치: 휴대폰 브라우저에서 위 주소를 연 뒤 "홈 화면에 추가"를 선택하면 앱처럼 실행됩니다.

## 수정하는 방법 (중요)

GitHub Pages가 이 저장소의 `gh-pages` 브랜치를 배포 원본으로 사용하고 있습니다.
**`main`에 올리면 사이트에는 반영되지 않습니다.** 수정한 뒤 아래처럼 `gh-pages`로도 밀어 주세요.

```bash
git add -A && git commit -m "수정 내용"
git push origin main
git push origin main:gh-pages
```

반영까지 보통 30초~1분 걸립니다. 이미 설치된 앱은 서비스 워커(`sw.js`) 캐시 때문에
새로고침을 한두 번 해야 최신 화면이 보일 수 있습니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 대시보드 본체 (반응형: 폴드 세로 = 위아래 배치, 데스크톱 = 좌우 배치) |
| `manifest.webmanifest` | 앱 이름·아이콘·standalone 설정 |
| `sw.js` | 오프라인 캐시용 서비스 워커 |
| `icon-192.png`, `icon-512.png` | 앱 아이콘 |
