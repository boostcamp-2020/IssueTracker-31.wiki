
## 전체 user 목록 API
- Method: GET
- Endpoint: /users

- responses
    - 성공
        ```js
        res.status(200).json({
          success: true,
          data: [{
              id: <user_id>,
              nickname: <user_nickname>,
              profileUrl: <user_profileUrl>,
          }, {...},
          ]
        })
        ```
    - DB 에러
        ```js
        res.status(600).json({
          success: false,
          message: "데이터베이스 에러",
        })
        ```
    - 서버 내부 에러
        ```js
        res.status(500).json({
          success: false,
          message: "서버 내부 오류",
        })
        ```
