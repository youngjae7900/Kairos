# 카이로스의 복리연구가 — 적립식 복리 시뮬레이터

나스닥100(QQQ·QLD·TQQQ)과 미국채 20년+(TLT·UBT·TMF)를 실제 일간 데이터로 비교하는 무료 적립식 복리 계산기입니다.
원화·달러로 적립액과 기간을 넣으면 최종 자산과 최대 낙폭(MDD)을 바로 계산합니다. (교육용, 투자 권유 아님)

- 문의: 이영재 부장 · 010-6214-7900
- 원본: `https://etf21-debug.github.io/-/etf21/` (etf21-debug/- 의 gh-pages, etf21/ 경로)
- 구성: 정적 HTML 한 장(`index.html`) + 데이터(`data.js`, `data-catalog.js`) + 시세 갱신(`market-live.js`)

## 배포

`main` 브랜치 루트를 GitHub Pages 로 올리면 됩니다. 저장소 이름이 `kairos` 라면 주소는
`https://<계정>.github.io/kairos/` 입니다. 배포 스크립트: `bash work/deploy_etf21.sh <owner/repo>`
(스크립트가 canonical·og:url·sitemap·공유 링크의 주소를 실제 배포 주소로 바꿔 커밋합니다.)
