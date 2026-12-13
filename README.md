# 주말 무료주차 지도

현대카드 주말·공휴일 무료주차 제휴 주차장 39곳을 네이버 지도에 표시하는 정적 웹앱입니다. (비공식)

- 접속: https://yjinmo.github.io/weekend-free-parking/
- 주차장 링크 공유: `#lot-<id>` (예: `#lot-gs-grand-seoul`)
- 네이버지도 앱 열기: `nmap://` URL Scheme, 앱이 없으면 네이버 지도 웹으로 이동

## 설정 (`index.html` 상단 `CONFIG`)

| 항목 | 설명 |
|---|---|
| `NAVER_CLIENT_ID` | 네이버 클라우드 플랫폼 Maps Client ID (`ncpKeyId`). Dynamic Map, Geocoding 사용 설정 필요 |
| `CONGESTION_URL` | (선택) 실시간 주차가능대수 JSON을 돌려주는 프록시 주소. 비우면 "실시간 정보 없음" 표시 |
| `APP_NAME` | 네이버지도 URL Scheme의 `appname` |

네이버 클라우드 콘솔의 Maps Application에서 **Web 서비스 URL**에 `https://yjinmo.github.io` 를 등록해야 지도가 표시됩니다.
Client Secret은 이 앱에 필요 없으며 절대 코드에 넣지 마세요.

## 데이터 출처

- 주차장 목록: [현대카드 주말 무료 주차 대상 주차장 안내](https://www.hyundaicard.com/cpc/cr/CPCCR0201_02.html) (확인일 2026-12-13)
- 위치: 위 주소를 네이버 Geocoding으로 변환 (브라우저에 캐시)
- 혼잡도: 이 주차장들의 실시간 주차가능대수는 공개 데이터가 없어 표시하지 않습니다.
  서울시 실시간 데이터는 공영주차장만([OA-21709](https://data.seoul.go.kr/dataList/OA-21709/S/1/datasetView.do)), 한강공원은 일별 통계만([OA-21084](https://data.seoul.go.kr/dataList/OA-21084/S/1/datasetView.do)) 제공됩니다.
