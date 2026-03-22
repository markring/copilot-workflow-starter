---
description: 'Wrap up current issue: add notes, create PR, update labels'
agent: 'agent'
tools: ['*']
---

Wrap up the current issue and prepare it for review.

1. Run in terminal: git branch --show-current
2. Extract the issue number from the branch name
3. Run: gh issue view ISSUE_NUMBER --json title,body
4. Review what changed: git diff main...HEAD --stat
5. Add an implementation summary comment:
   gh issue comment ISSUE_NUMBER --body "SUMMARY_OF_CHANGES"
6. Create a pull request using conventional commit format:
   gh pr create --title "TYPE(SCOPE): DESCRIPTION (#ISSUE_NUMBER)" --body "Fixes #ISSUE_NUMBER"
   Include a summary of changes and test plan in the PR body
7. Update the issue label:
   gh issue edit ISSUE_NUMBER --add-label "status:in-review" --remove-label "status:in-progress"
8. Display the PR URL
