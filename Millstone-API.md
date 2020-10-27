

## 전체 Milestone 목록
- Method: GET
- Endpoint: /milestones

- parameter

- responses
    - 성공
        ```js
        res.status(200).json({
          success: true,
          data: [{
              id: <milestone_id>,
              title: <milestone_title>,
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

