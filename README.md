# 피클 비서실 (pickle-office)

돌아가는 정기 루틴과 발표·마감 일정을 한 화면에서 보는 정적 대시보드입니다.
빌드 도구 없이 `index.html` + `data.json` 두 파일로 동작하고, GitHub Pages로 바로 열립니다.

- 주소: https://whiillow.github.io/-/
- 화면: 비서실 데스크(작업실 상태) · 루틴 현황 · 일한 시간(순위) · D-Day 타임라인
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
- `hours` — 일한 시간 순위. 실행 기록에서 집계한 값만 넣습니다 (`mvp`·`slowest`·`items`). 아래 스크립트로 채웁니다.
- `timeline` — `{ "date": "YYYY-MM-DD", "time": "HH:MM"(선택), "title": "...", "kind": "contest|coupon|trial|movie|notice", "note": "...", "done": false }`

`timeline`의 D-Day는 브라우저에서 오늘 날짜 기준으로 다시 계산되므로, 지난 일정은 그대로 두어도 `D+3`처럼 자동으로 넘어갑니다.

## 일한 시간 순위 집계

`hours`는 손으로 적지 않고 실행 기록에서 계산합니다. 워크스페이스 루트에서:

```sh
python3 scripts/office_hours.py            # 집계 결과를 화면에만 출력
python3 scripts/office_hours.py --inject   # data.json 의 hours 블록을 갱신
```

- 소스: `handoffs/*/meta.json`의 `created_at`→`finished_at`, `scheduled-actions/*/runs/*/log.md`의 `Worked for …`. 두 곳에 같은 실행이 겹치면 한 번만 셉니다.
- 표시 이름은 스크립트의 `RULES` 표에서 정합니다. 폴더 이름을 그대로 쓰지 않으므로 개인정보가 새지 않습니다.
- 리셀·스니커즈·구직·건강·통화처럼 개인사가 얽힌 실행은 `EXCLUDE`로 빼고 집계하지 않습니다.

## 이 저장소에 담지 않는 것

공개 저장소이므로 이름·연락처·주소·계정·보유 금액 같은 개인정보는 넣지 않습니다.
스케줄 이름과 날짜·회차만 기록합니다.
