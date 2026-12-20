# Supplement Tracker

A daily checklist with the time you logged each item.

| | |
| --- | --- |
| Category | Sports & Fitness |
| Uses | Nothing |
| Suggested size | Medium |
| Scheduled task | No |
| Tested on | Browser preview only. Phone testing pending. |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget titled “Supplements” for a manual daily log. Use Creatine, D3 + K2 and Beta-alanine as editable example names. Start with every item unchecked. Blend ice white on the left into mint at the top right and pale blue at the bottom. Use a dark ink heading with a count such as “2 of 3 logged”. Use deep teal checks, subtle inset dividers and slightly heavier text for unchecked items.

Give each item a full-width button with a check circle and the item’s name. Tapping an empty row checks it and replaces “Log” with the current local time in 24-hour format. Tapping a checked row undoes that entry and clears the timestamp. Count each item at most once per date.

Keep logs locally by date. On the first refresh after local midnight, show the new day’s entries. Do not suggest products, amounts, schedules or catch-up doses.
```

## Make it yours

- Replace the sample names with items you already track.
- Show just the checkmarks to keep times private.

## Good to know

A timestamp records when you tapped. The sample list and times are illustrative.

## Screenshots

None yet. Add yours as `screenshots/supplement-tracker-ios.png` or `screenshots/supplement-tracker-android.png` and open a pull request.
