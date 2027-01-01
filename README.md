# Flat 103 · Walk

A first-person, walk-only 3D walkthrough of Flat 103 (with the PAX / FORSAND wardrobe in Bedroom 1), built to be played like a game: it opens straight into walking, with no menus, tabs or study options.

## Open it

- `dist/Flat-103-Walk.html` — single self-contained file, about 0.74 MB (no network, no server, no video).
- `dist/pax-previews/walk-game-*.png` — screenshots of the game build: phone landscape, running, after a look swipe, the portrait rotate screen, desktop, and the help sheet.

**Live:** https://dineshnikhil.github.io/flat-103-pax/

## Controls

**Phone or tablet, either way round:** the walk works upright (portrait) and sideways (landscape). Push the joystick at the bottom left to move: part way to walk slowly, all the way to the edge to run (the ring glows and the label changes to Run). Drag anywhere else on the view to look around. Both thumbs work at once.

The four round buttons at the top left:

| Button | What it does |
|---|---|
| Rotate (circular arrow) | Switches between upright and sideways view. In full screen on Android it turns the phone's own view instead; otherwise the whole game, HUD included, turns a quarter turn in the page so you can hold the phone either way. Joystick and look drag follow the turn. |
| Full screen (corner brackets) | Enters full screen; the icon changes to inward arrows and the same button leaves full screen. |
| ? | Opens the help sheet. |
| Exit (door arrow) | Leaves full screen, turns the view back upright and shows "Walk ended"; *Walk again* steps back in at the hall. |

**Computer:** move with W A S D, the arrow keys, or the on-screen arrow pad. Drag to look around, Q and E turn, R returns to the hall. The view stays in first person and stops at walls and furniture. The rotate button is hidden on a wide desktop window; full screen, help and exit stay.

## What was removed

The earlier study build had tabs and modes for the wardrobe orbit view, the comparison video player, the floor plan, and the PAX specs sheet. This build keeps only the walk: the header, footer, switcher, review player, orbit controls and their keyboard shortcuts are hidden or unused, and the comparison video, frame stills, floor plan and product photos are no longer embedded. The source for those parts still lives in `src/` (`review.mjs`, the dialogs in `shell.html`) but the game build does not ship them.

## What is modelled

The flat follows the 104 plan geometry with the 103 walkthrough finishes, and the revised en suite off Bedroom 3. Bedroom 1 holds the IKEA **PAX / FORSAND wardrobe, dark grey / dark grey, 250 × 60 × 236 cm, article 794.313.13**:

| Part | Qty | Article |
|---|---|---|
| PAX frame 100 × 58 × 236 cm | 2 | 905.091.26 |
| PAX frame 50 × 58 × 236 cm | 1 | 505.091.33 |
| FORSAND door 50 × 229 cm | 5 | 305.109.29 |
| KOMPLEMENT shelf 100 × 58 cm | 4 | 405.091.43 |
| KOMPLEMENT shelf 50 × 58 cm | 5 | 505.091.47 |
| KOMPLEMENT clothes rail 100 cm | 2 | 602.569.41 |
| KOMPLEMENT mesh basket 100 × 58 cm | 4 | 504.007.60 |
| KOMPLEMENT pull-out rail 58 cm | 4 | 402.632.35 |
| KOMPLEMENT soft-closing hinge | 4 per door | 602.603.73 |

Layout (left to right): **100 cm bay** with 4 wire mesh baskets on pull-out rails, one shelf above them, a top shelf and a clothes rail under it · **50 cm bay** with 5 shelves · **100 cm bay** with one low shelf, a top shelf and a clothes rail at the same height as the left bay. Doors start 7.4 cm above the floor and reach 236.4 cm. Colours are sampled from the IKEA studio photo and lifted slightly for the fixed studio lighting (`src/finish.mjs`).

## Rebuild and verify

```sh
npm install            # three, esbuild, three/examples
node verify.mjs        # geometry + placement assertions (all must pass)
node build.mjs         # writes dist/Flat-103-Walk.html
node tools/game.mjs    # optional: desktop, phone landscape and phone portrait checks + screenshots
```

`build.mjs` inlines `src/shell.html`, `src/style.css`, the esbuild bundle of `src/app.mjs` and the three.js licence into one file; the video, stills, plan and product photos are left out. The game-only CSS lives at the end of `src/style.css` under "Walk-only game build"; the game flag is the `class="game"` on `<body>`.

## Caveats

- The walkthrough video is of **Flat 103**, while the floor plan is **Flat 104**. This project follows the plan's geometry and the video's finishes.
- The PAX placement against Bedroom 1's north wall, the roughly 53 cm of open space between its top and the 9 ft 6 in ceiling, and the moved dressing table are a **proposal**, not from the video. Interior shelf spacing, basket heights and hinge positions are close estimates read off product photos.
- Colours are **lighting-compensated visual estimates**, not measured reflectance.
- Kitchen dimensions, bathroom fixture positions, the common WC interior and the curtains are approximations.
- Touch controls, the sideways view, full screen and exit were checked in Chrome phone emulation (390 × 844 portrait, 844 × 390 landscape) and desktop Chrome at 1384 × 960; not yet on a physical phone. Headless Chrome refuses real full screen, so the full-screen icon and exit path were verified there with a stubbed full-screen API. iPhone Safari does not let a web page hide its browser bars, so there the full-screen button opens a short card explaining how to add Flat 103 to the home screen (Share, then Add to Home Screen); opened from that icon the walk runs with no bars and the full-screen button is hidden because it is already full screen. A web app manifest and home screen icons ship alongside the HTML for this. On Android, iPad and desktop the full-screen button enters full screen directly. On Android, orientation lock only works in full screen and depends on the browser.
