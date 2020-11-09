- [전체 user 목록 (전체 assignees 목록 )](#전체-user-목록-전체-assignees-목록-) ⭕️
- [Oauth Github 로그인](#oauth-github-로그인)
- [토큰 검증](#토큰-검증)
- [자체 로그인 (could)](#자체-로그인-could)
- [자체 회원가입 (could)](#자체-회원가입-could)

## 전체 user 목록 (전체 assignees 목록 )

| Method | Endpoint |
|:------:|:--------:|
|  GET   | /users   |


- responses
    - 성공
        ```js
        res.status(200).json({
          success: true,
          data: [{
              id: <user_id>,
              nickname: <user_nickname>,
              profileUrl: <user_profileUrl>,
          }, {...}]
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

## Oauth Github 로그인 
## 토큰 검증
## 자체 로그인 (could)
## 자체 회원가입 (could)