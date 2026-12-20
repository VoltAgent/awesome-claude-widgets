# Rest Day Counter

Days since you last trained each muscle group.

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
Create a medium Home Screen widget titled “Last trained”. Put today’s date in the top right. Use three equal columns on white for Legs, Back and Chest with thin dividers.

Each column is a button. Show the group in blue, then a large number of calendar days since its most recent log with a small “d”, followed by the date. If there is no log show a dash and “No log”.

Tap a group to record today. Show 0d and a green check beside “Today”. Tap it again on the same day to undo and restore the previous date. Save each group’s dates independently. Recalculate after local midnight using calendar dates, even across daylight saving changes. Show elapsed days only, without recovery scores or training recommendations.
```

## Make it yours

- Track shoulders, arms and legs instead.
- Rename the columns Boxing, Rowing and Strength.

## Good to know

A session yesterday shows 1d even if you logged it late at night. The count measures calendar days since the entry.

## Screenshots

None yet. Add yours as `screenshots/rest-day-counter-ios.png` or `screenshots/rest-day-counter-android.png` and open a pull request.
