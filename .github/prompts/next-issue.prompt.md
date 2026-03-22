---
description: 'Pick up the next priority issue and start working on it'
agent: 'agent'
tools: ['*']
---

Find the highest priority issue assigned to me that is ready for work.

Run this command in the terminal to find the next issue:

gh issue list --assignee @me --label "status:todo" --json number,title,body,labels --jq '.[0]'

If no issues are assigned to me, check for unassigned todo issues:

gh issue list --label "status:todo" --no-assignee --json number,title,body,labels --jq '.[0]'

Once you have an issue:

1. Display the issue number, title, and full body so I can confirm
2. Ask me if I want to proceed with this issue
3. If confirmed, run these commands:
   - gh issue edit ISSUE_NUMBER --add-label "status:in-progress" --remove-label "status:todo"
   - gh issue develop ISSUE_NUMBER --checkout
4. Read the acceptance criteria from the issue body
5. Search the codebase for related files and existing patterns
6. Begin implementing, working through the acceptance criteria one by one
7. After completing each item, tell me what was done
