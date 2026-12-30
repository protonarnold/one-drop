# One Drop

[**Play One Drop online**](https://protonarnold.github.io/one-drop/)

**One Drop** is a monochrome puzzle platformer about the last page of a comic after the printer runs out of ink. Black ink is solid, white is empty, and the player can move the page's remaining ink but cannot create more.

## Play

Open `index.html` in a modern browser, or use the **Play One Drop online** link above. The game is a single self-contained HTML file with plain JavaScript and Canvas; it needs no install, images, or libraries.

- Move: `A` / `D` or Left / Right arrows
- Jump: `W`, Up arrow, or Space
- Absorb or paint: mouse click
- Split one carried black block into two fragile grey pieces: `G`
- Restart the current panel: `R`
- Open the current panel's solution: **Solutions** button

## Panels

1. **The Missing Line** — Move one black block to bridge the page.
2. **Two Thin Lines** — Split a block into two grey platforms. Each supports one landing before it crumbles.
3. **A Borrowed Drop** — Absorb the trapped inkling as an extra source of ink.
4. **The Ink That Held** — Removing the seal releases the inkling. Build a bridge and avoid the moving hazard.
5. **Last Panel** — Free the inkling, split the ink, and use two one-use steps to cross a wider gap.

The **Solutions** button shows a walkthrough for the current panel.

## Design notes

The limited palette carries both the look and the rules: black is durable ink, grey is one-use ink, and white is unprinted page. The inkling is useful material while trapped, but becomes a hazard when the seal holding it is removed. Absorbing and painting use small particle bursts, screen shake, and synthesized sound effects.

