# 825

- PR: https://github.com/woowacourse-teams/2026-jachwi-sunbae/pull/825
- 제목: [FE][Fix] 매물 상세 지도 마커를 사진 카드로 맞추고 휴대폰 동 이름표를 한 단계 멀리서 보인다
- 브랜치: `fix/property-detail-marker-and-zoom`, 커밋 `efdb9acf`
- 촬영: 2026-11-29, 로컬 개발 서버(dev API), Playwright 헤드리스 Chromium, 390x844, iPhone UA, 터치 에뮬레이션, 미리보기 매물
- 전: `origin/develop` `7ce9a10c`, 후: 위 커밋

| 파일 | 내용 |
| --- | --- |
| `3-detail-map-crop-*` | 매물 상세 주변 지도의 매물 마커 |
| `6-chips-3-*` | 동네 찾기 결과 지도를 ctrl+휠로 같은 만큼(세 번) 축소한 뒤 동 이름표 |
| `7-step-mobile-*` | 내 기록 선택한 매물 시트에서 다음 매물(약 10km)을 누른 뒤 0.2, 0.4, 0.7, 1.3초 화면. 전은 줄였다가 다시 확대, 후는 확대 단계 그대로 바로 이동(MSW 목 매물, 커밋 `815ea713`) |
| `7-step-desktop-after.png` | 데스크탑 상세 칸 다음 매물 뒤 0.4초 화면 |
| `8-desktop-*` | 데스크탑 1280x800, 1440x900 강남역 40분 결과를 8단계(후는 7단계도)로 본 화면. 전은 8단계에서 라벨 0개, 후는 295개(커밋 `723b2e0f`) |
| `9-mobile-chips-*` | 390x844 강남역 40분 결과 단계별 동 이름표. json은 단계별 칠한 동 수, 보이는 이름표 수, 확대했는데 사라진 동과 가린 동(커밋 `b7cddf85`) |
