# KPI Tile

One number that matters, with its change from last week.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | Google Drive connector (Google Sheets) |
| Suggested size | Small |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a small Home Screen widget that shows one number from my Google Sheet named "Metrics".
The sheet has a row per week: column A is the week's start date and column B is weekly active users.
Show the label "Weekly active users", the newest value in large type, and the change from the week before as a percentage, green when up and red when down.
Under it draw a small line of the last 8 weeks.
If the newest row is older than 10 days, show "Stale data" in small type.
```

## Make it yours

- Medium size: three tiles side by side from columns B, C and D.
- Add a target and show how far the number is from it.

## Good to know

- Change the sheet name, the columns and the label in the prompt.
- Most finance connectors do not work in widgets. A spreadsheet you keep up to date is the dependable way to show revenue.

## Screenshots

None yet. Add yours as `screenshots/kpi-tile-ios.png` or `screenshots/kpi-tile-android.png` and open a pull request.
