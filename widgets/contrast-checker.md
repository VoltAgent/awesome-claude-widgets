# Contrast Checker

Type two colors and see their WCAG contrast ratio.

| | |
| --- | --- |
| Category | Tools and Reference |
| Uses | Nothing |
| Suggested size | Medium |
| Scheduled task | No |

## Prompt

Paste this into a chat in the Claude app on your phone.

```text
Make me a medium Home Screen widget that checks color contrast.
Give me two fields where I type a text color and a background color as hex codes.
Show a preview line of sample text in those colors, the contrast ratio to two decimals (like 7.42:1), and pass or fail marks for WCAG AA normal text (4.5), AA large text (3) and AAA normal text (7).
Work out the ratio inside the widget, without asking Claude.
Remember the last pair I typed. If a code is not a valid hex color, show "Check the hex code".
```

## Make it yours

- Add a swap button that trades the two colors.
- Add a "nearest passing color" line that darkens or lightens the text color until it reaches 4.5.

## Good to know

- Typing into a widget works on Android only. On iPhone, ask for a few preset pairs you can tap through, or set the two colors in the prompt.

## Screenshots

None yet. Add yours as `screenshots/contrast-checker-ios.png` or `screenshots/contrast-checker-android.png` and open a pull request.
