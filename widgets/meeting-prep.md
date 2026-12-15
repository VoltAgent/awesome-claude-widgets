# Meeting Prep

Your next meeting, what you need to know for it, and a button to join.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | Google Calendar connector + Claude |
| Suggested size | Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget for my next meeting from Google Calendar.
Show the meeting title, a countdown to the start ("in 24 min"), and the room or "video".
Ask Claude once per meeting to read the event's description and attendee list and write two short notes on what I need to know. Do not show email addresses or phone numbers.
If the event has a video link, show a Join button that opens it.
Skip all day events and events I declined. If nothing is left today, show tomorrow's first meeting with its start time.
```

## Make it yours

- Only prepare meetings with people outside your company.
- Add how many meetings are left today in small type.

## Good to know

- This follows one of the examples in Anthropic's own article on widgets.
- One Claude call per meeting. A day with more than 30 meetings would reach the daily limit.

## Screenshots

None yet. Add yours as `screenshots/meeting-prep-ios.png` or `screenshots/meeting-prep-android.png` and open a pull request.
