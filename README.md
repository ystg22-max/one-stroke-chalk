# 한붓 칠판 — ONE STROKE CHALK

**붓을 떼지 않고, 모든 선을 딱 한 번씩.** 칠판 위 점과 선을 한붓으로 이어 7판을 완성하는 무료 브라우저 게임. (스튜디오 림 · Studio Lim)

- 라이브: https://ystg22-max.github.io/one-stroke-chalk/
- 조작: 점을 누르거나 드래그해서 이어 그리기 · 되돌리기 · 다시 그리기
- 외부 라이브러리·폰트·CDN 0(폰트 서브셋·칠판 질감 내장) — 단일 `index.html` 약 1.87MB · 외부 요청은 GA4 측정 스크립트(gtag.js) 1건뿐이며 오프라인·차단 시에도 게임은 그대로 동작

## 규칙

- 7판: 첫 획(4선) → 네모 집(6) → 별(6) → 집 두 채(9) → 육각 나비(7) → 칠판 미로(10) → 별의 별(10)
- 모든 선을 **붓을 떼지 않고 딱 한 번씩** 지나면 완성(오일러 경로)
- 별점: 되돌리기 0회 & 기준 시간 이내 ★★★ · 되돌리기 1회 이하 ★★ · 그 외 ★
- 최고 기록은 이 기기(localStorage)에만 저장 · 가입 없음 · 무료

## 계측 (GA4)

- 측정 ID `G-RQKNPBHQ00` · 이벤트 `play_start`(판 시작) · `ending`(판 완성) · `outbound_click`(퍼널 링크 클릭)
- 유입 UTM(`in_utm_source`, `in_utm_content`)을 `play_start`·`ending`에 자동 첨부

## 스튜디오 림 둘러보기

- 🎬 쇼릴 https://ystg22-max.github.io/showreel.html
- 🧲 무료 ROI 진단 https://ystg22-max.github.io/roi.html
- 🔮 2027 무료 사주 https://ystg22-max.github.io/saju/ko/
- 🎮 회귀 2000 https://ystg22-max.github.io/hoegwi2000/
- 🏪 쌀먹 타이쿤 https://ystg22-max.github.io/ssalmeok-tycoon/
- 🕯️ 야부엉 등불탑 https://ystg22-max.github.io/lantern-tower/
