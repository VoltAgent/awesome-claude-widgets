# Daily Surprise

One small positive surprise a day, from an all-year calendar.

| | |
| --- | --- |
| Category | Live Data from the Web |
| Uses | Website: www.dailysurprise.net |
| Suggested size | Medium |
| Scheduled task | No |
| Tested on | Samsung Galaxy A55, Android 17 (One UI 9.0) |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a Home Screen widget called "Daily Surprise".

Every day it shows today's door from the all-year calendar dailysurprise.net: one small positive surprise, such as a saying, a little task or a question. The text changes by itself at midnight, with no button to open it.

Data: GET https://www.dailysurprise.net/tuerchen.en.json returns JSON (about 115 KB, no key needed). The field names are German. The shape, shortened:
{"tage":[{"datum":"01-02","typ":"spruch","text":"Your worth does not depend on what you achieve."},{"datum":"01-03","typ":"selbstfuersorge","text":"Self-care: a light evening ritual","extra":{"titel":"A light evening ritual","schritte":["Put your phone and screens a little out of reach.","Do something calm."]}}],"wandernde_tage":[{"titel":"Equinox","text":"Today, day and night are roughly the same length almost everywhere.","datum_je_jahr":{"2027":"03-20"}}]}
- "tage" (days) has 366 entries, one for each day. "datum" is month-day. Use my phone's date.
- If "wandernde_tage" (moving days) lists today's date under this year in "datum_je_jahr", show that entry instead of the normal one.
- You can ignore all other fields.
- Keep only the next 14 days, so that the change at midnight works offline too. Reload twice a day.

Show:
- the kind of door as a small heading. "typ" is one of: spruch = Saying, aufgabe = Task, frage = Question, achtsamkeit = Mindfulness, freude = Joy, selbstfuersorge = Self-care, spiel = Game, quiz = Quiz, melodie = Melody, atemuebung = Breathing, ausmalbild = Colouring. An entry from "wandernde_tage" is a Nature day.
- the whole text, easy to read and never cut off
- for "selbstfuersorge": the title and all steps ("schritte") instead of the text
- for spiel, quiz, melodie, atemuebung and ausmalbild: the text, and with it "More of this on the website"
- today's date like a calendar leaf
- in the large sizes also: which door of the year it is
- Never show the doors of other days, that spoils the surprise.

A tap anywhere on the widget, also on the text or the date, opens https://www.dailysurprise.net/
A small arrow at the top right hints at that. It is only a symbol, not a button of its own.

Look: fresh, warm and friendly.
- Cream background #FFF6E5, dark brown text #4A2C1D, small heading #7A5540. In dark mode the background is #2E1C13 with light text.
- The calendar leaf has rounded corners: a coral strip #F08A6A with the month on top, below it sunny yellow #FFC94A with the day, large and bold. In the wide size it stands on the left over the full height, with the weekday under the day. In the small size it is small, at the top left.
- The text of the door matters most: large and strong. In the large size it stands in a box in #FFE9C2.
- In the tall and the large size, the year as small dots at the bottom, one for each day: past days yellow, today coral, days to come #F0D5AB.
```

## Make it yours

- For German texts, use `tuerchen.de.json` in the data address, or the [German prompt](https://github.com/MichaelaM7/daily-surprise-widget/blob/main/PROMPT.de.txt).
- Change the colors in the last section.

## Good to know

- The texts are in English and German only.
- Games, melodies and colouring pages open on the website. The widget shows only their text.
- Tested on Android, not yet on iPhone.

## Screenshots

![Daily Surprise on Android](../screenshots/daily-surprise-android.png)
