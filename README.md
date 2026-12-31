# AMC Quest

A browser game where you win battles by solving AMC 10 problems.

**Play it:** https://amcquest.neocities.org/

## Features

- 350 AMC 10 problems from 2019 to 2025, each with a built-in solution
- A short placement test that sets a starting level for new players
- Battle Online: play against another person using a room code
- Diagnose My Mistakes: lists the problems you missed, helps you work out why, and suggests what to focus on
- Facts and formulas to know, grouped by topic
- Collectible pets and spells

## How it is built

The whole game is one file, `index.html`, written in plain HTML, CSS and JavaScript. There is nothing to install or build.

Two parts live elsewhere:

- **Question images** load from the game's website (`IMAGES_URL` in `index.html`).
- **The server** for online battles and saved accounts is in [CODEMANisgood/server](https://github.com/CODEMANisgood/server) and runs on Render (`DEFAULT_SERVER` in `index.html`).

## Run it

Open `index.html` in a browser. You need an internet connection for the question images and online battles.

## Credits

AMC problems are the property of the Mathematical Association of America. This is an unofficial practice project.
