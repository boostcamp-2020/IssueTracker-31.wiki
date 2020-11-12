## DB Schema

- user: id, email, nickname, password, profileUrl, githubId
- issue: id, (fk)userId, (fk)milestoneId title, createdAt, updatedAt, closedAt, isOpen
- comment: id, (fk)issueId, content, (fk)userId, createdAt, updatedAt, isIssueContent
- label: id, name, description, color
- milestone: id, title, dueDate, description, isOpen
- issue_label: (fk)issueId, (fk)labelId
- issue_assignee: (fk)issueId, (fk)userId
- comment_emoticon: id, emoticon, (fk)commentId, (fk) userId


[크게보기](https://user-images.githubusercontent.com/48546343/98885979-6a4d8a80-24d6-11eb-9222-a9ed15ae522c.png)


![image](https://user-images.githubusercontent.com/48546343/98885979-6a4d8a80-24d6-11eb-9222-a9ed15ae522c.png)
