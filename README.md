# Leroy

Browser tools for making Archadia's dotted, stitched graphics: lace panels,
the particle logo, and type set on a circle. Plain HTML and JavaScript, no
installs.

## Run it

```bash
python3 serve.py
```

Then open <http://127.0.0.1:5189/>. It opens the main tool, `pixel-lace.html`.

Use `serve.py` rather than opening the files directly: it stops the browser
caching old code, so a reload always shows your latest change.

## The main tool: `pixel-lace.html`

It has three tabs.

### Design — the lace

A lace pattern drawn as a grid of stitches.

1. **A sprig is drawn from a seed.** Stems, leaves, buds and curls. The same
   seed always gives the same sprig; `Shuffle` picks a new one.
2. **It's mirrored into a pattern.** `Symmetry` sets how: a damask panel, a
   pinwheel, a doily, wallpaper, or a single spray.
3. **It's turned into stitches.** A grid is laid over it and each cell becomes
   a stitch if enough of the drawing is under it. That's what gives the
   woven look.
4. **It's roughened up.** Scatter, size variation, shadow, grain and blur make
   it feel printed or stitched rather than computer-made.

You can also drop in your own image to turn it into lace.

`Copy link` saves every setting in the link, so it reopens exactly as you left
it. `Save PNG` and `Save SVG` export it.

### Motion — animation

Animates the lace or the logo, whichever tab you came from. `Play` previews it;
`Record 5s` and `Record 10s` save an mp4.

- **Lace:** grows from the centre, stitches move into place, faint parts appear
  first, stitches fade in and out, or one image dissolves into the next.
- **Logo:** *fade* (clean letters break apart into the finished logo, and stay)
  or *fly in* (the dots fly in and land).

### Logo — the particle wordmark

The word "Archadia" in Garara Italic, turned into particles blown along a flow
field, then drawn as dots. Clean on one side, distressed on the other.

- **Look:** *Variant 1* is the house look and the default; *Variant 2* traces
  the letter edges.
- **Source:** type a word, or upload an image. For an image that is already
  dotted (such as an export of this logo), choose *its own dots, kept exactly as
  drawn*: the animation then lands on that image dot for dot.
- The sliders set how far the spray travels, how it swirls and drifts, the dot
  size, and how strongly the distress runs across the word.

## Other pages

- **`circle-type.html`** — text set around a circle in dots, such as an address
  ring or a headline over a photo.
- **`archive/cursor.html`** — the original particle cursor this all grew from.
- **`archive/frame-shot.html`** — renders a single frame of the cursor, for
  tuning stills.

## Files

| File | What it is |
| --- | --- |
| `pixel-lace.html` | the main tool's page and controls |
| `lace.js` | draws the lace pattern and its stitches |
| `logo.js` | draws and animates the particle logo |
| `leroy-cursor.js` | shared engine: seeded randomness, noise and ink dots |
| `circle-type.html` | the circle type tool |
| `particle-text.js` | dotted text for the circle type tool |
| `fonts/` | Garara Italic and Neue Haas Grotesk |
| `serve.py` | local server with caching turned off |
| `index.html` | redirects to `pixel-lace.html` |
