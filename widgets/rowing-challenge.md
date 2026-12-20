# Rowing Challenge

A rowing target split and distance logged in intervals.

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
Make me a medium Home Screen widget called Rowing Challenge. Use four 500 m intervals as a sample daily goal. Show my editable target split of 2:05 per 500 m in the header and the total distance logged out of 2,000 m in large type. Label the split “Target” so it is clear this is a goal.

Use a smooth gradient from midnight navy on the left to cobalt blue with a soft cyan highlight at the lower right. Keep the distance white and the secondary text ice blue. Draw four thin rounded segments, bright aqua for completed intervals and translucent white for the rest. Use a white add button with navy text. Start at zero. A “+ 500 m” button logs one interval. Show “Undo” when there is a log. After four intervals replace the add button with “Complete”. Undo must reopen the last segment.

Store each local day separately. Calculate distance from the interval count. Never infer distance from elapsed time.
```

## Make it yours

- Replace the sample goal and split with your own.
- Try six 250 m intervals and adjust the total and button together.

## Good to know

The split is a reference value. Only intervals you log count toward the distance.

## Screenshots

None yet. Add yours as `screenshots/rowing-challenge-ios.png` or `screenshots/rowing-challenge-android.png` and open a pull request.
