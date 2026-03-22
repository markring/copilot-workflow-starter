---
description: 'Show my current work status across issues and PRs'
agent: 'agent'
tools: ['*']
---

Give me a quick status report by running these commands in the terminal:

1. gh issue list --assignee @me --label "status:in-progress" --json number,title
2. gh issue list --assignee @me --label "status:in-review" --json number,title
3. gh pr list --author @me --json number,title,reviewDecision
4. gh pr list --search "review-requested:@me" --json number,title,author
5. gh issue list --assignee @me --label "status:todo" --json number,title,labels

Summarize the results as a concise standup report.
Only show sections that have items.
