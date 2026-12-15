# Team Clocks

The local time of each teammate, and who is in working hours.

| | |
| --- | --- |
| Category | Tools and Reference |
| Uses | Nothing |
| Suggested size | Small or Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that shows the local time of my teammates.
Omer is in Istanbul, Priya is in Bangalore, Sam is in New York and Mia is in San Francisco.
Show one row for each: name, city, local time, and a dot that is green from 09:00 to 18:00 on weekdays there and grey outside those hours.
Show "+1 day" or "-1 day" next to the time when their date is not the same as mine.
At the bottom show the next hour when everyone is inside working hours, or "No overlap today".
Work out the times inside the widget, without a website.
```

## Make it yours

- Small size: only the dots and first names.
- Change the working hours for each person.

## Good to know

- Change the names and cities in the prompt.
- The widget redraws about every 15 to 60 minutes, so the minutes can be behind. Ask it to show the time rounded to the quarter hour if that bothers you.

## Screenshots

None yet. Add yours as `screenshots/team-clocks-ios.png` or `screenshots/team-clocks-android.png` and open a pull request.
