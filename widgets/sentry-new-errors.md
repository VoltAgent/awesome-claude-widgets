# New Errors

The new errors in your Sentry project from the last 24 hours.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | Sentry connector |
| Suggested size | Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that shows new errors from my Sentry project "web-app".
List up to 4 unresolved issues first seen in the last 24 hours in the production environment, most events first.
Show each with its title cut to one line, the number of events and the number of users affected.
At the top show the count of new issues today, in red when it is above 5.
Do not show stack traces, user emails or request data.
If there are no new issues, show "No new errors" in green with the time of the last check.
```

## Make it yours

- Show only issues assigned to you or to your team.
- Small size: only the count of new issues, colored by how many there are.

## Good to know

- Change the project name and the environment in the prompt.
- Tap Allow the first time the widget asks to use Sentry. If the widget says "Can't use Sentry", widgets cannot use that connector yet. Tell us in an issue.
- The widget refreshes about every 15 to 60 minutes and cannot notify you. Keep your real alerts in Sentry.

## Screenshots

None yet. Add yours as `screenshots/sentry-new-errors-ios.png` or `screenshots/sentry-new-errors-android.png` and open a pull request.
