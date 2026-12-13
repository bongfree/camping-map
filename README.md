# 캠핑 지도

우리 캠핑 멤버(3가정)가 같이 보는 캠핑장 지도예요. https://bongfree.github.io/camping-map/

- 목록: 한국관광공사 고캠핑 공공데이터. 트레이더스 연산점에서 차로 150km 안의 부산·울산·대구·경남·경북 일반야영장·오토캠핑장만.
- 데이터: Supabase 프로젝트 camping-map. 목록은 Edge Function `sync-campsites`가 받아 `campsites` 테이블에 저장해요 (고캠핑 인증키는 Supabase 비밀 값 `GOCAMPING_API_KEY`에만 있어요).
- 차로 거리: OSRM 공개 길찾기(오픈스트리트맵 도로 데이터)로 계산. 카카오내비와 조금 다를 수 있어요.
- 기록(가보고 싶어요·다녀왔어요·메모·태그)은 그룹 비밀번호를 확인하는 함수로만 저장돼요.
- 지도: 카카오맵 (부산픽스와 같은 키, bongfree.github.io 도메인).
- 목록 새로 받기: Supabase > Edge Functions > sync-campsites > Test > Send Request (30분에 한 번까지).
