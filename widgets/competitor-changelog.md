# Competitor Changelog

What is new on a changelog page you follow, in two lines.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: the changelog you name + Claude |
| Suggested size | Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that watches the public changelog at https://linear.app/changelog.
Check the page a few times a day. Only when the newest entry changes, ask Claude once to sum it up in two lines of at most 12 words each.
Show the title of the newest entry, its date, the two lines, and "3 days ago" style text.
Add an "Open" button that opens the changelog in the browser.
If the page cannot be read, keep the last summary and show "Offline" in small type.
```

## Make it yours

- Follow a release notes page of a tool your team depends on, or the changelog of a library.
- Large size: the three newest entries, one line each.

## Good to know

- Change the address in the prompt. You approve the website the first time the widget reads it.
- Claude is asked only when something new appears, so most days cost no calls.
- You are responsible for following the terms of the site you point it at, including limits on automated access.
- Pages that need a login or build their content after loading may come back empty.

## Screenshots

None yet. Add yours as `screenshots/competitor-changelog-ios.png` or `screenshots/competitor-changelog-android.png` and open a pull request.
