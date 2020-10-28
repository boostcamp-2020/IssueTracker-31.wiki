- [이미지 url 생성](#이미지-url-생성)
- [이미지 url 삭제](#이미지-url-삭제)

## 이미지 url 생성
| Method | Endpoint |
|:------:|:--------:|
| POST  | /comment-image-urls |

- image format
```
jpeg|png|jpg
```

- responses
    - 성공
        ```js
        res.status(200).json({
          success: true,
          data: {
              id: <commentImageUrl_id>,
              url: <commentImageUrl_url>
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




## 이미지 url 삭제
| Method | Endpoint |
|:------:|:--------:|
| DELTE  | /comment-image-urls/:id |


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