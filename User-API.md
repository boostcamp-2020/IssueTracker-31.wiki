- [자체 로그인](https://github.com/boostcamp-2020/IssueTracker-31/wiki/User-API#%EC%9E%90%EC%B2%B4-%EB%A1%9C%EA%B7%B8%EC%9D%B8-could)
- [Oauth Github 로그인 ](https://github.com/boostcamp-2020/IssueTracker-31/wiki/User-API#oauth-github-%EB%A1%9C%EA%B7%B8%EC%9D%B8)
- [토큰 검증](https://github.com/boostcamp-2020/IssueTracker-31/wiki/User-API#%ED%86%A0%ED%81%B0-%EA%B2%80%EC%A6%9D)
- [자체 회원가입](https://github.com/boostcamp-2020/IssueTracker-31/wiki/User-API#%EC%9E%90%EC%B2%B4-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-could)
- [전체 user 목록](https://github.com/boostcamp-2020/IssueTracker-31/wiki/User-API#%EC%A0%84%EC%B2%B4-user-%EB%AA%A9%EB%A1%9D-%EC%A0%84%EC%B2%B4-assignees-%EB%AA%A9%EB%A1%9D-)


## 자체 로그인 (could)
## Oauth Github 로그인 
## 토큰 검증
## 자체 회원가입 (could)
## 전체 user 목록 (전체 assignees 목록 ) ⭕️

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
