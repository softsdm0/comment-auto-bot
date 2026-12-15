# Issue Auto-Comment Bot

This script implements the auto-comment logic. The GitHub Actions workflow that
runs it lives in `.github/workflows/issue-auto-comment.yml`.

Label logic:

| Labels on the issue | Comment posted |
| --- | --- |
| `bug` | Thank you. We will fix it |
| `feature` | Thank you, we will consider to include this feature. |
| none of the above | Thank you for your contribution! |