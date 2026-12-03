# Yes, Anderer

### Improv session host

A single-page web app for running improv sessions, rehearsals and classes.

## Features

- **Suggestions**: random locations, relationships, occupations, objects, emotions, first lines and genres (every item comes up once before any repeat), a one-tap full scene setup, and a field to show the audience's own suggestion.
- **Setups that fit the game**: when a game from the run of show is on stage, the card switches to a "For [game]" setup with exactly what that game needs (Party Quirks gets a party and three guest quirks, Expert Panel a subject, Emotional Rollercoaster a relationship, a location and five emotions to call, long-form a single word) and says what to ask the audience for. Warm-ups that need nothing say so.
- **Scene clock**: 1 to 20 minute presets or any length, +30 seconds mid-scene, a yellow warning at 30 seconds, a chime and vibration at time, and the screen kept awake while running where the browser allows it. A bar pinned to the bottom of the screen shows who's up, the suggestion and the clock whenever the main clock is scrolled away.
- **Players**: a roster you can sit people out of, fair picks that favour whoever has played least, random team splits, and undo when removing a player.
- **Run of show**: tonight's set list in order. Ticking a game off loads the next one's length into the clock, without interrupting a running scene. Includes session notes you can copy out with the set list.
- **Game library**: 33 warm-ups, short-form games and long-form structures, each with rules, player count, length and a side-coaching tip. Searchable and filterable.

**New session** resets play counts, sat-out players and ticked games (and optionally notes) for the next night.

The roster, set list, notes, current picks and settings are saved in the browser's localStorage on that device.

## Install it and use it offline

On the live site (https://calmestnewt.github.io/improv-session-host/) the app saves itself for offline use on the first visit, so it keeps working in rooms with no signal.

- **iPhone or iPad (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** tap **Install app** in the header, or use the browser menu's **Install app**.
- **Desktop Chrome or Edge:** tap **Install app** in the header, or the install icon in the address bar.

The installed app keeps its own players, set list and notes, separate from the browser tab's.

## Running it

It's one self-contained file. Open `index.html` in a browser, or serve the folder with any static host (GitHub Pages works as-is).

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

No build step and no dependencies. Offline support (`sw.js`) only runs over HTTPS or on `localhost`, so serve the folder rather than opening the file directly if you want to test it. Fonts load from Google Fonts and fall back to system fonts when offline.
