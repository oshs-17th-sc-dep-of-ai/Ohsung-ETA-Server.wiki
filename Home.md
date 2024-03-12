# API 문서
## 전체 루트 구조
```md
* 사용자에게 보여지는 영역
* 이 루트는 사용자에게 보여주기만 해야 함
  데이터를 쓰는 것과 같은 작업은 API에서만 수행하도록 작성할 것.
/board/
  /<board_id>/
    /.
    /<post_id>
    /popular
    /recent
    /write
/chat/
  /user/<user_id>
  /group/<group_id>
/user/
  /register
  /login
  /logout
  /profile
  /settings
/util/
  /timetable/
    /create
    /get
  /grade_calculator

---
* 사용자에게 보여지지 않는 영역
* API 문서 작성 시 이 루트 기준으로 작성
/API
  /board
    /<board_id>
    /<post_id>
      /popular
      /recent
    /write
  /chat
    /user/<user_id>    (ws)
    /group/<group_id>  (ws)
  /user
    /register
    /login
    /logout
    /profile
  /util
    /timetable
    /grade_calculator
```


## API 루트
### board
### chat
### user
### util


## 기타 참고 자료

- [테이블 스키마](https://github.com/oshs-17th-sc-dep-of-ai/Ohsung-ETA-Server/wiki/%EA%B8%B0%ED%83%80:-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%8A%A4%ED%82%A4%EB%A7%88)