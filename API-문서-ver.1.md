# API 문서 - airbnb 5조


## API 요청 주소
* 

## 시나리오
* Github Login - OAuth
* 로그인 완료 후 도시 선택 화면
* 도시 선택 후 해당 도시 (10) 간략정보 요청 (메인 화면)
* 스크롤 내릴 때마다 (10) 데이터 더 요청
* 하트 클릭 시 Patch 요청으로 해당 유저의 즐겨찾기 숙소 등록
* 즐겨찾기 탭 클릭 시 해당 유저의 즐겨 찾기 숙소 목록 반환
* 필터(날짜, 가격, )


## 변수명 설명
|이름|설명|
|--|--|
|offset|시작하는 레코드 몇 번째인지
|limit|몇 개의 레코드인지


## api 설명

|number|method|url|설명|참고
|--|--|--|--|--|
|1|GET|/cities|도시 리스트 조회
|2|GET|/cities/{cityId}/rooms?offset=100&limit=25|해당 도시 스크롤 마다 요청|ex.100번째 레코드부터 125번째 레코드까지
|3|GET|/cities/{cityId}/rooms?checkin=2020-06-16&checkout=2020-06-18&guests=1&price_min=149468&price_max=214854|숙소 필터링|필터 조건: 날짜, 인원, 가격 /  request parameter는 선택적으로 요청
|4|PATCH|/cities/{cityId}/rooms/{roomId}|즐겨찾기 등록/해제 요청|로그인 정보 필요
|5|GET|/wishlists|즐겨찾기 목록|로그인 정보 필요
|6|GET|/cities/{cityId}/rooms/{roomId}|방 상세 정보 페이지
|7|POST|/cities/{cityId}/rooms/{roomId}/reservation|예약하기, request body에 날짜와 인원 정보 담아서 요청 (날짜, 인원 필수)
|8|GET|/cities/{cityId}/rooms/{roomId}/reservation| 예약 조회하기
|9|DELETE|/cities/{cityId}/rooms/{roomId}/reservation |예약 취소하기
|10|GET|/cities/{cityId}/rooms?checkin=2020-06-16&checkout=2020-06-18&guests=1&price_min=149468&price_max=214854/map | 구글 map api (실제 airbnb서비스: 날짜가 필터링 되어있을 경우 search_by_map=true라는 request parameter 받음)
|11|GET| |지도 확대, 축소 시 

---
## Json 형태
### 1. 도시 리스트
GET {url}/cities
```json
{
    "status_code": 200,
    "data": [
        {
            "city_id": 1,
            "city_name": "Asheville, North Carolina, United States"
        },
        {
            "city_id": 2,
            "city_name": "Austin, Texas, United States"
        },
        ...생략
        ]
}
```

---

### 2. 선택 도시 메인 화면, 3. 조건 필터링, 5. 즐겨찾기 목록
* 2번, 3번, 5번 api 요청에 같은 형식의 response가 갈 것으로 예상
* 5번 api의 경우 favorite 항목이 무조건 true
* 로그인 한 유저의 정보가 필요(즐겨찾기 표시 여부)

2. GET {url}/cities/{cityId}/rooms?offset=1&limit=10
3. GET {url}/cities/{cityId}?checkin=2020-06-16&checkout=2020-06-18&guests=1&price_min=149468&price_max=214854
5. GET {url}/wishlists

```json
{
	"status_code": 200,
	"data": [
        {
            "room_id": 1,
            "room_name": "French Chic Loft",
            "thumbnail_image": "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "is_super_host": true,
            "room_type": "Private room",
            "beds": 2,
            "scores": 4.33,
            "reviews": 138,
            "favorite": false
		},
        {
            "room_id": 2,
            "room_name": "Charming Victorian home - twin beds + breakfast",
            "thumbnail_image": "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "is_super_host": true,
            "room_type": "Private room",
            "beds": 2,
            "scores": 4.33,
            "reviews": 138,
            "favorite": false
        },
        {
            "room_id": 3,
            "room_name": "French Chic Loft",
            "thumbnail_image": "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "is_super_host": true,
            "room_type": "Private room",
            "beds": 2,
            "scores": 4.33,
            "reviews": 138,
            "favorite": false
        },
        ...생략
        {
            "room_id": 10,
            "room_name": "Charming Victorian home - twin beds + breakfast",
            "thumbnail_image": "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "is_super_host": true,
            "room_type": "Private room",
            "beds": 2,
            "scores": 4.33,
            "reviews": 138,
            "favorite": false
        }
    ]
}
```
---

### 4. 즐겨찾기 등록 / 해제
PATCH {url}/wish/cities/{cityId}/rooms/{roomId}
```json
{
    "status_code": 200,
    "data": 
    {
        "room_id": 1,
        "room_name": "French Chic Loft",
        "favorite": true
    }
}
```
---
### 6. 방 상세 정보 페이지
GET {url}/cities/{cityId}/rooms/{roomId}
```json
{
    "status_code": 200,
    "data":
        {
            "room_id": 1,
            "room_name": "French Chic Loft",
            "address": "Asheville, NC, United States",
            "thumbnail_image": "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "image_lists": [
            "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large",
            "https://a0.muscache.com/im/pictures/29807425/62a6b073_original.jpg?aki_policy=large"
            ]
            "is_super_host": true,
            "host_name": "Evelyne"
            "host_thumbnail_image": "https://a0.muscache.com/im/users/165529/profile_pic/1313449545/original.jpg?aki_policy=profile_small"
            "room_type": "Private room",
            "beds": 2,
            "price": ,
            "sale_price": ,
            "scores": 4.33,
            "reviews": 138,
            "amenities": "{Internet,Wifi,"Air conditioning",Kitchen,"Free parking on premises",Breakfast,"Pets live on this property",Cat(s),"Indoor fireplace",Heating,Washer,Dryer,"Smoke detector","Carbon monoxide detector","First aid kit","Fire extinguisher",Essentials,Shampoo,Hangers,"Hair dryer",Iron,"translation missing: en.hosting_amenity_49","translation missing: en.hosting_amenity_50","Hot water","Bed linens","Extra pillows and blankets","Patio or balcony","Garden or backyard","Host greets you"}",
            "cleaning_fee": ,
            "maximum_guests": 
            "favorite": false
        }
}
        
```

---
### 7. 예약하기
POST {url}/cities/{cityId}/rooms/{roomId}/reservation
* Request Body에 날짜(체크인, 체크아웃), 인원 수 정보를 필수로 요청을 보냄 

```json
{
    "status_code": 200,
    "data":
        {
            "room_id": 1,
            "reservation_status": true            
        }

}
```
---

### 8. 예약 조회
GET {url}/cities/{cityId}/rooms/{roomId}/reservation

```json
{
    "status_code": 200,
    "data":
        {
            "room_id": 1,
            "room_name": "French Chic Loft",
            "room_type": "Private room",
            "price": ,
            "sale_price": ,
            "scores": 4.33,
            "reviews": 138,
            "check_in": "2020-03-29",
            "check_out": "2020-03-31",
            "guests": 1,
//            "nights": 2,
            "cleaning_fee": ,
            "service_fee": ,
            "ocupation_taxes_and_fees": ,
            "total_fee": 
        }
}
```
---
### 9. 예약 취소
DELETE 
{url}/cities/{cityId}/rooms/{roomId}/reservation

```json
{
    "status_code": 200,
    "data":
        {
            "room_id": 1,
            "reservation_status": false            
        }
}
```
---

### 10. 지도 최초 화면