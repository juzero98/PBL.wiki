# Firebase Database를 활용한 Shopping Mall 제작 - 구현

## 한성 마켓(Hansung Market)
- 음식 배달 쇼핑 애플리케이션
- 기능
1) 카테고리 별 제품 나열(채소, 수산/해산, 정육/계란, 음료/계산, 국/반찬/메인요리)
2) 목록에서 선택한 제품 상세정보
3) 제품 검색

## 카테고리 별 제품 나열

![image](https://user-images.githubusercontent.com/55425596/68669420-cc0aaa00-058d-11ea-8a35-0901dda13119.png)
![image](https://user-images.githubusercontent.com/55425596/68669427-d2992180-058d-11ea-8aca-52da01022c18.png)
![움짤1](https://user-images.githubusercontent.com/55425596/68673303-c1084780-0596-11ea-8498-78681a4ea62c.gif)

- TabLayout을 사용하여 카테고리 구현
- Activity에 카테고리별 Fragment를 추가
- Cloud Firestore에서 쿼리문을 사용하여 해당 카테고리에 속하는 제품들의 상세정보(이미지, 제품명, 가격)를 불러옴

## 목록에서 선택한 제품 상세정보

![image](https://user-images.githubusercontent.com/55425596/68669444-e0e73d80-058d-11ea-8830-9222d8a44d5c.png)
![image](https://user-images.githubusercontent.com/55425596/68669446-e3e22e00-058d-11ea-85e8-b41995e96aa8.png)
![움짤3](https://user-images.githubusercontent.com/55425596/68673305-c1a0de00-0596-11ea-8827-5a9de6704ea5.gif)

- Cloud Firestore에서 쿼리문을 사용하여 선택된 제품의 상세정보(이미지, 제품명, 가격, 카테고리, 원산지)를 불러옴

## 제품 검색

![image](https://user-images.githubusercontent.com/56015798/68672632-5c002200-0595-11ea-8fff-2f44c6e4c1fc.png)
![image](https://user-images.githubusercontent.com/56015798/68672588-47238e80-0595-11ea-9739-e07f9fe97a87.png)
![움짤2](https://user-images.githubusercontent.com/55425596/68673301-c1084780-0596-11ea-9e64-da3cbd9dba20.gif)

- Cloud Firestore에서 쿼리문을 사용하여 검색창에 입력된 제품의 상세정보(이미지, 제품명, 가격)를 불러옴

## 좋았던 점
1. 데이터 관리
- 데이터를 실시간으로 추가하거나 변경할 수 있고, 쉽게 데이터 정보를 받아올 수 있었다.
2. DB 연동
- 팀원 각각이 다른 애플리케이션을 사용하더라도 같은 DB를 연동하여 쉽게 사용할 수 있었다.

## 힘들었던 점
1. 부분검색 불가능
- firebase의 firestore는 부분 검색을 구현할 쿼리를 지원하지 않고 유료 서비스를 사용하기를 권장하였다. 이 때문에 전체 검색은 구현하였지만 firestore만으로 부분 검색을 구현하기는 어려웠다.
2. 레이아웃
- Tab Layout으로 카테고리를 구현할 때, Tab을 추가하는 부분이 어려웠다.
3. 이미지
- Cloud firestore에서 이미지를 저장하고 불러오는 과정이 복잡했다. Storage에 이미지를 저장한 뒤, URL을 DB에 저장하여 코드에서 'Glide'라는 프레임워크를 사용하여 불러올 수 있었다.