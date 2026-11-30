# 피클 비서실 (pickle-office)

돌아가는 정기 루틴과 발표·마감 일정을 한 화면에서 보는 정적 대시보드입니다.
빌드 도구 없이 `index.html` + `data.json` 두 파일로 동작하고, GitHub Pages로 바로 열립니다.

- 주소: https://whiillow.github.io/-/
- 화면: 비서실 데스크(작업실 상태) · 루틴 현황 · D-Day 타임라인
- 배포: GitHub Pages가 `gh-pages` 브랜치를 바라봅니다. `main`을 고친 뒤 아래처럼 한 번 더 올리면 반영됩니다.

```sh
git push origin main
git push origin main:gh-pages
```

(저장소 Settings → Pages에서 Source를 `main` / `(root)`로 바꾸면 두 번째 줄은 필요 없어집니다.)

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면 전체 (스타일·스크립트 포함, 외부 의존은 Pretendard 폰트 CDN 하나) |
| `data.json` | 현황 데이터. 이 파일만 고치면 화면이 바뀝니다 |

## 데이터 고치는 법

`data.json`의 최상위 키입니다.

- `updated` — 화면 우측 상단에 표시되는 기준 시각 (ISO 8601, `+09:00`)
- `office` — 비서실 이름과 캐릭터 문구
- `stats` — 데스크 상단 숫자 카드 (`label`, `value`, `unit`, `hint`)
- `today` — 오늘 처리한 일 목록
- `rooms` — 작업실 카드 (`state`: `on` 가동 / `watch` 대기)
- `routines` — 가동 중인 루틴 (`schedule`, `latest`, `lastRun`, `nextRun`)
- `paused` — 잠시 멈춘 루틴 (`since`, `why`)
- `timeline` — `{ "date": "YYYY-MM-DD", "time": "HH:MM"(선택), "title": "...", "kind": "contest|coupon|trial|movie|notice", "note": "...", "done": false }`

`timeline`의 D-Day는 브라우저에서 오늘 날짜 기준으로 다시 계산되므로, 지난 일정은 그대로 두어도 `D+3`처럼 자동으로 넘어갑니다.

## 이 저장소에 담지 않는 것

공개 저장소이므로 이름·연락처·주소·계정·보유 금액 같은 개인정보는 넣지 않습니다.
스케줄 이름과 날짜·회차만 기록합니다.
