# Today's Visitors

Visitors and sign ups today from PostHog, against the same time yesterday.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | PostHog connector |
| Suggested size | Small or Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget with today's numbers from my PostHog project.
Show two numbers side by side: unique visitors today and sign ups today, where a sign up is the event "user_signed_up".
Under each show the change against the same hours yesterday as a percentage, green when up and red when down.
Under them draw a small bar for each hour of today so far.
Show the time of the last update in small type. If PostHog cannot be read, keep the last numbers and show "Offline".
```

## Make it yours

- Use your own event name for sign ups, purchases or any other key action.
- Add the top referrer of the day in one line.
- Small size: only sign ups today in large type.

## Good to know

- Change the event name in the prompt. If you have more than one project, name it.
- Tap Allow the first time the widget asks to use PostHog. If the widget says "Can't use PostHog", widgets cannot use that connector yet. Tell us in an issue.
- Numbers are up to an hour old, because widgets refresh about every 15 to 60 minutes.

## Screenshots

None yet. Add yours as `screenshots/posthog-visitors-ios.png` or `screenshots/posthog-visitors-android.png` and open a pull request.
