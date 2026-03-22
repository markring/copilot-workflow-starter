---
description: 'Start working on a specific issue by number'
agent: 'agent'
tools: ['*']
---

Start working on issue #${input:issueNumber:Issue number}.

1. Run in terminal: gh issue view ${input:issueNumber} --json number,title,body,comments
2. Display the issue title, description, acceptance criteria, and any comments
3. Run: gh issue edit ${input:issueNumber} --add-label "status:in-progress" --remove-label "status:todo"
4. Run: gh issue develop ${input:issueNumber} --checkout
5. Read the acceptance criteria from the issue body
6. Search the codebase for related files and existing patterns
7. If there are comments with prior decisions or context, factor those into your approach
8. Begin implementing, working through the acceptance criteria one by one
9. After completing each item, tell me what was done
