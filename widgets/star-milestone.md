# Star Milestone

How many stars a public repo still needs to reach your next goal.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: api.github.com (public, no key) |
| Suggested size | Small |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a small Home Screen widget that tracks the GitHub stars of the public repo VoltAgent/voltagent toward a goal of 10,000 stars.
Use the public GitHub API without a key.
Show a ring that fills toward the goal, the star count in the middle, and "412 to 10K" style text under it.
Remember the count from the last 7 days and show the average stars gained per day.
When the goal is reached, show "Goal reached" and move the goal to the next round number.
```

## Make it yours

- Add an estimated date for the goal, based on the 7 day average.
- Use npm downloads or newsletter sign ups in a spreadsheet instead of stars.

## Good to know

- Change the repo name and the goal in the prompt.
- The daily history is kept on the phone. It starts empty and does not move to a second device.

## Screenshots

None yet. Add yours as `screenshots/star-milestone-ios.png` or `screenshots/star-milestone-android.png` and open a pull request.
