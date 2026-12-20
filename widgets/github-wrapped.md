# GitHub Wrapped

Your GitHub contributions by day, with a weekly breakdown.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | GitHub connector |
| Suggested size | Medium |
| Scheduled task | No |
| Tested on | Browser preview only. Phone testing pending. |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget called GitHub Wrapped. Use my connected GitHub account. Show the current Monday through Sunday in my local time, with the date range at the top right.

Count my distinct authored commits, pull requests I opened and reviews I submitted. Group by the date of each action. Count a commit SHA only once. Exclude comments and show no repository names or private text.

On graphite, put the total in large white type above “contributions”. Draw seven mint bars on the right with weekday initials below. Keep future days empty. Along the bottom, show the three counts that add up to the total.

Show “No activity yet” for a confirmed empty week. If the connector cannot read the full week, show “Activity unavailable” instead of guessing.
```

## Make it yours

- Use the last complete week for a Monday recap.
- Limit the counts to one repository.

## Good to know

This count covers three kinds of work. GitHub’s profile chart can include other activity.

## Screenshots

None yet. Add yours as `screenshots/github-wrapped-ios.png` or `screenshots/github-wrapped-android.png` and open a pull request.
