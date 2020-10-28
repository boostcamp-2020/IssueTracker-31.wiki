## DB Schema

- user: id, email, nickname, password, profileUrl, githubId
- issue: id, (fk)userId, (fk)milestoneId title, createdAt, updatedAt, closedAt, isOpen
- comment: id, (fk)issueId, content, (fk)userId, createdAt, updatedAt, isIssueContent
- label: id, name, description, color
- milestone: id, title, dueDate, description, isOpen
- commentImageUrl: id, url, (fk)commentId
- issue_label: (fk)issueId, (fk)labelId
- issue_assignee: (fk)issueId, (fk)userId
- comment_emoticon: id, emoticon, (fk)commentId, (fk) userId


[크게보기](https://user-images.githubusercontent.com/48546343/97379110-5bc47800-1907-11eb-869e-af8a16737660.png)

![image](https://user-images.githubusercontent.com/48546343/97379110-5bc47800-1907-11eb-869e-af8a16737660.png)
