# Yes, Anderer

### Improv session host

A single-page web app for running improv sessions, rehearsals and classes.

## Features

The app has two pages:

- **Stage**: an up-next strip with the game on stage, the next few games and a Next game button, plus who's up, above the suggestion card. When a game takes the stage the app picks the right number of players for it (fairly, favouring whoever has played least): everyone for warm-ups, Freeze Tag and long-form (up to 8), and the game's own number for short-form, such as 4 for Party Quirks or 2 for Alphabet Scene. Pick again swaps them.
- **Session setup**: players, the run of show and the game library. **Edit session** in the header opens it, **Start the show** goes to the stage (it reads **Back to show** once the show has started), and starting a **New session** lands here. The browser's back button moves between the two.


- **Suggestions**: random locations, relationships, occupations, objects, emotions, first lines and genres (every item comes up once before any repeat), and a one-tap full scene setup. A bar pinned to the bottom of the screen shows who's up and the current suggestion whenever the card is scrolled away.
- **Setups that fit the game**: when a game from the run of show is on stage, the card switches to a "For [game]" setup with exactly what that game needs (Party Quirks gets a party and three guest quirks, Expert Panel a subject, Emotional Rollercoaster a relationship, a location and five emotions to call, long-form a single word) and says what to ask the audience for. Warm-ups that need nothing say so.
- **Players**: a roster you can sit people out of (tap a name) or remove (tap its ✕, with undo). Players are picked automatically for each game (see Stage above).
- **Run of show**: tonight's set list in order. Ticking a game off puts the next one on stage and brings up its setup; while hosting, use Next game on the stage.
- **Game library**: 24 games (warm-ups, short-form games and long-form structures), each with rules, player count, a suggested length and a side-coaching tip. Searchable and filterable.

**Sound effects**: a cheering crowd for New session, a clown horn for Next game, a slide-whistle "whoops" for Edit session and a fart for New suggestion (five kinds, picked at random and never the same twice in a row: classic, squeaker, trumpet, machine gun and slow deflate). They're generated in the browser (no audio files, so they work offline), and the speaker button in the header mutes them; the choice is remembered.

**New session** resets play counts, sat-out players and ticked games for the next night, then opens session setup.

The roster, set list, current picks and settings are saved in the browser's localStorage on that device.

## Install it and use it offline

On the live site (https://calmestnewt.github.io/improv-session-host/) the app saves itself for offline use on the first visit, so it keeps working in rooms with no signal.

- **iPhone or iPad (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the browser menu and choose **Install app** (or **Add to Home screen**).
- **Desktop Chrome or Edge:** click the install icon in the address bar.

The installed app keeps its own players and set list, separate from the browser tab's.

## Running it

It's one self-contained file. Open `index.html` in a browser, or serve the folder with any static host (GitHub Pages works as-is).

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

No build step and no dependencies. Offline support (`sw.js`) only runs over HTTPS or on `localhost`, so serve the folder rather than opening the file directly if you want to test it. Fonts load from Google Fonts and fall back to system fonts when offline.
