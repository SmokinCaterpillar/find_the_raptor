# Wo steckt der Raptor?

An augmented reality hide-and-seek game for kids, played in the phone browser. Baby velociraptors
have escaped. Follow their footprints across your own floor, find them and catch them. In five
levels they get harder to find, and some of them fly. The game itself is in German.

**Play: https://smokincaterpillar.github.io/find_the_raptor/**

<img src="docs/title.jpg" alt="Title screen with a fluffy baby raptor" width="300">

## Game modes

| Button | What it does | Needs |
| --- | --- | --- |
| Ganze Wohnung | The game guides you through your home room by room. The raptors then hide in all rooms. | Phone with camera and room tracking |
| Nur ein Zimmer | Scan one room. The raptors hide around you. | Phone with camera |
| Ohne Kamera spielen | Play in a 3D kids' room. | Any browser with WebGL |

Open the link in Safari or Chrome and allow the camera and motion sensors. Browsers inside other
apps often block the camera.

### Scanning a room

1. Point the phone at the floor.
2. Turn around once and aim the dot at the edge where wall and floor meet. The game cannot see
   plain white walls, so it takes the outline of the room from where you aim.
3. Stand in the door and tap **Ich stehe in der Tür**, walk in and tap **Ich bin drin**.
   Tapped too early? **Zurück** takes it back.

You can lay eggs yourself in every finished room. The game hides the rest.

To catch a raptor, keep it inside the circle until the ring is full. **Rufen** calls it: it answers
from where it hides.

Without a camera, drag to look around and hold **Laufen** to walk. On a keyboard, use the arrow
keys or `W`, `A`, `D`, and the space bar to call.

## Levels

Every level hides five animals and is harder than the one before. Levels 3 to 5 add Microraptors:
small dinosaurs with four wings that circle above their hiding place.

| Level | Who hides | What makes it harder |
| --- | --- | --- |
| 1 | Raptors | Footprints lead all the way |
| 2 | Raptors | The footprints have gaps, and the arrow helps later |
| 3 | Microraptors | Only a few lost feathers, and you have to look up |
| 4 | Both | The trail stops halfway, and every animal escapes once |
| 5 | Both | No trail, only sounds, and every animal escapes twice |

**Rufen** helps in every level, also with the sound off: an arrow shows the way. One scan is enough
for all levels. The phone remembers the highest level you reached, and the start page lets you
start at any level up to that one.

## Privacy

The game has no backend and no analytics of its own. The camera image and the catch photos are
processed on the phone, and the game does not upload them.

The page loads two things from other servers, which see the visitor's IP address: the font from
Google Fonts and, on phones, the 8th Wall engine from jsDelivr.

## Development

Everything is in `index.html`: code, 3D model, textures and three.js. There is no build step.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://localhost:8000. Browsers allow the camera only on `https://` or `localhost`, so
test on a phone with the hosted version.

GitHub Pages serves the `main` branch. A push to `main` is live after about a minute.

## License

[MIT](LICENSE). It covers the game code, the raptor model and its textures. The model and the
textures were made with Claude. The software below keeps its own licenses.

## Third-party software

- [three.js](https://threejs.org) r160, MIT License, © 2010-2023 Three.js Authors. Embedded in
  `index.html`. [License text](https://github.com/mrdoob/three.js/blob/r160/LICENSE).
- [Hash without Sine](https://www.shadertoy.com/view/4djSRW), MIT License, © 2014 David Hoskins.
  One line in the fur shader in `index.html`.
- [8th Wall engine](https://github.com/8thwall/engine), © 2026 Niantic Spatial, Inc. Loaded from
  jsDelivr, not part of this repository. It is licensed under the
  [XR Engine License Agreement](https://github.com/8thwall/engine/blob/main/LICENSE), which also
  contains the disclaimer of warranties.
- [Grandstander](https://fonts.google.com/specimen/Grandstander), SIL Open Font License. Loaded
  from Google Fonts.
