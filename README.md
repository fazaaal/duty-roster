# work-timetable

Weekly duty plan editor for medical officers. It's a single page (`index.html`) with no build step.

Live site: https://fazaaal.github.io/work-timetable/

## Features

- Drag doctors onto Morning, Evening and Night shifts, OFF and leave rows (tap-to-place works too)
- Automatic day off after a night shift; 2 days off per week tracked per doctor
- Auto-assign duty and days off, with staff per shift, rows to fill and night limits set in the app
- Excel-sheet or Modern design, light or dark mode
- Export PNG and Excel (.xlsx), or copy as a table for Numbers, Excel or Word
- Works on iPad: doctors bar pinned at the top, drag with auto-scroll

Everything is saved in the browser's local storage on that device only. Clearing browser data removes it.

## GitHub Pages

Pages serves `index.html` from the root of `main`. `.nojekyll` turns off Jekyll processing.
To switch it on: Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**.
