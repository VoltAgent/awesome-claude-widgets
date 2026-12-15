# Runtime EOL

How long until the runtime versions you use stop getting support.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: endoflife.date |
| Suggested size | Small or Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that shows when the runtimes I use reach end of life.
Use the public API at endoflife.date, no key needed.
I use Node.js 22, Python 3.11 and PostgreSQL 15.
Show one row for each: the name and version, the end of life date, and the days left.
Color the days left green above 180, yellow from 30 to 180, and red under 30. After the date, show "Ended" in red.
Sort by fewest days left first.
```

## Make it yours

- Use your own versions. endoflife.date covers most languages, databases, frameworks and operating systems.
- Small size: only the one that ends soonest, with the days left in large type.

## Good to know

- These dates change rarely. The widget is useful as a reminder, not as live data.

## Screenshots

None yet. Add yours as `screenshots/runtime-eol-ios.png` or `screenshots/runtime-eol-android.png` and open a pull request.
