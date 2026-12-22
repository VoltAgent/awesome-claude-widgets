<div align="center">

<h1><img src="previews/cover.png" width="100%" alt="Awesome Claude Widgets by VoltAgent for iOS and Android"></h1>

<strong>Copy-paste prompts for Claude Home Screen widgets on iPhone and Android.
<br />
Work dashboards, live data, trackers and daily picks, for developers, designers, founders and product managers. Every entry is a prompt you can paste into Claude.</strong>

<br />
<br />

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Widgets](https://img.shields.io/badge/Widgets-60-blue?style=flat-square)
![Last Update](https://img.shields.io/github/last-commit/VoltAgent/awesome-claude-widgets?label=Last%20update&style=flat-square)
[![Discord](https://img.shields.io/discord/1361559153780195478.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://s.voltagent.dev/discord)

</div>

## What are Claude widgets?

Since December 2026 you can ask Claude, in a chat on your phone, to build a personal widget for your Home Screen. A widget can keep your own data (a water count, a streak), read one connected app (Calendar, Gmail, Linear, Notion, GitHub), read a public website, or ask Claude for something new, even while the Claude app is closed.

Widgets cannot be shared or exported. A link to one opens only for its owner. **The only thing you can share is the prompt that made it.** That is what this list collects.

Official announcement: [Home Screen widgets from Claude](https://claude.com/changelog/home-screen-widgets-from-claude)

## Quick start

1. Copy the example prompt below or pick a widget from the [list](#widgets) and copy its prompt.
2. Paste it into a new chat in the Claude app on your phone. The newest Opus or Sonnet model gives the best results.
3. Tap **Allow** when the widget asks to use a connector, your location, Claude or a website.
4. Open the Claude app once, then add the widget: touch and hold the Home Screen, tap **Edit**, **Add Widget**, **Claude**, swipe to Widgets in the size you want, tap **Add Widget**, then **Choose** and pick yours.
5. To change it later, ask Claude in the same chat, or open the widget in Artifacts.

You can also start from Claude's own templates in **Settings > Widgets**.

### Example prompt for Daily Fact

Paste this prompt into Claude to get a new space fact each day. Swap “space” for any topic you like.

```text
Make me a medium Home Screen widget
with one surprising fact a day
about space.

Keep it to two sentences.
Only use well established facts,
no speculation.

Show a small topic label and
the date.
```

<p align="center">
  <a href="previews/daily-fact.png"><img src="previews/daily-fact.png" width="396" alt="Daily Fact showing that Venus takes 225 Earth days to orbit the Sun and 243 days to rotate once"></a><br>
  <em>Illustrative preview of <a href="widgets/daily-fact.md">Daily Fact</a></em>
</p>

## Requirements

| | iPhone and iPad | Android |
| --- | --- | --- |
| System | iOS or iPadOS 26.4 or later (extra large size needs iOS 27) | Android 12 or later, Android System WebView 140 or later |
| Plan | Pro, Max or Ultra (beta) | Pro, Max or Ultra (beta) |
| Location | Yes, rounded to about 1 km by default | No, name your city in the prompt |

Widgets cannot be made in incognito chats.

## Widgets

### Browse by role

Not sure where to start? Pick the row closest to your day.

| If you are a | Start with |
| --- | --- |
| Developer | [Vendor Status](widgets/vendor-status.md), [GitHub Review Queue](widgets/github-review-queue.md), [Maintainer Dashboard](widgets/maintainer-dashboard.md), [npm Downloads](widgets/npm-downloads.md), [Runtime EOL](widgets/runtime-eol.md), [Hacker News Top 5](widgets/hacker-news-top.md), [Standup Draft](widgets/standup-draft.md), [New Errors](widgets/sentry-new-errors.md), [GitHub Wrapped](widgets/github-wrapped.md), [Paper Espresso](widgets/paper-espresso.md) |
| Designer | [Palette of the Day](widgets/palette-of-the-day.md), [Contrast Checker](widgets/contrast-checker.md), [Golden Hour](widgets/golden-hour.md), [UX Law of the Day](widgets/ux-law-of-the-day.md), [Type Scale Card](widgets/type-scale-card.md), [Figma Comments](widgets/figma-comments.md) |
| Founder or vibe coder | [Launch Countdown](widgets/launch-countdown.md), [Star Milestone](widgets/star-milestone.md), [HN Mentions](widgets/hn-mentions.md), [App Store Rating](widgets/app-store-rating.md), [Habit Streak](widgets/habit-streak.md), [Waitlist Count](widgets/waitlist-count.md), [Ship Streak](widgets/ship-streak.md), [Competitor Changelog](widgets/competitor-changelog.md), [Today's Visitors](widgets/posthog-visitors.md), [Repo Race](widgets/repo-race.md) |
| Product manager | [Sprint Progress](widgets/sprint-progress.md), [Next Meeting](widgets/next-meeting.md), [My Linear Issues](widgets/linear-my-issues.md), [Notion Today](widgets/notion-today.md), [Team Clocks](widgets/team-clocks.md), [Inbox Triage](widgets/inbox-triage.md), [Meeting Prep](widgets/meeting-prep.md), [Feedback Themes](widgets/feedback-themes.md), [KPI Tile](widgets/kpi-tile.md), [Waiting On](widgets/waiting-on.md) |
| Athlete | [Boxing Combo of the Day](widgets/boxing-combo-of-the-day.md), [Rowing Challenge](widgets/rowing-challenge.md), [Personal Records](widgets/personal-records.md), [Supplement Tracker](widgets/supplement-tracker.md), [Training Heatmap](widgets/training-heatmap.md), [Rest Day Counter](widgets/rest-day-counter.md) |
| Anyone | [Morning Briefing](widgets/morning-briefing.md), [Weather Now](widgets/weather-now.md), [Water Tracker](widgets/water-tracker.md), [Days Until](widgets/days-until.md), [Life in Weeks](widgets/life-in-weeks.md), [Word of the Day](widgets/word-of-the-day.md), [Digital Pet](widgets/digital-pet.md), [Pixel Plant](widgets/pixel-plant.md) |

### Browse by category

[View all 60 previews](previews/gallery.png) or select a widget name for its prompt. These illustrations use sample data. Select any image to enlarge it.

<table>
  <thead>
    <tr>
      <th width="34%" align="center">Widget</th>
      <th width="39%" align="left">What it shows</th>
      <th width="27%" align="left">Uses</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3" align="left">
        <a name="work-and-inbox"></a><strong>Work and Inbox</strong><br>
        One connected app per widget. Tap Allow the first time.
      </td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/next-meeting.png"><img src="previews/next-meeting.png" width="108" alt="Launch review at 10 AM, starting in 24 minutes"></a><br>
        <strong><a href="widgets/next-meeting.md">Next Meeting</a></strong>
        <br><br>
      </td>
      <td>Your next event with a countdown</td>
      <td>Google Calendar connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/inbox-triage.png"><img src="previews/inbox-triage.png" width="228" alt="Seven unread emails with a short request from each of three senders"></a><br>
        <strong><a href="widgets/inbox-triage.md">Inbox Triage</a></strong>
        <br><br>
      </td>
      <td>How many emails need a reply, and from whom</td>
      <td>Gmail connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/linear-my-issues.png"><img src="previews/linear-my-issues.png" width="228" alt="Five Linear issues grouped by progress with two urgent deadlines"></a><br>
        <strong><a href="widgets/linear-my-issues.md">My Linear Issues</a></strong>
        <br><br>
      </td>
      <td>Issues assigned to you, grouped by status</td>
      <td>Linear connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/github-review-queue.png"><img src="previews/github-review-queue.png" width="228" alt="Four pull requests sorted by time waiting for review"></a><br>
        <strong><a href="widgets/github-review-queue.md">GitHub Review Queue</a></strong>
        <br><br>
      </td>
      <td>Pull requests waiting for your review</td>
      <td>GitHub connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/notion-today.png"><img src="previews/notion-today.png" width="228" alt="Four tasks for today including one overdue design review"></a><br>
        <strong><a href="widgets/notion-today.md">Notion Today</a></strong>
        <br><br>
      </td>
      <td>Today's tasks from a Notion database</td>
      <td>Notion connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/sprint-progress.png"><img src="previews/sprint-progress.png" width="228" alt="Cycle 24 is on track with 14 of 23 issues done and four days left"></a><br>
        <strong><a href="widgets/sprint-progress.md">Sprint Progress</a></strong>
        <br><br>
      </td>
      <td>Current cycle: issues done, days left, on track or behind</td>
      <td>Linear connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/meeting-prep.png"><img src="previews/meeting-prep.png" width="228" alt="Launch review in 24 minutes with two notes and a Join button"></a><br>
        <strong><a href="widgets/meeting-prep.md">Meeting Prep</a></strong>
        <br><br>
      </td>
      <td>Next meeting, two notes from Claude and a Join button</td>
      <td>Google Calendar connector + Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/standup-draft.png"><img src="previews/standup-draft.png" width="228" alt="A dated standup draft with yesterday’s work, today’s plan and blockers"></a><br>
        <strong><a href="widgets/standup-draft.md">Standup Draft</a></strong>
        <br><br>
      </td>
      <td>Yesterday, Today and Blocked, written from your issues</td>
      <td>Linear connector + scheduled task</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/feedback-themes.png"><img src="previews/feedback-themes.png" width="228" alt="Three recurring themes from 32 feedback messages"></a><br>
        <strong><a href="widgets/feedback-themes.md">Feedback Themes</a></strong>
        <br><br>
      </td>
      <td>Top three themes from a feedback channel today</td>
      <td>Slack connector + scheduled task</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/kpi-tile.png"><img src="previews/kpi-tile.png" width="108" alt="Weekly active users up 12.4 percent with an eight-week trend"></a><br>
        <strong><a href="widgets/kpi-tile.md">KPI Tile</a></strong>
        <br><br>
      </td>
      <td>One number from a spread<wbr>sheet and its weekly change</td>
      <td>Google Drive connector (Google Sheets)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/waitlist-count.png"><img src="previews/waitlist-count.png" width="108" alt="4,092 people on the waitlist with 82 new signups today"></a><br>
        <strong><a href="widgets/waitlist-count.md">Waitlist Count</a></strong>
        <br><br>
      </td>
      <td>Total sign ups and how many came today</td>
      <td>Google Drive connector (Google Sheets)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/sentry-new-errors.png"><img src="previews/sentry-new-errors.png" width="228" alt="Seven new production errors with event counts and users affected"></a><br>
        <strong><a href="widgets/sentry-new-errors.md">New Errors</a></strong>
        <br><br>
      </td>
      <td>New Sentry issues from the last 24 hours</td>
      <td>Sentry connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/figma-comments.png"><img src="previews/figma-comments.png" width="228" alt="Three open comments on Mobile App v2, with mentions first"></a><br>
        <strong><a href="widgets/figma-comments.md">Figma Comments</a></strong>
        <br><br>
      </td>
      <td>Open comments in a Figma file, mentions first</td>
      <td>Figma connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/posthog-visitors.png"><img src="previews/posthog-visitors.png" width="228" alt="Hourly visitors and signups compared with the same time yesterday"></a><br>
        <strong><a href="widgets/posthog-visitors.md">Today's Visitors</a></strong>
        <br><br>
      </td>
      <td>Visitors and sign ups today against yesterday</td>
      <td>PostHog connector</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/github-wrapped.png"><img src="previews/github-wrapped.png" width="228" alt="64 GitHub contributions from Dec 14–20, including 48 commits, 9 pull requests and 7 reviews"></a><br>
        <strong><a href="widgets/github-wrapped.md">GitHub Wrapped</a></strong>
        <br><br>
      </td>
      <td>Commits, pull requests and reviews by day</td>
      <td>GitHub connector</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td colspan="3" align="left">
        <a name="live-data-from-the-web"></a><strong>Live Data from the Web</strong><br>
        Public sites that need no key. Tap Allow the first time the widget reads a website.
      </td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/vendor-status.png"><img src="previews/vendor-status.png" width="228" alt="GitHub, Vercel and Cloudflare all operational at 9:36 AM"></a><br>
        <strong><a href="widgets/vendor-status.md">Vendor Status</a></strong>
        <br><br>
      </td>
      <td>Whether GitHub, Vercel and Cloudflare are up</td>
      <td>Websites: public status pages</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/maintainer-dashboard.png"><img src="previews/maintainer-dashboard.png" width="228" alt="VoltAgent repository issues, pull requests, stars and latest release"></a><br>
        <strong><a href="widgets/maintainer-dashboard.md">Maintainer Dashboard</a></strong>
        <br><br>
      </td>
      <td>Open issues, open PRs, latest release and stars</td>
      <td>Website: api.<wbr>github.<wbr>com (public, no key)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/github-repo-stars.png"><img src="previews/github-repo-stars.png" width="108" alt="VoltAgent has 9,588 stars, up 52 since yesterday"></a><br>
        <strong><a href="widgets/github-repo-stars.md">Repo Stars</a></strong>
        <br><br>
      </td>
      <td>Star count and daily change for a public repo</td>
      <td>Website: api.<wbr>github.<wbr>com (public, no key)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/star-milestone.png"><img src="previews/star-milestone.png" width="108" alt="9,588 of 10,000 GitHub stars with an average gain of 46 per day"></a><br>
        <strong><a href="widgets/star-milestone.md">Star Milestone</a></strong>
        <br><br>
      </td>
      <td>Ring that fills toward your next star goal</td>
      <td>Website: api.<wbr>github.<wbr>com (public, no key)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/npm-downloads.png"><img src="previews/npm-downloads.png" width="108" alt="Weekly downloads of @voltagent/core up 18.2 percent"></a><br>
        <strong><a href="widgets/npm-downloads.md">npm Downloads</a></strong>
        <br><br>
      </td>
      <td>Weekly downloads and change from last week</td>
      <td>Website: api.<wbr>npmjs.<wbr>org</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/runtime-eol.png"><img src="previews/runtime-eol.png" width="228" alt="Support deadlines for Node.js 22, Python 3.11 and PostgreSQL 15"></a><br>
        <strong><a href="widgets/runtime-eol.md">Runtime EOL</a></strong>
        <br><br>
      </td>
      <td>Days until your Node, Python or Postgres version loses support</td>
      <td>Website: endoflife.<wbr>date</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/hn-mentions.png"><img src="previews/hn-mentions.png" width="228" alt="Two Hacker News stories mentioning VoltAgent, with points, replies and age"></a><br>
        <strong><a href="widgets/hn-mentions.md">HN Mentions</a></strong>
        <br><br>
      </td>
      <td>Newest Hacker News stories that mention your product</td>
      <td>Website: hn.<wbr>algolia.<wbr>com</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/hacker-news-top.png"><img src="previews/hacker-news-top.png" width="228" alt="Top five Hacker News stories ranked with points and comment counts"></a><br>
        <strong><a href="widgets/hacker-news-top.md">Hacker News Top 5</a></strong>
        <br><br>
      </td>
      <td>Top stories with points and comment counts</td>
      <td>Website: hacker-news.<wbr>firebaseio.<wbr>com</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/app-store-rating.png"><img src="previews/app-store-rating.png" width="108" alt="Claude by Anthropic rated 4.8 out of 5 with 318 new ratings"></a><br>
        <strong><a href="widgets/app-store-rating.md">App Store Rating</a></strong>
        <br><br>
      </td>
      <td>Rating and review count of an iOS app</td>
      <td>Website: itunes.<wbr>apple.<wbr>com</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/competitor-changelog.png"><img src="previews/competitor-changelog.png" width="228" alt="A Linear changelog summary with the update date and an Open button"></a><br>
        <strong><a href="widgets/competitor-changelog.md">Competitor Changelog</a></strong>
        <br><br>
      </td>
      <td>Newest entry of a changelog, summed up in two lines</td>
      <td>Website you name + Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/weather-now.png"><img src="previews/weather-now.png" width="228" alt="Partly cloudy at 12 degrees with a six-hour temperature and rain forecast"></a><br>
        <strong><a href="widgets/weather-now.md">Weather Now</a></strong>
        <br><br>
      </td>
      <td>Current temper<wbr>ature and the next 6 hours</td>
      <td>Website: open-meteo.<wbr>com</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/golden-hour.png"><img src="previews/golden-hour.png" width="108" alt="Golden hour starts at 4:39 PM, an hour before sunset under clear skies"></a><br>
        <strong><a href="widgets/golden-hour.md">Golden Hour</a></strong>
        <br><br>
      </td>
      <td>Sunrise, sunset and golden hour times</td>
      <td>Website: open-meteo.<wbr>com</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/earthquakes-nearby.png"><img src="previews/earthquakes-nearby.png" width="228" alt="A sample quiet day within 300 km of Istanbul for earthquakes of magnitude 3 or higher"></a><br>
        <strong><a href="widgets/earthquakes-nearby.md">Earth<wbr>quakes Nearby</a></strong>
        <br><br>
      </td>
      <td>Recent quakes near you from USGS</td>
      <td>Website: earth<wbr>quake.<wbr>usgs.<wbr>gov</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/on-this-day.png"><img src="previews/on-this-day.png" width="228" alt="On December 15, 1970, Venera 7 sent the first data from another planet’s surface"></a><br>
        <strong><a href="widgets/on-this-day.md">On This Day</a></strong>
        <br><br>
      </td>
      <td>One historical event from today's date</td>
      <td>Website: api.<wbr>wikimedia.<wbr>org</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/repo-race.png"><img src="previews/repo-race.png" width="228" alt="Net stars from Dec 13–20, Next.js up 184 and Astro up 118"></a><br>
        <strong><a href="widgets/repo-race.md">Repo Race</a></strong>
        <br><br>
      </td>
      <td>Compare net star gains for two repos</td>
      <td>Website: api.github.com</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="screenshots/daily-surprise-android.png"><img src="screenshots/daily-surprise-android.png" width="228" alt="Daily Surprise on December 22 with the task: Write a short text about what your perfect quiet day would look like"></a><br>
        <strong><a href="widgets/daily-surprise.md">Daily Surprise</a></strong>
        <br><br>
      </td>
      <td>One small positive surprise a day, English or German</td>
      <td>Website: www.<wbr>dailysurprise.<wbr>net</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td colspan="3" align="left">
        <a name="trackers"></a><strong>Trackers</strong><br>
        Widgets that keep your own numbers. No connector, no website, nothing leaves the widget.
      </td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/water-tracker.png"><img src="previews/water-tracker.png" width="108" alt="Five of eight glasses logged with controls to add or undo a glass"></a><br>
        <strong><a href="widgets/water-tracker.md">Water Tracker</a></strong>
        <br><br>
      </td>
      <td>Tap to log a glass, ring fills toward a daily goal</td>
      <td>Nothing (data stays in the widget)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/habit-streak.png"><img src="previews/habit-streak.png" width="108" alt="A twelve-day reading streak with the past week checked off"></a><br>
        <strong><a href="widgets/habit-streak.md">Habit Streak</a></strong>
        <br><br>
      </td>
      <td>One habit, a check button and a 7 day streak row</td>
      <td>Nothing (data stays in the widget)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/mood-check-in.png"><img src="previews/mood-check-in.png" width="228" alt="Five mood choices and a week of color-coded entries"></a><br>
        <strong><a href="widgets/mood-check-in.md">Mood Check-in</a></strong>
        <br><br>
      </td>
      <td>Five faces to log your mood, week shown as colored bars</td>
      <td>Nothing (data stays in the widget)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/days-until.png"><img src="previews/days-until.png" width="108" alt="A Lisbon tram below an 89-day countdown to March 14"></a><br>
        <strong><a href="widgets/days-until.md">Days Until</a></strong>
        <br><br>
      </td>
      <td>Big countdown to a date you care about</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/life-in-weeks.png"><img src="previews/life-in-weeks.png" width="108" alt="1,846 weeks lived, with a ring around the week of December 20–26"></a><br>
        <strong><a href="widgets/life-in-weeks.md">Life in Weeks</a></strong>
        <br><br>
      </td>
      <td>One dot per week since birth, this week highlighted</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/reading-log.png"><img src="previews/reading-log.png" width="228" alt="The Left Hand of Darkness, page 186 of 304, with 62 pages read this week"></a><br>
        <strong><a href="widgets/reading-log.md">Reading Log</a></strong>
        <br><br>
      </td>
      <td>Log pages read, see progress through the current book</td>
      <td>Nothing (data stays in the widget)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/launch-countdown.png"><img src="previews/launch-countdown.png" width="228" alt="Thirty days to launch with three of four tasks remaining"></a><br>
        <strong><a href="widgets/launch-countdown.md">Launch Count<wbr>down</a></strong>
        <br><br>
      </td>
      <td>Days to launch and the tasks still left</td>
      <td>Nothing (data stays in the widget)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/ship-streak.png"><img src="previews/ship-streak.png" width="228" alt="An eight-day shipping streak, a two-week history and a best streak of 21"></a><br>
        <strong><a href="widgets/ship-streak.md">Ship Streak</a></strong>
        <br><br>
      </td>
      <td>Days in a row you shipped, with a 14 day row</td>
      <td>Nothing (data stays in the widget)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/waiting-on.png"><img src="previews/waiting-on.png" width="228" alt="Three outstanding requests ordered by the number of days waiting"></a><br>
        <strong><a href="widgets/waiting-on.md">Waiting On</a></strong>
        <br><br>
      </td>
      <td>Who owes you an answer and for how long</td>
      <td>Nothing (data stays in the widget)</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/digital-pet.png"><img src="previews/digital-pet.png" width="108" alt="Miso the gray and white kitten with Drink and Walk checked and Read still open"></a><br>
        <strong><a href="widgets/digital-pet.md">Digital Pet</a></strong>
        <br><br>
      </td>
      <td>A kitten reacts to three daily habits</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/pixel-plant.png"><img src="previews/pixel-plant.png" width="108" alt="A pixel sunflower in a pale blue ceramic pot after 12 days of reading"></a><br>
        <strong><a href="widgets/pixel-plant.md">Pixel Plant</a></strong>
        <br><br>
      </td>
      <td>Grow a sunflower by reading each day</td>
      <td>Nothing</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td colspan="3" align="left">
        <a name="sports-and-fitness"></a><strong>Sports &amp; Fitness</strong><br>
        Practice a combination, log a session or check your personal bests. All six use manual entries.
      </td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/boxing-combo-of-the-day.png"><img src="previews/boxing-combo-of-the-day.png" width="228" alt="Jab, cross, lead hook, cross. Two of three shadowboxing rounds checked."></a><br>
        <strong><a href="widgets/boxing-combo-of-the-day.md">Boxing Combo of the Day</a></strong>
        <br><br>
      </td>
      <td>Daily punch sequence with a three-round log</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/rowing-challenge.png"><img src="previews/rowing-challenge.png" width="228" alt="Three of four 500 m intervals logged, with a target split of 2 minutes 5 seconds per 500 m."></a><br>
        <strong><a href="widgets/rowing-challenge.md">Rowing Challenge</a></strong>
        <br><br>
      </td>
      <td>Interval progress and target split per 500 m</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/personal-records.png"><img src="previews/personal-records.png" width="228" alt="Personal bests for a 2 km row, a 5 km run and a 140 kg deadlift."></a><br>
        <strong><a href="widgets/personal-records.md">Personal Records</a></strong>
        <br><br>
      </td>
      <td>Fastest row, fastest run and heaviest lift</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/supplement-tracker.png"><img src="previews/supplement-tracker.png" width="228" alt="Daily log with Creatine and D3 + K2 checked and Beta-alanine open."></a><br>
        <strong><a href="widgets/supplement-tracker.md">Supplement Tracker</a></strong>
        <br><br>
      </td>
      <td>Daily checkmarks and times for your supplements</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/training-heatmap.png"><img src="previews/training-heatmap.png" width="228" alt="89 training sessions over 22 weeks, with muted cells for rest and brighter cells for two sessions."></a><br>
        <strong><a href="widgets/training-heatmap.md">Training Heatmap</a></strong>
        <br><br>
      </td>
      <td>Training sessions across 22 weeks</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/rest-day-counter.png"><img src="previews/rest-day-counter.png" width="228" alt="Four days since training legs, two since back and one since chest."></a><br>
        <strong><a href="widgets/rest-day-counter.md">Rest Day Counter</a></strong>
        <br><br>
      </td>
      <td>Days since each muscle group was trained</td>
      <td>Nothing</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td colspan="3" align="left">
        <a name="tools-and-reference"></a><strong>Tools and Reference</strong><br>
        Small utilities and reference cards that work inside the widget. No connector, no website, no Claude calls.
      </td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/contrast-checker.png"><img src="previews/contrast-checker.png" width="228" alt="A 5.69 to 1 contrast ratio passes AA for normal and large text but fails AAA for normal text"></a><br>
        <strong><a href="widgets/contrast-checker.md">Contrast Checker</a></strong>
        <br><br>
      </td>
      <td>Type two colors, see the WCAG contrast ratio</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/team-clocks.png"><img src="previews/team-clocks.png" width="228" alt="Four local clocks from Istanbul to San Francisco with no overlapping work hours"></a><br>
        <strong><a href="widgets/team-clocks.md">Team Clocks</a></strong>
        <br><br>
      </td>
      <td>Each team<wbr>mate's local time and who is in working hours</td>
      <td>Nothing</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/type-scale-card.png"><img src="previews/type-scale-card.png" width="228" alt="A type scale with a 16 pixel base and 1.25 ratio alongside a four-pixel spacing grid"></a><br>
        <strong><a href="widgets/type-scale-card.md">Type Scale Card</a></strong>
        <br><br>
      </td>
      <td>Type sizes and spacing steps as a reference card</td>
      <td>Nothing</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td colspan="3" align="left">
        <a name="daily-picks-from-claude"></a><strong>Daily Picks from Claude</strong><br>
        Claude writes something new for you every day. Some pair well with a scheduled task.
      </td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/morning-briefing.png"><img src="previews/morning-briefing.png" width="228" alt="Four calendar events and a two-hour block for writing the launch brief"></a><br>
        <strong><a href="widgets/morning-briefing.md">Morning Briefing</a></strong>
        <br><br>
      </td>
      <td>Today's meetings and one focus line, ready at 7 am</td>
      <td>Google Calendar connector + scheduled task</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/word-of-the-day.png"><img src="previews/word-of-the-day.png" width="108" alt="The adjective deft, with its definition and an example sentence"></a><br>
        <strong><a href="widgets/word-of-the-day.md">Word of the Day</a></strong>
        <br><br>
      </td>
      <td>A less common English word with meaning and example</td>
      <td>Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/language-flashcard.png"><img src="previews/language-flashcard.png" width="108" alt="A Spanish A2 flashcard with the meaning of la llave and a Hard toggle"></a><br>
        <strong><a href="widgets/language-flashcard.md">Language Flashcard</a></strong>
        <br><br>
      </td>
      <td>Flip-style flashcard, new card on every tap</td>
      <td>Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/journal-prompt.png"><img src="previews/journal-prompt.png" width="108" alt="A morning question about gratitude"></a><br>
        <strong><a href="widgets/journal-prompt.md">Journal Prompt</a></strong>
        <br><br>
      </td>
      <td>One reflective question a day</td>
      <td>Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/daily-fact.png"><img src="previews/daily-fact.png" width="228" alt="Venus takes longer to rotate once than to complete its orbit around the Sun"></a><br>
        <strong><a href="widgets/daily-fact.md">Daily Fact</a></strong>
        <br><br>
      </td>
      <td>One surprising, checkable fact on a topic you pick</td>
      <td>Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/palette-of-the-day.png"><img src="previews/palette-of-the-day.png" width="228" alt="Five interface colors in the Signal Blue palette with roles and hex values"></a><br>
        <strong><a href="widgets/palette-of-the-day.md">Palette of the Day</a></strong>
        <br><br>
      </td>
      <td>Five UI colors with hex codes</td>
      <td>Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/ux-law-of-the-day.png"><img src="previews/ux-law-of-the-day.png" width="228" alt="Fitts’s law and a suggestion to enlarge the tap area of a close button"></a><br>
        <strong><a href="widgets/ux-law-of-the-day.md">UX Law of the Day</a></strong>
        <br><br>
      </td>
      <td>One design principle with a way to apply it</td>
      <td>Claude</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/paper-espresso.png"><img src="previews/paper-espresso.png" width="228" alt="Attention Is All You Need by Vaswani and colleagues, with a three-sentence summary and arXiv link"></a><br>
        <strong><a href="widgets/paper-espresso.md">Paper Espresso</a></strong>
        <br><br>
      </td>
      <td>An arXiv paper in three sentences</td>
      <td>Claude and arxiv.org</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td colspan="3" align="left">
        <a name="learning-and-fun"></a><strong>Learning and Fun</strong><br>
        Small daily habits that are easier to keep when they sit on your Home Screen.
      </td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/daily-chess-puzzle.png"><img src="previews/daily-chess-puzzle.png" width="108" alt="Daily chess puzzle rated 2010 with Black to move"></a><br>
        <strong><a href="widgets/chess-puzzle.md">Daily Chess Puzzle</a></strong>
        <br><br>
      </td>
      <td>Lichess puzzle of the day with its rating</td>
      <td>Website: lichess.<wbr>org</td>
    </tr>
    <tr>
      <td align="center">
        <br>
        <a href="previews/trivia-question.png"><img src="previews/trivia-question.png" width="228" alt="A four-choice science question with a weekly score of seven correct answers"></a><br>
        <strong><a href="widgets/trivia-question.md">Trivia Question</a></strong>
        <br><br>
      </td>
      <td>One multiple choice question, tap to answer</td>
      <td>Claude</td>
    </tr>
  </tbody>
</table>

## Writing a good widget prompt

- **Start with the size.** Small, medium, large or extra large changes what fits. Say which one you want.
- **Say exactly what is on screen.** Name every number, label and button. "Show the count large with the goal under it" beats "show my progress".
- **Describe the empty state.** What should the widget show with no meetings, no data yet, or after midnight?
- **Name the source.** Say which connector or which public API to use. Pick sites that need no key.
- **One connector per widget.** If you need two sources, use a scheduled task, which can combine more.
- **Budget Claude calls.** Each widget can ask Claude 30 times a day per device. Cap anything that asks Claude on every tap.
- **Keep secrets out.** Ask the widget not to show codes, passwords or account numbers from connected apps.

## Limits worth knowing

- Each widget can ask Claude 30 times a day on each device, then shows "Daily limit reached".
- Making or changing a widget, and every answer it gets, counts toward your plan's usage.
- Widgets refresh about every 15 to 60 minutes. Android refreshes less often when idle, and only on tap with Battery Saver on.
- Open the Claude app at least once a week, or widgets can stop updating and show "Update in Claude".
- Not usable from widgets: Claude Docs, Claude Data, most finance, health and fitness apps (Stripe, QuickBooks and Strava are named), connectors that start Claude Code sessions, and sites that need a key. Google Sheets works.
- A tap outside a button opens the widget in Claude. Ask for a named button for anything you want to do from the Home Screen.
- Content on a schedule, like a morning digest, runs as a scheduled task. Each run counts toward your usage.
- Data you enter into a widget does not sync between devices and is not in backups.
- A widget's scheduled task keeps running after you remove the widget, until you delete the task.
- Android widgets cannot ring timers or send notifications.

Last checked against the official help pages on December 15, 2026. The feature is in beta and these rules can change.

## FAQ

**Can I share a widget I made?**
No. Share the prompt instead, ideally here.

**Why is my widget showing old data?**
Widgets refresh on the system's schedule, not on demand. Open the Claude app if it says "Update in Claude".

**Claude is not in the Add Widget list on my iPhone. Why?**
iOS hides the widgets of apps locked with Face ID or Touch ID. Touch and hold the Claude icon and tap "Don't Require Face ID". If Claude is listed but Widgets is missing, update to iOS 26.4 or later and update the app.

**Can I use the same widget on my iPhone and my Android phone?**
The widget can appear on both, but the data you typed into it stays on each device.

**Is this an official Anthropic project?**
No. This is a community list. Claude is a trademark of Anthropic.

## Official docs

- [Changelog: Home Screen widgets from Claude](https://claude.com/changelog/home-screen-widgets-from-claude)
- [Help Center: widgets on iPhone and iPad](https://support.claude.com/en/articles/18999074)
- [Help Center: widgets on Android](https://support.claude.com/en/articles/18999073)

## Contributing

Made a widget you use every day? Add its prompt. See [CONTRIBUTING.md](CONTRIBUTING.md). Screenshots from real phones are the most wanted contribution.


## License

[MIT](LICENSE)
