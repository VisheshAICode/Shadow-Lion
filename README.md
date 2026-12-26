# Shadow Lion

**This is a pile of junk. Now look at its shadow.**

A heap of broken wood, blocks and rings lies on a turntable. The pieces rise into the air, a lamp goes on, and the shadow on the wall is a cat. The heap turns by 90 degrees, and the same pieces throw the shadow of a roaring lion.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- One sculpture with two real shadows: nothing is painted on the wall, the lamp makes both pictures
- The computer finds the place, size and direction of all 1,144 pieces by itself when the page opens
- The shadows are alive: the cat moves its tail and ear, the lion shakes its mane and roars
- Turn the heap with your own hand and find the hidden animals
- No 3D model files, no image files, no video footage

## Technologies

JavaScript, Three.js and WebGL2 (GLSL shaders, shadow mapping).

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox with graphics acceleration turned on.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `Shadow_Lion.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `shadow.js`, so it also works offline. The page needs a moment at the start, because it calculates the sculpture.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Drag left or right | Turn the heap. Close to an animal, it clicks into place |
| Right mouse button, or `Shift` and drag | Move the camera |
| Scroll | Zoom |
| `L` | Lamp on and off |
| Buttons, or `1` to `4` | Jump to Junk, Light, Cat or Lion |
| `Space` | Pause |
| `R` | Start again |

The page has no sound: the music in the reel was made separately.

**Slow computer?** Make the browser window smaller.

## Project structure

```
Shadow_Lion/
├── index.html
├── style.css
├── shadow.js           the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         studio, lamp, story, camera, controls
    ├── shapes.js       the outlines of cat and lion
    ├── sculpture.js    finds a place for every piece
    └── finish.js       glow, film colour and grain
```

## How it works

1. `shapes.js` draws both animals as flat outlines.
2. `sculpture.js` picks an empty spot in one outline and follows the light back into the heap. It tries different distances until the same point also lies inside the other outline.
3. There it grows a piece as large as it can be without leaving either outline. Big pieces come first, small ones fill the gaps.
4. In the end about 98 percent of both shadows is filled. The small gaps let a little light through.
5. To make a shadow move, the code moves the pieces that belong to a tail or a jaw.

## Make it yours

- Other animals or your own logo: change `cat` and `lion` in `src/shapes.js`. Both drawings must have the same height
- Colours of the pieces: `COLORS` in `src/main.js`
- Colour of the wall: `#a9c763` in `src/main.js`

## Licence note

`shadow.js` contains Three.js, which is published under the MIT licence.
