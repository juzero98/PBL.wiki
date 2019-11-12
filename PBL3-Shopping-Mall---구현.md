# Firebase Database를 활용한 Shopping Mall 제작 - 구현

## 한성 마켓(Hansung Market)
- 음식 배달 쇼핑 애플리케이션
- 기능
1) 카테고리 별 제품 나열(채소, 수산/해산, 정육/계란, 음료/계산, 국/반찬/메인요리)
2) 목록에서 선택한 제품 상세정보
3) 제품 검색

## 카테고리 별 제품 나열
![image](https://user-images.githubusercontent.com/55425596/68669204-5272bc00-058d-11ea-979c-18a3f85466eb.png)
![image](https://user-images.githubusercontent.com/55425596/68669211-57377000-058d-11ea-950a-69d664e3a5ad.png)
## 목록에서 선택한 제품 상세정보
![image](https://user-images.githubusercontent.com/55425596/68669218-5a326080-058d-11ea-8101-2270da15547f.png)
![image](https://user-images.githubusercontent.com/55425596/68669221-5d2d5100-058d-11ea-856a-24042849555d.png)
## 제품 검색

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