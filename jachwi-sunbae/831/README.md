# jachwi-sunbae #831

- PR: https://github.com/woowacourse-teams/2026-jachwi-sunbae/pull/831
- 제목: [FE][Fix] 동네 지도 매물 시트의 뒤로가기를 없애고 휴대폰 랜딩 영상을 로고 밑으로 올린다
- 브랜치: fix/finder-sheet-back-landing-video

| 파일 | 내용 |
| --- | --- |
| before-finder-sheet.png, after-finder-sheet.png | 휴대폰 390x844, 동네 찾기 지도에서 내 매물 시트 머리(전은 뒤로가기 있음) |
| before-landing.png, after-landing.png | 휴대폰 390x844, 랜딩 첫 화면(후는 영상이 로고 바로 밑) |

조건: 로컬 webpack dev 서버, MSW 목 데이터, 실제 네이버 지도 SDK, 헤드리스 Chromium, 전은 origin/develop 52786ed9, 2026-11-29.
