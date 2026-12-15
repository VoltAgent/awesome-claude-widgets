# Vendor Status

Whether GitHub, Vercel and Cloudflare are up right now.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Websites: githubstatus.com, vercel-status.com, cloudflarestatus.com |
| Suggested size | Small or Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that shows whether the services I depend on are up.
Read the public status JSON of each one, no key needed:
https://www.githubstatus.com/api/v2/status.json
https://www.vercel-status.com/api/v2/status.json
https://www.cloudflarestatus.com/api/v2/status.json
Show one row per service: its name, a colored dot (green for none, yellow for minor, red for major or critical) and the status description.
If everything is fine, show "All systems operational" at the top. If one site cannot be read, show "No data" for that row only.
Show the time of the last check in small type at the bottom.
```

## Make it yours

- Swap in your own stack. Any service whose status page runs on Atlassian Statuspage has the same `/api/v2/status.json` address.
- Small size: one dot per service and no text, red if anything is down.

## Good to know

- The widget refreshes about every 15 to 60 minutes, so it is a glance, not an alert. Widgets cannot send notifications.
- You approve each website the first time the widget reads it.

## Screenshots

None yet. Add yours as `screenshots/vendor-status-ios.png` or `screenshots/vendor-status-android.png` and open a pull request.
