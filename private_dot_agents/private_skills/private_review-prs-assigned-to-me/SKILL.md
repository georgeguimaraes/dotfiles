---
name: review-prs-assigned-to-me
description: Review open pull requests assigned for my review or a named PR. Present findings and proposed reviews before publishing.
---

# Review requested pull requests

Review only the named PR when George specifies one. Otherwise, review every open PR in the current repository that requests his individual review. Use assignees only on request. Do not search the entire organization.

## Find the requested reviews

Read every page. Verify that the request succeeded before interpreting an empty list.

```bash
gh api --paginate 'repos/{owner}/{repo}/pulls?state=open&per_page=100' \
  --jq '.[] | select(any(.requested_reviewers[]?; .login == "georgeguimaraes")) | {number, title, author: .user.login, base: .base.ref}'
```

For assignee scope, use `.assignees` instead of `.requested_reviewers`.

## Review each PR

Set `n` to the PR number. Read the description, the diff and the full discussion, including automated comments.

```bash
gh pr view "$n" --json title,body,author,baseRefName,headRefOid,state,additions,deletions,changedFiles,labels
gh pr diff "$n"
gh api --paginate "repos/{owner}/{repo}/pulls/$n/reviews?per_page=100" --jq '.[] | {author: .user.login, state, body}'
gh api --paginate "repos/{owner}/{repo}/pulls/$n/comments?per_page=100" --jq '.[] | {author: .user.login, path, line: (.line // .original_line), body}'
gh api --paginate "repos/{owner}/{repo}/issues/$n/comments?per_page=100" --jq '.[] | {author: .user.login, body}'
```

- Identify stacked PRs. Compare each branch with its own base. Read surrounding code at the reviewed commit.
- Check claims about unchanged behavior against defaults, return values, error paths and gates. Examine deployments, CI, migrations and authorization carefully.
- Trace every affected caller. Check boundary inputs, ordering, workflow conditions, unset shell variables, performance and relevant tests.
- Demonstrate each defect with a concrete failure scenario. Omit issues another reviewer already identified. Follow the personal code review rules in `AGENTS.md`.

## Present before publishing

Summarize each PR in one line. List material findings by severity with exact locations, impact and a fix. Include noteworthy praise. Recommend approval, approval with a non-blocking note or requested changes. Explain blockers and show the exact proposed review.

Stop after the report for a report-only request. Otherwise, obtain authorization for the specific findings before posting comments, approvals or change requests. Honor existing authorization for those findings. Check for new comments and changes to the reviewed commit first.

Use `gh pr review` with the authorized verdict and body. Include approved non-blocking notes with the approval. Use the review API for inline comments when a line anchor helps.
