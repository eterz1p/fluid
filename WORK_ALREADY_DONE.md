# Work already done

A short handover for anyone (human or AI) picking this project up. Last updated 2026-12-29.

Live page: https://eterz1p.github.io/fluid/web/ (GitHub Pages; updates a minute or more after `main` is pushed).
It is linked from the menu on https://eterz1p.github.io/, which is a separate repo.

## How it is built

- `lib.blood`: the physics, in Blood. Stam "stable fluids", velocity only, on a 128 x 128 grid (130 with borders).
- `web/index.html`: everything else. The ink (WebGL2, up to 1440 texels on the longest side), input, debug menu and text.
- The WASM build of `lib.blood` is embedded in `index.html` as one very long base64 line, so the page also works
  from `file://`. Avoid printing that line. Rebuild steps are in `README.md`, needed only when `lib.blood` changes.
- Physics runs at 60 steps per second whatever the screen's refresh rate.

## What it does now

- **Start:** `eterz1p` in ink, centered, a fifth of the screen high (at most 90% of the width, which matters on
  phones). One quick strike then runs from the left edge to just before the `e` and bumps into it.
- **Strike:** 12 drops, 2 per step, push 0.5, hue 290 (purple, close to pink). It uses the default brush size.
- **Drag** to stir. Each drag gets a random color unless a color is picked.
- **Shift + drag** draws a straight line at any angle. The first 12 pixels of movement set the direction.
- **Debug menu** on the `` ` `` key: stats, sliders, color picker, Pause, Clear, Reset values, Add text.
  Default brush size is 7, default picked color is `#c2c2c2`.
- **Add text:** closes the menu, drag a box, type (bold Arial, grey `#8a8a93`, sized to the box), Enter turns the
  letters into ink of the picked color. Esc removes the text. One text at a time, one line only.
- **Text keeps refilling with ink** (checkbox, on by default): the word heals after being smeared and follows the
  color picker. Off: the word is stamped once, then swirls and fades away.
- **Back link** to eterz1p at the top left, independent of the simulation. The debug menu opens below it.

## Decisions, and what was tried first

- Shift lines first snapped to 45 degrees. Rejected as sloppy, so the first movement is now used as a vector.
- The start first had two opposing splashes. Replaced by the name.
- A single push at the start fizzles out at the first letters, however strong. The strike has to be several drops in
  a row, like a real mouse drag.
- A strike all the way through the name was rejected. It should bump into the name, not cut it.
- Brush sizes 5 (too small) and 10 were tried as the default before settling on 7.
- Iosevka was considered for the text, but Arial matches the site's logo and needs no download.

## Known gaps

- Phones have no way to open the debug menu, so they can't reach Add text or the color picker.
- The `` ` `` character can't be typed into a text, because that key opens the menu.
- After the strike, the end of the name stays smeared for 10 seconds or more, longest on phones.

## Working rules

- New branch for each feature, test it in a browser, then merge into `main`. Ask before pushing.
- Small steps: one change at a time, tried out before the next.
- See `CLAUDE.md` for the general coding guidelines.

## Ideas not started

- Use the simulation as a website background.
- A button that opens the debug menu on phones.
