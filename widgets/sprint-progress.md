# Sprint Progress

How far the current Linear cycle is, and how many days are left.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | Linear connector |
| Suggested size | Small or Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that shows the progress of my team's current Linear cycle.
Show the cycle name, a progress bar of done issues out of all issues ("14 of 23 done"), and the days left in the cycle.
Under it show three counts: In Progress, In Review and Todo.
If the share of done issues is behind the share of days gone by more than 15 points, show "Behind" in red. Otherwise show "On track" in green.
If there is no active cycle, show "No active cycle" and the start date of the next one.
```

## Make it yours

- Name the team in the prompt if you are in more than one.
- Count estimate points instead of issues.
- Use the Atlassian connector and a Jira sprint instead of Linear.

## Good to know

- Tap Allow the first time the widget asks to use Linear.

## Screenshots

None yet. Add yours as `screenshots/sprint-progress-ios.png` or `screenshots/sprint-progress-android.png` and open a pull request.
