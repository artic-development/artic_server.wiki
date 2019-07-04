### BASE URL
15.164.11.203:8080

API문서

| 기능| URL    | 메소드            | 구현여부      |
| ------------ | ------------- | ---------------- | ---------------- | 
| [회원가입](https://github.com/artic-development/artic_server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)      | /auth/signin | POST            |O| 
| [신규 아티클 더보기](https://github.com/artic-development/artic_server/wiki/%EC%8B%A0%EA%B7%9C-%EC%95%84%ED%8B%B0%ED%81%B4-%EB%8D%94%EB%B3%B4%EA%B8%B0)      | /home/article/new | GET            |O| 
| [신규 아티클 하나 선택시](https://github.com/artic-development/artic_server/wiki/%EC%8B%A0%EA%B7%9C-%EC%95%84%ED%8B%B0%ED%81%B4-%ED%95%98%EB%82%98-%EC%84%A0%ED%83%9D%EC%8B%9C)      | /home/article/new/:article_idx | GET            |O| 
| 신규 아카이브 더보기      | /home/archive/new | GET            |O| 
| 신규 아카이브 하나 선택      | /home/archive/new/:archive_idx| GET            |O| 
| 최근 읽은 아티클 보기      | /home/article/history | GET            |O| 
| [아틱의 추천](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B1%EC%9D%98-%EC%B6%94%EC%B2%9C)      | /home/article/pick | GET            |O| 
| [카테고리별 아카이브](https://github.com/artic-development/artic_server/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%B3%84-%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%A1%B0%ED%9A%8C)      | /home/archive/category/:category_idx | GET            |O| 
|[아카이브 조회](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)      | /home/archive/category/:category_idx | GET            |O| 
|[아카이브 등록](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EB%93%B1%EB%A1%9D)      | /home/archive/category/:category_idx | POST            |O| 
|[아카이브 수정](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%88%98%EC%A0%95)      | /home/archive/category/:category_idx | UPDATE            |O| 
|[아카이브 삭제](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%82%AD%EC%A0%9C)      | /home/archive/category/:category_idx | DELETE            |O| 
