# Harshit Arora: Space Portfolio

An interactive 3D portfolio where you pilot a floating astronaut between planets. Each planet holds one part of my story.


## Features

- Title screen with a swipe-up transition into the 3D scene
- Astronaut with inertia-based flight, jetpack trail and planet landings
- Six destinations: About me, Experience, Projects, Skills, Education and Contact
- Procedurally textured planets, ringed gas giant, clouds, moon and asteroid field
- Warp streaks, shooting stars, nebulae and a live velocity and range readout
- Music and sound effects generated with the Web Audio API, with a mute button
- Mouse, keyboard and touch controls
- Reduced-motion support, and a text fallback when WebGL is unavailable

## Built with

- HTML, CSS and vanilla JavaScript
- [Three.js](https://threejs.org/) r128 (loaded from cdnjs)
- Michroma and Sora from Google Fonts

There is no build step and there are no image or audio files. Textures, models and sounds are created in code.

## Controls

| Action | Keyboard and mouse | Touch |
| --- | --- | --- |
| Enter the site | Drag up, scroll or press Enter | Swipe up |
| Look around | Drag | Drag |
| Fly | `W` `A` `S` `D` or arrow keys | Hold **Thrust** (flies where you look) |
| Go up / down | `Space` or `E` / `Shift` or `Q` | Aim up or down, then thrust |
| Visit a section | Click its button | Tap its button |
| Close a panel | `Esc` or **Keep exploring** | **Keep exploring** |

## Run locally

```bash
git clone https://github.com/harshitarora00/space-portfolio.git
cd space-portfolio
python3 -m http.server 8000
```

Then open <http://localhost:8000>. An internet connection is needed to load Three.js and the fonts.

## Customise

All the content is near the top of the script in `index.html`.

```js
const ME = { name: 'Your Name', role: 'Your role' };

const SECTIONS = [
  { title: 'Projects', pos: [-30, -8, -80], r: 7, type: 'rock', html: '<p>...</p>' },
];
```

| Field | Meaning |
| --- | --- |
| `title` | Label on the navigation button and panel |
| `pos` | Planet position as `[x, y, z]`. Keep planets well apart |
| `r` | Planet radius |
| `type` | Surface style: `earth`, `gas`, `rock` or `ice` |
| `tint` | Optional colour applied to the surface, such as `0xb48cff` |
| `html` | Panel content |

The first section in the list also gets the clouds and moon. The title screen text is in the `<section id="intro">` element.

## Deploy with GitHub Pages

1. Push `index.html` and `README.md` to the `main` branch.
2. Open **Settings → Pages** in the repository.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`.

## Project structure

```
.
├── index.html   # markup, styles and scripts
└── README.md
```

## Contact

- Email: aroraharshit015@gmail.com
- [LinkedIn](https://www.linkedin.com/in/harshit-arora-560042195)
- [GitHub](https://github.com/harshitarora00)
