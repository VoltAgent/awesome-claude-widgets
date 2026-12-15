# HN Mentions

The newest Hacker News stories that mention your product.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: hn.algolia.com |
| Suggested size | Medium or Large |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that shows the newest Hacker News stories that mention "VoltAgent".
Use the public HN Search API at hn.algolia.com (search_by_date, stories only), no key needed.
List up to 4 stories, newest first, each with its title, points, comment count and how long ago it was posted.
Tapping a story opens its Hacker News discussion in the browser.
If there are no stories from the last 30 days, show "No mentions this month" and the date of the last one.
```

## Make it yours

- Watch a competitor, a library you maintain, or a topic like "design systems".
- Include comments as well as stories, to catch mentions inside threads.

## Good to know

- Change the search word in the prompt. A common word returns too many unrelated stories, so pick a distinct name.

## Screenshots

None yet. Add yours as `screenshots/hn-mentions-ios.png` or `screenshots/hn-mentions-android.png` and open a pull request.
