# Christmas Alphabet House

A colorful, browser-based learning game for introducing children to the English alphabet.

## What it does

- Teaches capital and small letters from A to Z.
- Uses four rotating word examples for each letter.
- Includes a Repeat button for the current pronunciation.
- Unlocks each new letter after the previous stage is completed.
- Adds a place-identification question for every letter:
  - A → Aquarium
  - P → Police station
  - Z → Zoo
- Saves player progress in the browser.

## Run the game

No installation is required.

1. Download or clone this repository.
2. Open index.html in Chrome, Edge, Firefox, or a mobile browser.

For sharing publicly, upload all files in this folder to any static web host. Ensure index.html is in the website's root folder.

## Files

| File | Purpose |
| --- | --- |
| index.html | Game structure |
| styles.css | Main visual design |
| transitions.css | Screen-transition animation |
| tree-upgrade.css | Christmas-tree lesson frame and quiz styling |
| app.js | Game flow, lesson content, progress, and browser speech |

## Current voice behavior

The prototype requests an en-US browser voice. For a production release, replace this with licensed recordings from a native American-English voice actor.

## Publishing to an Iranian host

Upload these files to the public_html folder of a Linux hosting account. Do not place index.html inside an additional nested folder.

## License

Private project — all rights reserved.
