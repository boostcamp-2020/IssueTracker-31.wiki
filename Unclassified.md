## DB 

### 추가할 내용
- createdAt: create시 현재 시간으로 
- updatedAt: update시 현재 시간으로 (ON UPDATE)

### user
- nickname: github login 시, 이미 존재하는 nickname이라면 뒤에 "#Github"을 붙여서 nickname으로 저장
    - Github 로그인 완료 시에 중복되는 닉네임이라는 알림을 준다.

### comment_emoticon
- pk는 모든 컬럼을 조합해야 한다.

## 논의 할 사항
- util.js 라는 파일에서 함수를 모듈화 할 것인지 아니면 유틸 함수들을 util directory에 각각 파일로 생성할 것인지 논의해보면 좋을 것 같습니다.
    - 1. 파일 단위로 나눠서 index.js에서 import, export. 사용 시 util 디렉토리를 import해서 사용, 비슷한 것들이 모이면 file 따로 분리하고 아니면 common.js에 추가
    - constant.js : response message, status code 객체 보관
    - model/query : sql문 모아두는 디렉토리. 테이블별로 파일 생성
