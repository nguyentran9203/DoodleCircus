# 🎪 Doodle Circus

A kid-friendly drawing app that **teaches children how to draw** step by step — and then makes their drawing **come to life** with a lightweight computer-vision pass.

Everything runs in a single `index.html` file. No build tools, no dependencies, no server.

## ✨ Features

- **Circus-themed UI** — big-top stripes, bunting flags, chunky crayon buttons, and Coach Bobo the clown giving instructions.
- **Guided lessons** — follow dashed tracing guides, one step at a time:
  - 🐟 **Fish** (body → tail → face → fins → bubbles & waves)
  - 🦉 **Owl** (tummy → eyes → beak → wings & ear tufts → branch & moon)
- **Free Draw mode** — 10 crayons, 3 brush sizes, eraser, undo, and clear.
- **✨ Bring it to Life!** — a "magic eye" scans the canvas pixels, detects the drawing's bounding box, lifts it off the page as a sprite, and animates it in a themed scene:
  - The fish **swims** through an underwater world with bubbles, seaweed, and light rays.
  - The owl **bobs and hoots** on a branch under a twinkling night sky.
  - Free doodles take a bow in the circus ring under a confetti spotlight.
- Works with **mouse, touch, and stylus** (Pointer Events), responsive down to phones, and respects `prefers-reduced-motion`.

## 🚀 Run it

Just open the file:

```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or serve it locally:

```bash
npx serve .
```

## 🧠 How "come to life" works

When the magic button is pressed, the app runs a small computer-vision routine on the drawing canvas:

1. `getImageData()` reads the raw pixel buffer.
2. A fast strided scan of the **alpha channel** finds every pixel the child inked.
3. The **bounding box** of the ink is computed and padded.
4. The region is cropped onto an offscreen canvas — that becomes the animated **sprite**.
5. A `requestAnimationFrame` loop composites the sprite into a procedurally drawn scene (water / night / circus) with sine-based motion, flipping, bobbing, and rotation.

This keeps the whole experience offline and instant — no camera, no uploads, no model downloads.

## 🗂 Project structure

```
doodle-circus/
├── index.html   # the entire app (HTML + CSS + JS)
├── README.md
└── LICENSE
```

## 🧩 Extending it

Adding a new lesson is one object in the `LESSONS` map — a name, an emoji, a caption, and a list of steps where each step has a `say` string and a `draw(ctx)` function that paints its tracing guide. Add a matching scene function if you want a custom animation.

## 📄 License

MIT — see [LICENSE](LICENSE).
