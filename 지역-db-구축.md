1) 카카오api 통해 장소 검색해서 좌표 db에 저장시 아래 api를 통해 지역코드를 찾아와 같이 저장해줌 > 지역코드 조회 api

https://sgis.kostat.go.kr/developer/html/newOpenApi/api/dataApi/personal.html
https://sgis.kostat.go.kr/developer/html/newOpenApi/api/dataApi/addressBoundary.html#geocode


2) 좌표로 행정구역정보 받기
다양한 좌표계에 대한 좌표값을 받아 해당 좌표에 부합하는 행정동, 법정동을 얻는 API입니다. 대략적인 지역 정보를 제공하여 해당 위치에 맞는 다른 서비스(맛집, 날씨 등등)를 연계하는데 활용 가능합니다.

https://developers.kakao.com/docs/latest/ko/local/dev-guide