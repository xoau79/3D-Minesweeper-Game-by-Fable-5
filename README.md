# 3D Minesweeper

Classic Minesweeper, but the board is a cube. Numbers count mines in all 26
neighbouring cells (including diagonals through the interior), so you have to
rotate the cube and reason in three dimensions.

## How to play

- **Drag** anywhere to rotate the cube, **scroll** to zoom
- **Left-click** a cell to reveal it
- **Right-click** a cell to flag it (or toggle **Flag mode** on, which makes
  every tap a flag - this is how you flag on a touchscreen)
- Revealed safe cells disappear, leaving a number behind; empty cells
  flood-fill outward
- The first click is always safe and clears a pocket around itself

## Difficulties

| Level  | Grid      | Cells | Mines |
|--------|-----------|-------|-------|
| Easy   | 4 x 4 x 4 | 64    | 8     |
| Medium | 5 x 5 x 5 | 125   | 16    |
| Hard   | 6 x 6 x 6 | 216   | 30    |

## Play it locally

Just open `index.html` in any modern browser. No install, no build step.
The only dependency (three.js) loads from a CDN, so you need an internet
connection.

## Publish it as a playable website (GitHub Pages)

You do not need Git or the command line for this - everything happens on
github.com in the browser.

1. Sign in at https://github.com and click the **+** in the top-right, then
   **New repository**.
2. Name it `minesweeper-3d`, set it to **Public**, and click
   **Create repository**.
3. On the new repo's page, click the **uploading an existing file** link.
   Drag `index.html` and `README.md` into the upload area, then click
   **Commit changes**.
4. Go to **Settings** (tab at the top of the repo) -> **Pages** (left
   sidebar).
5. Under "Build and deployment", set **Source** to "Deploy from a branch",
   choose branch **main** and folder **/ (root)**, then click **Save**.
6. Wait a minute or two, then refresh the Pages settings page. Your game will
   be live at:

   `https://YOUR-USERNAME.github.io/minesweeper-3d/`

Share that link with anyone - it works on desktop and mobile.

## Tech

Single HTML file. Rendering via [three.js](https://threejs.org/) (r128),
picking via raycasting, no frameworks, no build tooling.
