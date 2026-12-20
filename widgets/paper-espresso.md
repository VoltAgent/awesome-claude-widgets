# Paper Espresso

One arXiv paper in three sentences each morning.

| | |
| --- | --- |
| Category | Daily Picks from Claude |
| Uses | Claude and arxiv.org |
| Suggested size | Medium |
| Scheduled task | Yes, daily at 8 AM |
| Tested on | Browser preview only. Phone testing pending. |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget called Paper Espresso. Schedule a daily pick for 8 AM local time. Choose one machine learning paper on arXiv, including classics. Avoid papers you picked in the last 30 days.

Read its arXiv abstract. Verify the title, first author, original submission year and identifier on that page. Write three short sentences in plain English covering the idea, the method and one reported finding. Keep the whole summary under 135 characters if possible. Use a number only if the abstract gives its context.

Use a white background with a black serif title and dark system text. Use blue for the header and the arXiv link. Put Paper Espresso at the top left and an arXiv button at the right that opens the paper’s abstract. Use the paper’s own short name for a long title. Put the author, year and arXiv ID along the bottom.

Keep the same pick all day. If verification fails, keep the previous paper with its pick date or show “No paper yet” on the first run.
```

## Make it yours

- Focus on computer vision or robotics.
- Choose only papers submitted in the last week.

## Good to know

The summary covers the abstract. Open the paper for the experiment details. The sample uses [Attention Is All You Need](https://arxiv.org/abs/1706.03762).

## Screenshots

None yet. Add yours as `screenshots/paper-espresso-ios.png` or `screenshots/paper-espresso-android.png` and open a pull request.
