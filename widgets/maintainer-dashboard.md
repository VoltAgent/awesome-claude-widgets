# Maintainer Dashboard

Open issues, open pull requests, latest release and stars for one public repo.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: api.github.com (public, no key) |
| Suggested size | Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget for the public GitHub repo VoltAgent/voltagent.
Use the public GitHub API without a key.
Show four numbers in a 2 by 2 grid: open issues, open pull requests, stars, and days since the latest release.
Count issues and pull requests separately, because the repo's open_issues_count includes both.
Under the grid show the latest release tag and its date.
If the API cannot be reached, keep the last numbers and show "Offline" in small type.
```

## Make it yours

- Add the number of issues with no label, so you see what still needs triage.
- Large size: list the 3 newest open issues under the numbers. Tapping one opens it in the browser.

## Good to know

- Change the repo name in the prompt before you send it.
- Without a key the GitHub API allows a small number of requests an hour. This widget makes a few on each refresh, which fits.

## Screenshots

None yet. Add yours as `screenshots/maintainer-dashboard-ios.png` or `screenshots/maintainer-dashboard-android.png` and open a pull request.
