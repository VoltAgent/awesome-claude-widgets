# Repo Race

Two GitHub repositories compared by net stars gained.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: api.github.com |
| Suggested size | Medium |
| Scheduled task | No |
| Tested on | Browser preview only. Phone testing pending. |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget called Repo Race for vercel/next.js and withastro/astro. Use the public GitHub repository endpoint for each project. Read stargazers_count without a key.

Each day keep the latest successful pair of counts with its local date. Compare the most recent pair with the one seven calendar days earlier. While building history, use the earliest pair within that window. With just one pair, show “Baseline saved” and the two totals.

Title the chart “Net stars” and print the actual date range. Plot each repo’s change since the shared baseline on one scale. Use blue and raspberry pink lines, short names and signed changes next to their endpoints. Separate labels if they overlap. Include declines and leave gaps for missing days. If either request fails, keep the last complete pair and show its date.
```

## Make it yours

- Compare your project with another library in the same category.
- Switch to a month of observations.

## Good to know

The first reading starts the comparison. Seven full days need eight dated readings. Changing the repository pair starts a new history.

## Screenshots

None yet. Add yours as `screenshots/repo-race-ios.png` or `screenshots/repo-race-android.png` and open a pull request.
