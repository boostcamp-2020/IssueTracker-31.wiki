## DB 

### 추가할 내용
- createdAt: create시 현재 시간으로 
- updatedAt: update시 현재 시간으로 (ON UPDATE)

### user
- nickname: github login 시, 이미 존재하는 nickname이라면 뒤에 "#Github"을 붙여서 nickname으로 저장
    - Github 로그인 완료 시에 중복되는 닉네임이라는 알림을 준다.

### comment_emoticon
- pk는 모든 컬럼을 조합해야 한다.


