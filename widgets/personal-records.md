# Personal Records

Your fastest row and run plus your heaviest deadlift.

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
Build a medium Home Screen widget titled “Personal bests”. On white, show a small blue sport icon, the event name, the date achieved and a bold right-aligned result on each of three rows. Use a 2 km row, a 5 km run and a deadlift. Start empty with a dash in each row.

An Add action should let me enter one event and today’s result. If direct entry is unavailable, let me give you the event and result in this chat. For the two timed events accept minutes and seconds with optional tenths. For deadlift accept kilograms. Require a positive value and reject seconds of 60 or more.

Compare times numerically in tenths of a second, with lower times winning. A heavier lift wins. Save the local date and value only for a new best. Keep the earlier date on ties. Store the three records independently.
```

## Make it yours

- Replace the run with a 400 m swim.
- Use pounds for the lift and label the unit.

## Good to know

When you switch an event’s unit or distance, clear its old best first. The three examples in the preview are fictional.

## Screenshots

None yet. Add yours as `screenshots/personal-records-ios.png` or `screenshots/personal-records-android.png` and open a pull request.
