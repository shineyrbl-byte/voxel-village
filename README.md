# Voxel Village

Build a village out of blocks. Seven villagers have seven wishes.

**Play it: https://shineyrbl-byte.github.io/voxel-village/**

![Voxel Village](screenshot.png)

## How to play

Click to build, drag to turn, scroll to zoom. On a phone, use one finger to turn and two to zoom. Choose Remove to dig. The village is saved in your browser.

## How it works

Written directly in WebGL, with no library. Only the faces that touch air are drawn. The game checks the wishes itself: it fills a room with air to see whether it is closed, walks over your bridge, and looks under your tower. At night up to twelve lamps give light.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
