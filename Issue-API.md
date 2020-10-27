## 필터 조건에 맞는 이슈 목록 가져오기
- Method: GET 
- Endpoint: /issues

- parameter: 
    - isOpen: boolean
    - author: string
    - assignee: string
    - label: array
    - milestone: array

- responses
    - 성공
        ```js
        res.status(200).json({
          success: true,
          data: [{
              id: <issue_id>,
              userId: <user_id>,
              author: <user_nickname>,
              title: <issue_title>,
              createdAt: <issue_createdAt>,
              isOpen: <issue_isOpen>,
              label: [{
                  name: <label_name>,
                  color: <label_name>,
              }, {...}],
              milestone: [{
                  title: <milestone_title>,
              }, {...}]
              assignee: [{
                  id: <user_id>,
                  profileUrl: <user_profileUrl>,
              }, {...}] 
          }, {
              ...
          }
          ],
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
    