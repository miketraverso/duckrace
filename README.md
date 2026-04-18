# 🦆🏁 Duck Race Timer
A browser-based, zero-dependency rubber duck racing game built entirely in a single HTML file. 
Enter any number of names, pick a timer, and watch the ducks race across an animated river to the finish line. Handles 300+ participants smoothly thanks to a `<canvas>`-based renderer.

---

## Demo

Open `duckrace.html` in any modern browser. No build step. No server. No dependencies beyond a Google Fonts import (which degrades gracefully offline).

---

## Features

- **Unlimited racers** — tested with 500+ names; ducks scale down in size automatically for large lists of names
- **Animated river** — alternating blue stripes scroll right-to-left to simulate water flow
- **Sky & clouds** — fluffy clouds drift across a sky zone above the water; each cloud fades in from zero opacity and travels fully off the left edge before respawning from the right
- **Checkered finish line** — a custom SVG flag travels from the right edge to the center of the screen over the entire race duration, arriving at 0:00
- **Stamina engine** — each duck has energy, sprints, exhausts, falls back, and recovers independently
- **Fair rotation** — no duck can hold the top-3 for more than 10 seconds before being booted toward the middle of the pack; 20% of booted ducks get a comeback sprint
- **Late-race thinning** — in races 60 seconds or longer, the bottom half of the field gradually loses its left-edge floor from the halfway point onward, bleeding off-screen to reduce clutter as the finish approaches
- **Shuffled start order** — names are shuffled using a Fisher-Yates algorithm on every race, so entry order doesn't affect lane assignment
- **Winner banner** — the leading duck at 0:00 surges across the finish line; all others retreat; a winner card animates in

---

## Getting Started

1. Download `duckrace.html`
2. Open it in Chrome, Firefox, Safari, or Edge
3. Type or paste names into the textarea (one per line)
4. Choose a race duration (30 / 60 / 90 / 120 seconds)
5. Click **Start Race!**

That's it. The file is entirely self-contained.

---

## How the Mechanics Work

### Race loop

The game runs a single `requestAnimationFrame` loop called `mainLoop`. Every frame it:

1. Calculates `elapsed` and `remaining` time
2. Advances the finish line position (`finishX`) linearly from off-screen right toward the 50% mark
3. Calls `simulateDucks()` to update every duck's physics state
4. Draws the background, clouds, finish line, and all ducks onto a `<canvas>` in one pass

No DOM elements are moved during the race. Every duck is a plain JavaScript object; all rendering is `ctx.drawImage()` calls into a single canvas.

### Duck physics

Each duck is an object with the following key fields:

| Field | Description |
|---|---|
| `pos` | Current x position in pixels (left edge of duck) |
| `energy` | 0–1 stamina pool |
| `sprinting` | Whether the duck is currently in a sprint burst |
| `sprintCooldown` | Seconds until the duck can sprint again |
| `restTimer` | Seconds of forced fallback remaining |
| `fallSpeed` | px/s of backward drift during rest |
| `fallTarget` | x position to stop falling back at (mid-pack clamp) |
| `baseSpeed` | Inherent pace factor (randomised at build time, 0.4–0.9) |
| `leadTime` | Continuous seconds spent in 1st place |
| `top3Time` | Continuous seconds spent in positions 1–3 |
| `comeback` | Boolean — duck will sprint hard when rest ends (20% chance) |

**Every frame**, each duck either:
- **Rests** (sliding backward at `fallSpeed` px/s until `restTimer` expires or `fallTarget` is reached, then recovering energy)
- **Sprints** (moving at `baseSpeed × 180` px/s, draining energy quickly)
- **Jogs** (moving at `baseSpeed × ~30–45` px/s, recovering energy slowly)

Sprint decisions are probabilistic: ducks ranked lower in the field get a higher sprint chance, creating natural surges from the back. When a duck exhausts during a sprint it enters a forced rest and falls back noticeably.

### Front-zone cap

