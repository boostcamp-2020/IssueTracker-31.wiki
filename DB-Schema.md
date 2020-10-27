## DB Schema
![](https://i.imgur.com/eQylz0P.png)
- user: id, email, nickname, password, profileImage, githubId
- issue: id, (fk)author, title, createdAt, updatedAt, isOpen 
- comment: id, (fk)issueId, content, (fk)author, createdAt, updatedAt, isIssueContent
- label: id, name, description, color
- milestone: id, title, dueDate, description, isOpen
- imageUrl: url, (fk)commentId
- issue_label: (fk)issueId, (fk)labelId
- issue_milestone: (fk)issueId, (fk)milestoneId
- issue_assignee: (fk)issueId, (fk)userId
- comment_emoticon: emoticon, (fk)commentId, (fk) userId