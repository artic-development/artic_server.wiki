## **ARTIC SERVER API**
### BASE URL
##### 15.164.90.221:3333 <br>
##### https://articrew.ga (아직 연결 안해 놓음)
---

API문서

| 기능| URL    | 메소드            | 구현여부      | 담당자      |
| ------------ | ------------- | ---------------- | ---------------- | ---------------- | 
| [회원가입](https://github.com/artic-development/artic_server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)      | /auth/signup | POST            |O| 현영|
| [로그인](https://github.com/artic-development/artic_server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)      | /auth/signin | POST            |O| 현영|
| [소셜로그인](https://github.com/artic-development/artic_server/wiki/%ED%8E%98%EC%9D%B4%EC%8A%A4%EB%B6%81-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)      | /auth/facebook | POST            |O| 현영|
| [아티클 검색](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EA%B2%80%EC%83%89)      | /search/article?keyword=동현  |GET           |O| 세은|
| [아카이브 검색](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EA%B2%80%EC%83%89)      | /search/archive?keyword=동현  |GET           |O| 세은|
| [추천 검색어](https://github.com/artic-development/artic_server/wiki/%EC%B6%94%EC%B2%9C-%EA%B2%80%EC%83%89%EC%96%B4)      | /search/recommendation |GET           |O| 세은|
| [신규 아티클 더보기](https://github.com/artic-development/artic_server/wiki/%EC%8B%A0%EA%B7%9C-%EC%95%84%ED%8B%B0%ED%81%B4-%EB%8D%94%EB%B3%B4%EA%B8%B0)      | /home/article/articles/new | GET            |O|현영| 
| [아티클 하나 선택시](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%ED%95%98%EB%82%98-%EC%84%A0%ED%83%9D%EC%8B%9C)      |/home/article/{article_idx}/new | GET            |O| 현영|
| [신규 아카이브 더보기](https://github.com/artic-development/artic_server/wiki/%EC%8B%A0%EA%B7%9C-%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EB%8D%94%EB%B3%B4%EA%B8%B0)      | /home/archive/archives/new | GET            |O| 현영|
| [신규 아카이브 하나 선택](https://github.com/artic-development/artic_server/wiki/%EC%8B%A0%EA%B7%9C-%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%ED%95%98%EB%82%98%EC%84%A0%ED%83%9D)      |/home/archive/{article_idx}| GET            |O| 현영|
| [최근 읽은 아티클 보기](https://github.com/artic-development/artic_server/wiki/%EC%B5%9C%EA%B7%BC-%EC%9D%BD%EC%9D%80-%EC%95%84%ED%8B%B0%ED%81%B4-%EB%8D%94%EB%B3%B4%EA%B8%B0)      | /home/article/history | GET            |O| 현영|
| [아틱의 추천](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B1%EC%9D%98-%EC%B6%94%EC%B2%9C)      | /home/article/pick | GET            |O| 현영|
| [홈 카테고리별 아카이브](https://github.com/artic-development/artic_server/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%B3%84-%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%A1%B0%ED%9A%8C)      | /home/archive/category/{category_idx} | GET            |O| 현영|
| [카테고리](https://github.com/artic-development/artic_server/wiki/%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC)      | /category | GET            |O| 영우|
|[아카이브 조회](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)      | /category/{category_idx}/archives | GET            |O| 현영|
|[아카이브 등록](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EB%93%B1%EB%A1%9D)      | /archive | POST            |O| 현영|
|[아카이브 수정](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%88%98%EC%A0%95)      | /archive/{archive_idx} | PUT            |O| 현영|
|[아카이브 삭제](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%82%AD%EC%A0%9C)      | /archive/{archive_idx} | DELETE            |O| 현영|
| [아카이브 스크랩](https://github.com/artic-development/artic_server/wiki/%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%8A%A4%ED%81%AC%EB%9E%A9)      | /archive/add/{archive_idx} | POST            |O| 영우|
| [아티클 목록](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EB%AA%A9%EB%A1%9D)      | /archive/{archive_idx}/articles | GET            |O| 세은|
| [아티클 등록](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EB%93%B1%EB%A1%9D)      | /archive/{archive_idx}/article | POST            |O| 세은|
| [아티클 삭제](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EC%82%AD%EC%A0%9C)      | /archive/article/{article_idx} | DELETE            |O| 세은|
| [아티클 담기](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EB%8B%B4%EA%B8%B0)      | /archive/{archive_idx}/article/{article_idx} | POST            |O| 세은|
| [아티클 담기 취소](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EB%8B%B4%EA%B8%B0-%EC%B7%A8%EC%86%8C)      | /archive/{archive_idx}/article/{article_idx} | DELETE            |O|세은| 
| [아티클 좋아요/좋아요 취소](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EC%A2%8B%EC%95%84%EC%9A%94---%EC%A2%8B%EC%95%84%EC%9A%94-%EC%B7%A8%EC%86%8C)      | /archive/article/{article_idx}/like | POST            |O| 세은|
| [아티클 읽기 (아티클 클릭)](https://github.com/artic-development/artic_server/wiki/%EC%95%84%ED%8B%B0%ED%81%B4-%EC%9D%BD%EA%B8%B0-(%EC%95%84%ED%8B%B0%ED%81%B4-%ED%81%B4%EB%A6%AD))      | /archive/article/{article_idx}/history | POST            |O| 세은|
| [마이페이지 조회](https://github.com/artic-development/artic_server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C)      | /mypage | GET            |O| 영우|
| [마이페이지 수정](https://github.com/artic-development/artic_server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%88%98%EC%A0%95)      | /mypage | PUT            |O| 영우|
| [내 아카이브 목록](https://github.com/artic-development/artic_server/wiki/%EB%82%B4-%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EC%A1%B0%ED%9A%8C)      | /mypage/archive/mine |GET           |O|영우| 
| [스크랩 한 아카이브 목록](https://github.com/artic-development/artic_server/wiki/%EC%8A%A4%ED%81%AC%EB%9E%A9%ED%95%9C-%EC%95%84%EC%B9%B4%EC%9D%B4%EB%B8%8C-%EB%AA%A9%EB%A1%9D)      | /mypage/archive/scrap |GET           |O| 영우|
| [알림 조회](https://github.com/artic-development/artic_server/wiki/%EC%95%8C%EB%A6%BC%EC%A1%B0%ED%9A%8C)      | /notification |GET           |O| 영우|
| [읽음으로 바꿈](https://github.com/artic-development/artic_server/wiki/%EC%9D%BD%EC%9D%8C%EC%9C%BC%EB%A1%9C-%EB%B0%94%EA%BF%88)      | /notification/read |PUT           |O| 영우|
| [추천아티클 알림 발송](https://github.com/artic-development/artic_server/wiki/%EC%B6%94%EC%B2%9C-%EC%95%84%ED%8B%B0%ED%81%B4-%EC%95%8C%EB%A6%BC-%EB%B0%9C%EC%86%A1)      | /notification/1 |POST           |O| 영우|
| [읽지않은 아티클 알림 발송](https://github.com/artic-development/artic_server/wiki/%EC%9D%BD%EC%A7%80%EC%95%8A%EC%9D%80-%EC%95%84%ED%8B%B0%ED%81%B4-%EC%95%8C%EB%A6%BC-%EB%B0%9C%EC%86%A1)      | /notification/2 |POST           |O| 영우|

