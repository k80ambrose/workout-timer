# Workout timer

An interval timer for working out, built as a single web page that runs in iPhone Safari and can be added to the Home Screen.

## Features

- Work, rest, rounds and get-ready countdown, adjustable in 5-second steps (15 above a minute)
- Presets: Tabata 20/10 × 8, HIIT 40/20 × 10, Sprints 30/30 × 10, Long 60/30 × 6
- Start, pause, resume, skip and reset
- Large countdown digits on a panel whose color follows the phase (work, rest, get ready)
- Six color schemes: Ember, Ocean, Berry, Citrus, Graphite, Sunset
- Smooth progress bar for the current phase, and confetti when the workout is done
- 3-2-1 beeps and phase tones, optional spoken cues
- Settings and color scheme saved in the browser (localStorage)
- Light and dark mode

## Use it

Open `index.html` in a browser. On iPhone, open the hosted page in Safari, tap Share, then Add to Home Screen.

## Notes

- Everything is in `index.html` (HTML, CSS and JavaScript, no build step). Fonts load from Google Fonts.
- To add a color scheme, add an entry to the `themes` array in the script.
- iPhone browsers don't support vibration, and the page can't beep while the phone is locked.
