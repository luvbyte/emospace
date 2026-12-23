# EmoSpace — Word Heart

**Live site:** https://luvbyte.github.io/emospace/

A 3D heart built **only from words**. There are no dots, particles or mesh — every
point of the heart is a word sprite picked from your list.

## Share a link

Use **Create share link** (top-left) or **Copy link** (panel) — your words, theme
and settings are encoded into the URL, e.g.
`?words=love,adore,forever&theme=violet&density=2200`.
Anyone opening that link sees exactly your heart.

## Run it

Just open `index.html` in a browser, or serve it:

```bash
npx serve .        # or: python3 -m http.server
```

No build step, no install. (Three.js, Tailwind and daisyUI load from CDN, so you need internet.)

## Make it yours

1. **Your words** — type your own list (commas / new lines), or pick a preset:
   Love, Emotions, Calm, Dream. The heart rebuilds live.
2. **Shape & motion** — density (how many words), word size, rotation speed,
   heartbeat strength, and an explode slider that blows the heart apart.
3. **Colour theme** — Rose, Sunset, Violet, Ocean, Gold, Candy.
4. **Actions** — *Pulse it* (or press `Space`), *Shuffle*, *Explode/Implode*, *Save PNG*.

Drag to rotate, scroll to zoom, hover any word to highlight it.

## How it works

- Words are drawn once onto canvas textures (cached per word) and used as always-facing sprites.
- Positions are sampled uniformly inside the classic 2D heart curve
  `x = 16sin³t, y = 13cost − 5cos2t − 2cos3t − cos4t` (point-in-polygon test),
  widened 18%, with depth driven by distance-to-edge — a puffy volume that
  thins at the rim. The heart renders ~16 units wide, filling most of the screen.
- A double-thump heartbeat scales the whole heart; entering, the words fly in
  from a scattered sphere.
