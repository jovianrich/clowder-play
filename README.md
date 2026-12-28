# clowder-play

The stand-alone copy of OutCat: Legends (Prototype C, until December 28, 2026 called Clowder: Legends), for playing full screen on a phone.

- `index.html` is the whole game. It is made by `tools/play.sh` in the `clowder-tcg` project
  (branch `prototype-c`). Do not edit it here by hand.
- `look/` holds the pictures: cards, cats and backgrounds. They come from the same project.
- `manifest.json` and the two icons let a phone add it to the home screen and open it full screen.

Progress is saved in the browser on the device that plays it.
