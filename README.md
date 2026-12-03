# Yes, Anderer

### Improv session host

A single-page web app for running improv sessions, rehearsals and classes.

## Features

- **Suggestions**: random locations, relationships, occupations, objects, emotions, first lines and genres, plus a one-tap full scene setup (who, where, object).
- **Scene clock**: 1 to 20 minute presets, a yellow warning at 30 seconds, a chime and vibration at time, and the screen kept awake while running where the browser allows it. On phones a clock bar stays pinned to the bottom of the screen.
- **Players**: a roster you can sit people out of, fair picks that favour whoever has played least, random team splits, and undo when removing a player.
- **Run of show**: tonight's set list in order. Ticking a game off loads the next one's length into the clock. Includes session notes you can copy out with the set list.
- **Game library**: 33 warm-ups, short-form games and long-form structures, each with rules, player count, length and a side-coaching tip. Searchable and filterable.

The roster, set list, notes and settings are saved in the browser's localStorage on that device.

## Running it

It's one self-contained file. Open `index.html` in a browser, or serve the folder with any static host (GitHub Pages works as-is).

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

No build step and no dependencies. Fonts load from Google Fonts and fall back to system fonts when offline.