A `frontZone` boundary (always 20px behind the finish line's current position) prevents any duck from crowding the finish line prematurely. Only the top 2 ducks in the field can be in the front zone at once; a third duck that reaches it gets bounced back.

### Visibility rules

- **80% visible floor (normal phase):** at most 20% of the field can be off-screen left at any time
- **Late-race thinning:** for races ≥60s, once 50% of race time has elapsed, the offscreen allowance ramps linearly from 20% → 50% over the next quarter of the race, holding at 50% through the finish. This is implemented purely by releasing the `pos = Math.max(0, pos)` floor for the lowest-positioned ducks — they slide off naturally through their own rest mechanics rather than being forcibly ejected

### Finish line travel

`finishX` is computed every frame as a linear interpolation from `trackWidth × 1.1 + 60` (off-screen right) to `trackWidth × 0.50` (screen center) over `selectedSeconds`. At 0:00, the leading duck surges forward through the finish line and off the right edge. All other ducks retreat left.

---

## Branding Customisation

All visual styling lives in the `<style>` block at the top of the file. The key variables to change:

### Colours

```css
/* Page background */
body {
  background: linear-gradient(160deg, #0f2027, #203a43, #2c5364);
}

/* Heading colour */
h1 { color: #FFD700; }

/* River stripe colours — edit both values */
const colors = ['#1E90FF','#4DAFFF'];

/* Sky gradient — top and bottom stops */
g.addColorStop(0,'#87CEEB');
g.addColorStop(1,'#B0E2FF');
```

### Fonts

The file imports two Google Fonts at the top of the `<style>` block:

```css
@import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;600;700;800&display=swap');
```

- **Fredoka One** — used for the heading, timer, and winner card
- **Nunito** — used for all body text and name tags

Replace either import URL with any Google Font (or remove the import and set `font-family` to a system font). The heading uses `font-family: 'Fredoka One', cursive` and body text uses `font-family: 'Nunito', sans-serif`.

### Heading and subtitle

```html
<h1>🦆 Duck Race!</h1>
<p class="subtitle">Enter names, pick a timer, and may the best duck win!</p>
```

Replace with your own copy. Remove the emoji if you prefer.

### Winner card

The winner overlay is a standard HTML div with class `.winner-card`. Edit the inner HTML to change the trophy emoji, the "Winner!" heading, the subtitle text, or the button label:

```html
<div class="winner-card">
  <div style="font-size:4rem;margin-bottom:8px;">🏆</div>
  <h2>Winner!</h2>
  <div class="winner-name" id="winner-name">Alice</div>
  <div style="...">Crossed the finish line first!</div>
  <button class="play-again-btn" id="play-again-btn">🔄 Play Again</button>
</div>
```

### Timer options

To add, remove, or rename race durations, edit the buttons in the `.timer-options` div. The `data-seconds` attribute is what actually drives the timer:

```html
<button class="timer-btn" data-seconds="30">30 sec</button>
<button class="timer-btn selected" data-seconds="60">60 sec</button>
<button class="timer-btn" data-seconds="90">90 sec</button>
<button class="timer-btn" data-seconds="120">120 sec</button>
```

---

## Replacing the Duck with Your Own SVG

The duck shape is drawn programmatically using the Canvas 2D API inside `renderDuck()`. It is pre-rendered once per colour into an `OffscreenCanvas` at race start, then stamped onto the main canvas with `drawImage()` every frame — this is what makes 300+ ducks performant.

### Option A — Replace the Canvas drawing with an SVG image

This is the simplest approach. Prepare a **square SVG** of your custom character, exported as a white/grey silhouette or a full-colour image.

**Step 1.** Load your SVG as an `Image` object (same pattern as the finish line):

```js
const myCharImg = new Image();
myCharImg.src = 'my-character.svg'; // or a data URL / blob URL
```

**Step 2.** In `buildDuckCache()`, replace the `renderDuck()` call with a `drawImage()` of your loaded SVG, tinted using `globalCompositeOperation` if you want per-duck colour variation:

```js
function buildDuckCache() {
  duckCache.clear();
  for (const color of DUCK_COLORS) {
    const oc = new OffscreenCanvas(DUCK_W, DUCK_H);
    const c  = oc.getContext('2d');

    // Draw base SVG
    c.drawImage(myCharImg, 0, 0, DUCK_W, DUCK_H);

    // Tint with duck colour (multiply blend)
    c.globalCompositeOperation = 'multiply';
    c.fillStyle = color;
    c.fillRect(0, 0, DUCK_W, DUCK_H);

    // Clip to SVG shape only
    c.globalCompositeOperation = 'destination-in';
    c.drawImage(myCharImg, 0, 0, DUCK_W, DUCK_H);

    duckCache.set(color, oc);
  }
}
```

> **Tip:** For best tinting results, use a grayscale or white SVG. The `multiply` blend mode will colour it correctly. If you don't want colour variation, remove the tint step and just draw the image directly.

**Step 3.** Remove or empty `renderDuck()` — it's no longer needed.

### Option B — Redraw the Canvas shape entirely

If you want to keep the procedural approach but change the character's anatomy, edit `renderDuck(c, w, h, color)` directly. All coordinates are expressed as fractions of `w` and `h` (the canvas size), so the shape scales automatically with duck size.

The function draws in this order (later elements paint over earlier ones):

```
1. Body        — large horizontal ellipse, filled with `color`
2. Head        — smaller ellipse, filled with `color`
3. Tail        — small rotated ellipse, filled with `color`
4. Wing accent — semi-transparent dark ellipse over the body
5. Bill        — small ellipse, always orange (#FF8C00)
6. Eye         — small circle, always dark (#1a1a2e)
7. Highlight   — tiny white circle inside the eye
8. Splash      — semi-transparent white ellipse at the bottom (water effect)
```

To change the character's silhouette, replace the ellipse/arc calls with any Canvas 2D path commands. The character should face **right** (bill/beak pointing toward `x = w`) so it reads correctly moving left-to-right across the track.

### Duck size thresholds

Duck size is controlled by `getDuckSize(count)`:

```js
function getDuckSize(count) {
  if (count >= 200) return 32;
  return 44;
}
```

Add more tiers or change values as needed. The size is used for both the canvas render dimensions and the layout calculations (lane height, name tag position, front-zone buffer).

---

## File Structure

The entire project is one file:

```
duckrace.html
├── <style>          CSS for setup screen, timer, winner card
├── HTML             Setup panel, race canvas, winner overlay
└── <script>
    ├── Constants     DUCK_COLORS, getDuckSize(), getTrackH()
    ├── Finish line   SVG inlined as a Blob URL, loaded as Image
    ├── Duck cache    OffscreenCanvas pre-render per colour
    ├── Clouds        Procedural cloud data + canvas drawing
    ├── Duck data     buildDucks() + Fisher-Yates shuffle
    ├── Canvas        setupCanvas(), drawBackground(), drawFinishLine(), drawDucks()
    ├── Physics       simulateDucks() — stamina, sprints, rest, thinning
    └── Race loop     mainLoop(), beginFinish(), crossLoop(), retreatLosers()
```

---

## Browser Support

Requires `OffscreenCanvas` support — available in all modern browsers (Chrome 69+, Firefox 105+, Safari 16.4+, Edge 79+). Does not work in Internet Explorer.

---

## Licence

MIT — do whatever you like with it. Attribution appreciated but not required.
