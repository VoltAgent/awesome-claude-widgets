# App Store Rating

The rating and review count of an iOS app, and how they changed.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: itunes.apple.com |
| Suggested size | Small or Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a small Home Screen widget that shows the App Store rating of the app with ID 6473753684 in the US store.
Use Apple's public lookup API at itunes.apple.com/lookup, no key needed.
Show the app name, the average rating to one decimal with a star, and the number of ratings.
Remember yesterday's numbers and show how many ratings were added since then.
```

## Make it yours

- Medium size: add the current version number and the date it was released.
- Add the newest review from Apple's public customer reviews feed, cut to 2 lines.
- Change `us` to your main country. Ratings are counted per country.

## Good to know

- The app ID is the number after `id` in the app's App Store link. The one in the prompt is the Claude app, as an example.

## Screenshots

None yet. Add yours as `screenshots/app-store-rating-ios.png` or `screenshots/app-store-rating-android.png` and open a pull request.
