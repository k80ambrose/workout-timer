# Workout timer

An interval timer for working out, built as a single web page that runs in iPhone Safari and can be added to the Home Screen.

## Features

- Work, rest, rounds and get-ready countdown, adjustable in 5-second steps (15 above a minute)
- Presets: Tabata 20/10 × 8, HIIT 40/20 × 10, Sprints 30/30 × 10, Long 60/30 × 6
- Exercises: build a list from ready-made exercises or your own; each work round shows its exercise (the list repeats if there are more rounds), and rest shows what's next
- My workouts: save the current timing and exercises under a name, load or delete them later
- Start, pause, resume, skip and reset
- Minimal full-screen view: while running, only the countdown shows; tap the screen to bring up the controls, which fade away again after a few seconds
- Countdown styles: large digits, a circle that shrinks as the phase runs out, or a clock outline that erases clockwise from 12 o'clock
- Full-screen animated countdown styles: Blobs (blobs spread until they fill the screen), Snow (falling snow piles up), Tiles (tiles slide into place), Tree (a hand-drawn ink sketch: branches sprout smoothly from each other, then leaves bloom from the middle of the crown outward). Each phase starts a fresh scene.
- Full-screen color follows the phase (work, rest, get ready)
- Seven color schemes that recolor the whole app: Ember, Ocean, Berry, Citrus, Graphite, Sunset, Pink
- Fifteen fonts for the countdown: Condensed, Tall, Simple, Rounded, Serif, Times New Roman, Mono, and eight playful Google Fonts: Bubbly (Darumadrop One), Puffy (DynaPuff), Gummy (Sour Gummy), Cartoon (Chewy), Retro (Shrikhand), Marker (Permanent Marker), Brush (Caveat Brush), Doodle (Rubik Doodle Shadow)
- Home Screen icon (orange square with a clock outline), embedded in the page and also in apple-touch-icon.png and icon-512.png
- Settings drawer you drag up from the bottom (or tap its handle), in collapsible sections: Timing, Exercises, My workouts, History, Countdown style, Font, Colors, Sound
- History of finished workouts (date, workout name, rounds, total time), newest first, kept on the phone
- Smooth progress bar for the current phase, and confetti when the workout is done
- 3-2-1 beeps and phase tones, optional spoken cues
- Settings, exercises, saved workouts, color scheme, font and countdown style saved in the browser (localStorage)
- Light and dark mode

## Use it

Open `index.html` in a browser. On iPhone, open the hosted page in Safari, tap Share, then Add to Home Screen.

## Notes

- Everything is in `index.html` (HTML, CSS and JavaScript, no build step). Fonts load from Google Fonts.
- To add a color scheme or font, add an entry to the `themes` or `fonts` array in the script.
- iPhone browsers don't support vibration, and the page can't beep while the phone is locked.
