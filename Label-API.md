- [전체 Label 목록](https://github.com/boostcamp-2020/IssueTracker-31/wiki/Label-API#%EC%A0%84%EC%B2%B4-label-%EB%AA%A9%EB%A1%9D)  ⭕ 
- [생성](https://github.com/boostcamp-2020/IssueTracker-31/wiki/Label-API#%EC%83%9D%EC%84%B1)  ⭕ 
- [삭제](https://github.com/boostcamp-2020/IssueTracker-31/wiki/Label-API#%EC%82%AD%EC%A0%9C)  ⭕ 
- [수정](https://github.com/boostcamp-2020/IssueTracker-31/wiki/Label-API#%EC%88%98%EC%A0%95)  ⭕ 


## 전체 Label 목록 
| Method | Endpoint |
|:------:|:--------:|
| GET | /labels  |

- responses
    - 성공
        ```js
        res.status(200).json({
          success: true,
          data: [{
              id: <label_id>,
              name: <label_name>,
              descriprtion: <label_description>,
              color: <label_color>,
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


## 생성 
| Method | Endpoint |
|:------:|:--------:|
| POST | /labels  |
- body
    ```json
    {
        "name": "<label_name>",
        "description": "<labe_description>",
        "color": "<label_color>",
    }
    ```
- responses
    - 성공
        ```js
        res.status(201).json({
          success: true,
          data: {
            id: <label_id>
          }
        })
        ```
    - 잘못된 요청
        - 파라미터가 안오거나 잘못왔을 때
        ```js
        res.status(400).json({
          success: false,
          message: "파라미터 값이 잘못 되었습니다.",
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
## 삭제 ⭕
| Method | Endpoint |
|:------:|:--------:|
| DELETE | /labels/:id  |

- responses
    - 성공
        ```js
        res.status(200).json({
          success: true
        })
        ```
    - 잘못된 요청
        - 파라미터가 안오거나 잘못왔을 때
        ```js
        res.status(400).json({
          success: false,
          message: "파라미터 값이 잘못 되었습니다.",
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
## 수정 ⭕
| Method | Endpoint |
|:------:|:--------:|
| PATCH | /labels/:id |

- body
    ```json
    {
        "name?": "<label_name>",
        "description?": "<label_description>",
        "color?": "<label_color>",
    }
    ```
- responses
    - 성공
        ```js
        res.status(200).json({
          success: true,
        })
        ```
    - 잘못된 요청
        - 파라미터가 안오거나 잘못왔을 때
        ```js
        res.status(400).json({
          success: false,
          message: "파라미터 값이 잘못 되었습니다.",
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