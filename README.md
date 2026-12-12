# prefire-obs-overlay

A single-file FACEIT overlay for OBS. It shows your level, ELO, win rate over the last 10 matches and your last 5 results, and refreshes every two minutes. It reads from the free [Prefire API](https://prefire.win/api).

If you only want an overlay and don't want to touch code, the hosted one at https://prefire.win/overlay does the same with more layouts. This repo is for people who want to edit the HTML or build something similar.

## Set it up

1. Get an API key at https://prefire.win/api.
2. Copy `config.example.js` to `config.js` and put in your FACEIT nickname and your key.
3. In OBS, add a Browser source, tick "Local file" and pick `index.html`.
4. Set the width to about 700 and the height to about 80. The background is transparent.

Nicknames are case sensitive, so copy yours from your FACEIT profile.

## Notes

The key sits in `config.js` on your own machine and is read by OBS. Don't host this folder publicly with your key in it, because anyone could read it and use up your daily limit. `config.js` is in `.gitignore` for the same reason.

Everything lives in `index.html`. The colors, sizes and the text under the name are plain CSS and a few lines of JavaScript at the bottom.

MIT licensed.
