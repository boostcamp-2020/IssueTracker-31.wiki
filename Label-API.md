
## 전체 Label 목록
- Method: GET
- Endpoint: /labels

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
