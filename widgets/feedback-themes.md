# Feedback Themes

The three things customers talked about most in your feedback channel today.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | Slack connector + scheduled task |
| Suggested size | Medium or Large |
| Scheduled task | Yes, weekdays at 12:00 and 17:00 |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that sums up customer feedback from the Slack channel #feedback, and a scheduled task that refreshes it every weekday at 12:00 and 17:00.
The task reads today's messages in that channel and finds the three most repeated themes.
The widget shows each theme as one line of at most 8 words, with the number of messages behind it.
Do not show names, email addresses or company names from the messages.
Show how many messages were read and when. If there are fewer than 3 messages today, show "Quiet day" and the count.
```

## Make it yours

- Point it at a support, bug report or sales channel.
- Ask for one extra line: the single most urgent message, in 10 words.

## Good to know

- Change the channel name in the prompt. Each run of the task counts toward your plan's usage.
- The task keeps running after you remove the widget. Delete it under Scheduled when you stop using it.
- The summary leaves out who said what on purpose. A Home Screen can be seen by anyone near your phone.

## Screenshots

None yet. Add yours as `screenshots/feedback-themes-ios.png` or `screenshots/feedback-themes-android.png` and open a pull request.
