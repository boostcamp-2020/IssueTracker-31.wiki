
## 우선순위란?
- Must: 꼭 해야하고, 가장 먼저 개발할 필수 기능
- Should: 꼭 해야하는 기능
- Could: 기획서에 있지만 필수가 아닌(optional인) 기능
- Would: 추가적으로 시간이 남으면 개발하고 싶은 기능

## 로그인 화면

### FE
- 로그인 화면 컴포넌트 구현 (must)
- nickname(또는 email) / password 입력 검증 (could)
- 자체 로그인 요청 (could)
- 자체 회원가입 라우팅 (could)
- oauth 로그인 요청 (must)
- 토큰 존재 여부 확인 (should)
- 인증 후 이슈 목록 페이지로 이동 (should) 

### BE
- nickname(또는 email) / password 입력 검증 (could)
- 자체 로그인 API (could)
- oatuh 로그인 API (must)
- 토큰 검증 middleware (should) 
- 토큰 검증 API (should) 


## 회원가입 화면 

### FE
- 회원가입 화면 컴포넌트 구현 (could)
- 회원가입 후 이슈 목록 페이지로 이동 (could)

### BE
- 자체 회원가입 API (could)


## 이슈 목록 화면

![image](https://user-images.githubusercontent.com/48546343/97610666-88d47000-1a58-11eb-9532-65655b41af84.png)

### FE
- HeaderComponent 구현 (must) 
- IssueListPage 구현 (must) 
    - SearchBarComponent 구현 (must) 
        - 이슈 검색 (would)
        - 필터 초기화 기능 (should)
        - 검색 창에 필터 적용 상태 표시 (context api 사용) (should)
        - 검색 창의 default 값은 open issue (should)
    - IssueListComponent 구현 (must)
        - default로 오픈 상태의 이슈만 보여주기 (should)
        - 팝업에서 무언가를 클릭하면 해당 조건을 만족하는 이슈만 이슈 목록에 보인다. (should)
        - 이슈 목록에서 하나 이상 체크 박스가 클릭되면 IssueFilterComponent를 변경한다 (should)
            - 체크 박스가 "-" 모양으로 클릭된다.
            - 몇 개의 이슈가 선택되었는지 표시한다.
            - 모든 필터 버튼이 사라지고 "mark as" 버튼이 생성된다.
        - 이슈 목록에서 선택되었던 모든 체크 박스가 해제되면 IssueFilterComponent를 변경한다 (should)
            - 클릭되었던 체크 박스를 해제한다.
            - 몇 개의 이슈가 선택되었는지 표시한 내용이 사라진다.
            - "mark as" 버튼이 사라지고 모든 필터 버튼이 생성된다.
        - IssueFilter에서 체크박스 클릭 시 (should)
            - 클릭된 상태: 모든 이슈의 체크 박스 해제 (should)
            - 클릭안된 상태: 모든 이슈의 체크 박스 클릭 (should)
        - 필터링 결과 보여줄 목록이 없다면  No Results matched 라는 텍스트를 표시한다.
    - IssueFilterComponent 구현 (must)
        - 필터 버튼 클릭 시 PopUpComponent render (should)
        - FilterSelectorComponent 구현
    - IssueComponent 구현 (must) 
        - 클릭 시 상세 화면 페이지로 이동 (should)
        - Open/Close 경과 시간 표시 (would)
    - ButtonComponent 구현 (must) 
        - default 버튼 형태 render (should)
    - LinkButtonComponent 구현 (must)
        - routing (should)
    - PopUpComponent 구현 (must) 
        - 클릭 시 callback 함수 실행 (should)
- 전체 이슈 목록 요청 (must)
- New Issue 버튼 -> 이슈 생성 화면으로 routing (should)
- Labels 버튼 -> 레이블 목록 화면으로 routing (should)
- Milestones 버튼 -> 마일스톤 목록 화면으로 routing (should)
- Labels 버튼에 개수 나타내기 (should)
- Milstones 버튼에 현재 오픈 상태인 개수 나타내기 (should)
- Author PopUp (should)
    - 단일 선택만 가능
- Label PopUp (should)
    - 모든 label 요청 (should)
    - "레이블 없음", 모든 레이블 옵션 선택 가능 
    - 중복 선택 가능
- Milestone PopUp (should)
    - 모든 milestone 요청 (should)
    - "마일스톤 없음" 옵션 선택 가능
    - 중복 선택 가능
- Assignee PopUp (should)
    - 모든 assignee 요청 (should)
    - "담당자 없음" 옵션 선택 가능
    - 단일 선택만 가능
- Mark as PopUp (should)
    - 체크된 issue open 요청 (should)
    - 체크된 issue close 요청 (should)
    - 요청 후 검색창 상태 초기화 (should)
    - 단일 선택만 가능
- 목록 길어지면 페이지네이션 (would)

### BE
- filter된 issue 목록 API (must)
- 전체 Label 목록 API (should)
- 전체 Milestone 목록 API (should)
- 전체 user 목록 API (should)
- 목록 길어지면 페이지네이션 (would)
- 여러 개의 issue 상태 변경 업데이트 API (should)


---

## 이슈 생성 

![](https://i.imgur.com/fPbkqAS.png)


### FE
- CreateIssuePage 구현 (must)
    - 이슈 생성 요청 (should)
    - 입력 취소 (should)
- ProfileWithContentComponent 구현 (must)
    - SpeechBubbleComponent 구현 (should)
        - title 입력부 구현 (should)
        - WritingAreaComponent 구현 (should)
            - 글자 수 카운팅 (should)
            - 글자 미입력 시간 측정 (should)
            - 이미지 업로드 (should)
            - 이미지 저장 요청 (should)
            - 이미지 마크다운 형식으로 변환하여 삽입 (should)
            - cancel 클릭 시 이미지를 업로드 했다면 이미지 삭제 요청
            - 생성 후 이슈 상세 화면으로 이동 (should)
            - 이슈 제목 입력한 경우만 Submit 버튼 활성화 (default 비활성화) (should)
            - issue 등록임을 알 수 있도록 data 전달
- SidebarComponent (must)
    - SidebarItemComponent (must)
        - 헤더(title, 톱니바퀴 이미지) Click시 Popup 
        - 선택한 항목으로 텍스트 영역 교체
- SidebarItem 중 Assignees (should)
    - "assign yourself" 영역 클릭 시 자기 자신 배정
- Assignees Popup (should)
    - 전체 user 목록 요청 (GET /users 요청)
    - 복수 선택 가능
- Labels Popup (should)
    - 전체 labels 요청 (GET /labels 요청)
    - 복수 선택 가능
- Milstones Popup (should)
    - 전체 milestone 목록 요청 (GET /milestones 요청)
    - 선택 시 해당 milestone의 progress 가져오기
    - 단일 선택만 가능
    
### BE
- 이미지 저장 API (should)
    - 이미지 url, image id 응답
- 이미지 삭제 API (should)
    - (이슈 등록을 취소하는 경우, 이미지를 등록했다면) 이미지 id를 받아서 삭제
- 이슈 생성 API (should)
    - 이슈 테이블에 하나의 row 생성
    - 해당 row의 id로 관계 테이블(label, assignees)의 row 생성
    - 파라미터로 image id가 넘어오면 해당 image의 commentId에 생성한 이슈의 id 삽입
- label, assignees, milestone 목록 API (should)
    - 이슈 목록 페이지에서 구현된 API 사용
- milestone 진행률 API (should)
    - 요청된 milestone의 progress 응답

## 이슈 상세 화면

![](https://i.imgur.com/mAWZbab.png)


- 댓글 추가 기능
- 댓글 목록
- 글자 수 카운팅 (2초..)
- 이슈 제목 수정 기능
- 할당된 Assignees, labels, milestone 표시
- 이슈 작성자의 코멘트에만 "Author" 표시
- 이슈 본문/코멘트 수정 (해당 글 작성자만)

### FE
- IssueDetailPage (must)
- IssueDetailHeaderComponent (must)
    - 이슈 제목 수정 
    - 이슈 제목 수정 요청
- SidebarComponent (must)
    - 이슈 생성 page에서 만든 컴포넌트 재활용
    - SidebarItemComponent
        - 이슈 생성 page에서 만든 컴포넌트 재활용
        - 해당 이슈에 설정된 정보 (label, assignee, milestone) 요청
        - assignee 변경 시 기존 리스트랑 변경된 리스트 비교해서 추가된 리스트, 삭제된 리스트 추출
- ProfileWithContentComponent (must)
    - SpeechBubbleComponent
        - CommentComponent (must)
            - 이슈의 작성자의 comment에는 "author" 표시 (should)
            - 작성자가 본인이면 edit 버튼 추가 (should)
                - edit 버튼 클릭 시 writindAreaComponent로 변환 (should)
                - 코멘트 수정 요청 (should)
            - emoticon 기능 (could)
            
        - WritingAreaComponent
            - 이슈 생성 page에서 만든 컴포넌트 재활용 (should)
            - comment임을 알 수 있도록 data 전달 (should)
            - 내용 작성 시 submit(comment) 버튼 활성화 (should)

### BE
- 해당 이슈 페이지 GET 요청  (should)
    - 해당 이슈 정보(title, isOpen, id, user, createdAt, comment개수)
- 코멘트 리스트  (should)
    - 해당 이슈에 해당하는 코멘트 리스트
- 해당 이슈의 label, assignee, milstone API (should)
    - 해당 이슈에 설정된 정보 
- 코멘트 이미지 저장 API (should)
    - (이슈 등록화면과 동일 API사용)
    - 이미지 url 응답
- 이미지 삭제 API (should)
    - (코멘트 등록을 취소하는 경우) 이미지 id를 받아서 삭제
- 코멘트 생성 API (should)
    - 코멘트 테이블에 하나의 row 생성
- 코멘트 수정 API (should)
- 이모티콘 반응 추가 API (could)
- 이모티콘 반응 삭제 API (could)
- label, assignees, milestone 목록 (should)
    - 이슈 목록 페이지에서 구현된 API 사용
- milestone 변경 (should)
- label 변경 (should)
    - 전달받은 파라미터로 추가 query, 삭제 query 1번씩 실행
    - 삭제 list 가 없으면 실행 x
    - 추가 list 가 없으면 실행 x
- assignees 변경 (should)
    - 전달받은 파라미터로 추가 query, 삭제 query 1번씩 실행
    - 삭제 list 가 없으면 실행 x
    - 추가 list 가 없으면 실행 x

## 레이블 목록 화면 (레이블 생성 화면)

![](https://i.imgur.com/vIlYNlK.png)


### FE
- LabelPage (must)
- LabelListComponent (must)
    - 전체 Label 목록 요청 
    - header 부분에 label 갯수 카운팅
    - LabelComponent
        - edit 버튼 클릭 시 labelFormComponent로 전환
        - delete 버튼 클릭 시 삭제 popup창
            - 확인 클릭 시 삭제 요청 후 리스트에서 해당 label 제거
- LabelFormComponent (must)
    - 공통
        - 컬러 새로고침 버튼 : 랜덤 색상 입력
        - 라벨 이름(필수) 입력 시 미리보기의 텍스트가 변경된다.
        - 라벨 이름 입력 시 버튼 활성화
        - cancel 버튼 : LabelFormComponent 영역 사라짐
        - label을 새로 생성하면 label 목록 다시 요청
    - create label
        - 색 기본값 : 랜덤
    - update label
        - 색 기본값 : 기존 값
- TabButtonComponent (must)
    - 클릭 시 탭 컴포넌트 변경
- New label 버튼 (must)
    - 한 번 클릭 시 LabelFromComponent가 나타나고, 다시 클릭하면 사라진다.

### BE
- 전체 label 목록 API (should)
    - 이슈 목록 페이지에서 구현된 API 사용
- label 삭제 API (should)
- label 생성 API (should)
- label 수정 API (should)
    - PATCH 혹은 PUT 사용

## 마일스톤 목록 화면 (마일스톤 생성 화면, 편집 화면)

![](https://i.imgur.com/kTCcRlz.png)
![](https://i.imgur.com/wB8EKE9.png)



- 전체 마일스톤 목록 표시
- 마일스톤 진행률 progress bar 
- 마일스톤 관련 open, close issue 카운팅
- 라우팅(labels, new milestone)
- 마일스톤 생성 (제목/날짜/설명)
- 마일스톤 편집
- 날짜 선택 및 검증


### FE
- MilestonPage (must)
- TabButtonComponent (must)
- MilestonListComponent (must)
    - 전체 milestone detail 목록 요청
    - MilestoneComponent (must)
        - milestone duedate가 없으면 "No due date" 표시
        - milestone 삭제 요청
- UpdateMilestoneComponent (must)
    - MilestoneFormComponent (must)
        - 날짜 입력 태그는 "연도.월.일" 형식
        - 날짜 입력 값 검증 후 유효하지 않으면 빨간색으로 표시
        - cancel 클릭 시 milestoneListComponent로 전환
        - close milestone 요청
        - update milestone 요청
- CreateMilestonePage (must)
    - MilestoneFormComponent
        - create milestone 클릭 시 milestone 생성 요청

### BE
- 전체 milestone detail API (should)
    - GET milestones/detail
    - title, progress, due date, description
    - open issue 개수
    - close issue 개수
- milestone 생성 (should)
- milestone 삭제 (should)
- milestone 수정 (should)
    - PATCH 혹은 PUT 사용
