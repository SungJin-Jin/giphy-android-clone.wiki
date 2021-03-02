## 0. 요구사항
  -  Trending GIFs 목록 화면
     - 목록 화면에서 각 아이템에 Favorite 버튼이 노출됨.
     - Favorite 버튼은 해당 아이템의 Favorite 상태를 나타내며, 누르면 Toggle 됨.

  - Favorites 화면
     - Favorite 된 아이템들의 목록
  - Favorites된 목록은 앱을 다시 시작해도 유지되도록 구현
  - Target API 29 / Min API 19

## 1. API

- Trending Endpoint : https://developers.giphy.com/docs/api/endpoint#trending


## 2. Data Class
- GIF : https://developers.giphy.com/docs/api/schema#gif-object
- Pagination : https://developers.giphy.com/docs/api/schema/#pagination-object
- Meta : https://developers.giphy.com/docs/api/schema/#meta-object