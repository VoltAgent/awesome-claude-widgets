# Contributing to Awesome Claude Widgets

This list collects prompts that make Claude Home Screen widgets. Widgets themselves cannot be shared, so every entry is a prompt anyone can paste into Claude.

## Adding a widget

1. Copy [widgets/_template.md](widgets/_template.md) to `widgets/<your-widget-name>.md` (lowercase, words joined with `-`).
2. Fill in every field. Paste the exact prompt you used.
3. In the **Browse by category** table in `README.md`, add a row just before the matching category’s closing `</tbody>` tag.

   ```html
   <tr>
     <td align="center"><a href="widgets/your-widget-name.md">Widget Name</a></td>
     <td>What it shows, under 10 words</td>
     <td>What it uses</td>
   </tr>
   ```

4. Open a pull request titled `Add widget: Widget Name`.

## Requirements

- You made the widget with this prompt on a real phone and it works.
- Set **Tested on** to the device and system you used, for example `iPhone 16, iOS 27` or `Pixel 9, Android 16`.
- One connector per widget. Websites must work without a key.
- No prompts that show passwords, codes, ID numbers or bank details.
- Short descriptions. No marketing copy.
- No widgets that only make sense for one company's internal tools.

## Screenshots

Screenshots are the most wanted contribution, also for widgets already on the list.

- Put them in `screenshots/` as `<widget-name>-ios.png` or `<widget-name>-android.png`.
- Crop to the widget plus a little of the Home Screen around it.
- Remove anything private: names, email subjects, calendar titles, locations.

## Fixing an entry

If a prompt stopped working or the official rules changed, open a pull request with the fix and say what changed.
