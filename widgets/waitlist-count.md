# Waitlist Count

How many people signed up, and how many of them today.

| | |
| --- | --- |
| Category | Work and Inbox |
| Uses | Google Drive connector (Google Sheets) |
| Suggested size | Small |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a small Home Screen widget that counts the sign ups in my Google Sheet named "Waitlist".
Each row after the header is one sign up, and column A holds the date it was added.
Show the total number of rows in large type with "on the waitlist" under it, and "+12 today" style text for rows added today.
Never show the contents of the rows, only the counts.
If the sheet cannot be read, keep the last numbers and show "Offline" in small type.
```

## Make it yours

- Medium size: add a bar for each of the last 7 days.
- Count orders, newsletter subscribers or form answers the same way.

## Good to know

- Change the sheet name and the date column in the prompt.
- The widget only shows counts, so email addresses in the sheet stay off your Home Screen.

## Screenshots

None yet. Add yours as `screenshots/waitlist-count-ios.png` or `screenshots/waitlist-count-android.png` and open a pull request.
