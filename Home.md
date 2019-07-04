### BASE URL
15.164.11.203:8080

API문서

| 기능| URL    | 메소드            | 구현여부      |
| ------------ | ------------- | ---------------- | ---------------- | 
| [회원가입](https://github.com/artic-development/artic_server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)      | /auth/signin | POST            |O| 
| 신규 아티클 더보기      | /home/article/new | POST            |O| 
| 신규 아티클 하나 선택시      | /home/article/new/:article_idx | GET            |O| 
| 신규 아카이브 더보기      | /home/archive/new | GET            |O| 
| 신규 아카이브 하나 선택      | /home/archive/new/:archive_idx| GET            |O| 
| 최근 읽은 아티클 보기      | /home/article/history | GET            |O| 
| 아틱의 추천      | /home/article/pick | GET            | | 
| 카테고리별 아카이브      | /home/archive/category/:category_idx | GET            | | 