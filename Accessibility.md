# Accessibility

Video Duplicate Finder is meant to be usable with a keyboard only, with a screen reader, with low vision, and by people who need less movement on screen. This page says what is there, where to find it, and what has not been verified yet. It describes the 4.1.x desktop app.

If something on this page does not work for you, please open an issue. Reports from people who actually use these features are the most useful kind there is.

## It follows your system

VDF takes these settings from your operating system, live, while it runs. You do not have to set them again in VDF.

| Your system setting | What VDF does |
|---|---|
| Light or dark mode | Uses the matching theme, and switches when the system switches |
| High contrast (Windows contrast themes, macOS Increase contrast, Linux desktop portal) | Uses the high contrast version of its theme |
| Text size (Windows: Accessibility, Text size. GNOME-based desktops: text scaling factor) | Scales everything in the app by the same factor, menus and dialogs included |
| Animations off (Windows: Animation effects. macOS: Reduce motion. GNOME-based desktops: enable-animations) | Animations stand still |

Each of these can also be set in VDF itself under **Settings > Appearance**, for systems that have no such setting or for when you want it in VDF only:

- **Theme**: Follow system, Light, or Dark.
- **Size of text and controls**: Follow system, or 100 to 200 percent. macOS has no system-wide text size, so this is the setting to use there.
- **High contrast** and **Reduce motion**: switches. They can only add to what your system asks for, never take it away.

The size setting scales the whole interface, not only the text, so nothing gets cut off in the results list.

## High contrast

The high contrast themes have no dimmed text, stronger colors, and clearly visible outlines around fields, buttons and panels. Text is held to a contrast of at least 7:1 (the enhanced level of WCAG), and 4.5:1 for large text and icons. The ordinary light and dark themes are held to 4.5:1 and 3:1. Both are checked automatically for every screen and dialog.

VDF uses its own high contrast colors. It does not take over the individual colors of a custom Windows contrast theme.

## Keyboard

Everything can be reached without a mouse.

- **Tab** and **Shift+Tab** move between controls. The results list is one stop: inside it, the **arrow keys** move between groups and files.
- **Space** checks or unchecks the file that has focus.
- **Shift+F10** or the **Menu key** opens the menu of the focused row. It contains everything the row offers, including two things that are otherwise mouse-only: **Show file details** and **Compare values with the best**.
- The settings sections are chosen with the arrow keys, a scan profile with Tab and Space.
- Shortcuts are listed and can be changed under **Settings > Keyboard shortcuts**. A shortcut box only listens after you press **Enter** on it, so tabbing through the list changes nothing. **Escape** cancels. Tab can never be assigned, it always moves focus.
- Which columns the results list shows is set under **Settings > Results & database**.
- In the comparer, **A** and **D** keep the left or right file, **Space** goes to the next pair, the arrow keys step through frames. A slider that has focus keeps its plain left and right arrow keys.

- In the quality order dialog (*Check lowest quality*), the arrow keys pick a criterion and **Space** switches it on or off; each criterion is read with "used" or "ignored".

When you start a scan, focus moves to **Pause**, and when the scan ends it moves to the first result, so that you never end up nowhere. When the results list changes under you (a delete, a collapsed group, a filter), focus stays on the same file or group, or moves to whatever now stands in its place.

A switch that is on is filled with the accent color, so on and off differ by more than the position of the knob.

## Screen readers

Controls have names, the results list reads each file with its similarity, size, resolution, duration, badges and folder, and "checked" is said first on a file that is marked for deletion.

Things that happen by themselves are announced: each phase of a scan, progress in steps of ten percent with the remaining time, the outcome of a scan, what the app is busy with, and short confirmations such as "Copied" or "checked".

**Not verified yet:** all of this is built and tested against the accessibility interfaces of the system, but at the time of writing nobody has gone through the app with Narrator, NVDA, VoiceOver or Orca. If you use one of them, your report is very welcome, whatever it says.

## Known limits

- Text size and animations are read from Windows and from GNOME-based Linux desktops. Other Linux desktops need the setting in VDF.
- The reading of macOS and Linux system settings has not been run on those systems yet.
- At a large size the window needs more room. It never grows beyond the screen, and the results toolbar wraps onto a second line.
