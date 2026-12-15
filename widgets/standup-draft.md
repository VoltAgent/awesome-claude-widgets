# Standup Draft

Three lines for your standup, written from what you did yesterday.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | Linear connector + scheduled task |
| Suggested size | Medium |
| Scheduled task | Yes, weekdays at 8:30 |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that shows my standup draft, and a scheduled task that writes it every weekday at 8:30.
The task reads the Linear issues assigned to me that changed status or got a comment from me since the last working day.
It turns them into three short lines: "Yesterday", "Today" and "Blocked". Use issue IDs, keep each line under 15 words, and write "Nothing" for Blocked when no issue is blocked.
The widget shows the three lines with their labels and the date the draft was written in small type.
On Saturday and Sunday it keeps Friday's draft.
```

## Make it yours

- Add GitHub to the same task: pull requests you opened, merged or reviewed since the last working day. A scheduled task can combine more than one connected app.
- Ask for the draft in your team's language.

## Good to know

- Each run of the task counts toward your plan's usage.
- The task keeps running after you remove the widget. Delete it under Scheduled when you stop using it.

## Screenshots

None yet. Add yours as `screenshots/standup-draft-ios.png` or `screenshots/standup-draft-android.png` and open a pull request.
