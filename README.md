# Play Games

A collection of small browser games in a single HTML file, including a **3D phone repair workshop** and a **Perfect Circle** drawing game.

## Contents

```
.
├── README.md
└── docs/
    └── index.html   # the complete website (HTML, CSS and JavaScript in one file)
```

## How to run

1. Unzip the archive.
2. Open `docs/index.html` in any modern browser (Chrome, Edge, Firefox, Safari).

No build step, server or internet connection is required.

## Publish on GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select your main branch and the **`/docs`** folder, then click **Save**.
5. After a minute, the game is live at `https://<your-username>.github.io/<repository-name>/`.

## Phone repair game

- Build your own phone from a 3D model: choose a brand, a body color, a camera and other parts.
- Drag with your finger or mouse to rotate the phone.
- The phone model has real thickness (about 72 × 147 × 8 mm proportions), rounded corners and side buttons: action button and two volume buttons on the left, power button on the right.
- The camera module is raised from the back and has real lens rings:
  - **Triple camera** (Pro-style): one lens top-left, one bottom-left, one in the middle-right, with flash (top-right) and LiDAR sensor (bottom-right).
  - Basic (1 lens), Dual (2 lenses) and Pro Max (4 lenses) variants are also available.
- The phone brand is called "iPhone" in this game.

## Notes

- The 3D model is built with CSS 3D transforms (stacked layers), not WebGL.
- Dimensions are approximate and meant for visual realism, not manufacturer-accurate.
- "iPhone" is a trademark of Apple Inc. This project is not affiliated with or endorsed by Apple.

## License

Play Games – Copyright (C) Mr. Race

This program is free software: you can redistribute it and/or modify it under the terms of the
GNU General Public License as published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version. It is distributed WITHOUT ANY WARRANTY.
Any modified version must also be released under GPL v3 with its source code.

https://www.gnu.org/licenses/gpl-3.0.html
