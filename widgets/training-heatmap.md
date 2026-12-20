# Training Heatmap

A 22-week calendar of training sessions.

| | |
| --- | --- |
| Category | Sports & Fitness |
| Uses | Nothing |
| Suggested size | Medium |
| Scheduled task | No |
| Tested on | Browser preview only. Phone testing pending. |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Build a medium Home Screen widget called Training Heatmap. Show this week and the preceding 21 weeks. Draw one column per week from left to right and one square per local date, Monday first. Label months above the grid and mark Mon, Thu and Sun along the left.

Use a dark navy background. Empty days are slate, one session is teal and two sessions are mint. Outline today in white and leave future dates blank. At the top show the total number of sessions in the visible weeks.

Use a Today button with the current count. Each tap cycles today from 0 to 1 to 2 and back to 0 for corrections. Save counts by local date, start with no history and only shift columns at the start of a new week.
```

## Make it yours

- Count one workout per day by toggling between zero and one.
- Use a single sport such as boxing.

## Good to know

The header counts sessions. Two sessions on the same date fill one square and add two to the total.

## Screenshots

None yet. Add yours as `screenshots/training-heatmap-ios.png` or `screenshots/training-heatmap-android.png` and open a pull request.
