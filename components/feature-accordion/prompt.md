# Feature accordion with timer bars

An auto-rotating accordion: four items, one open at a time, each with a thin bar that fills over 6 seconds before the next item opens. Clicking an item opens it and restarts the timer.

![The accordion opening item by item as each timer bar fills (timer sped up for the GIF)](demo.gif)

- **Demo:** open [`index.html`](index.html) in a browser. No build step.
- **Works with:** any AI coding tool (Claude, Cursor, v0, Lovable). Paste a prompt below.

## Version 2 (use this one)

Version 2 swaps the `max-height` trick for a CSS Grid `0fr` to `1fr` expansion, staggers the text in, and animates the bar with `transform: scaleX()` so it stays smooth on the GPU.

Build an auto-rotating feature accordion component. It has 4 text items stacked vertically. Each item shows a bold title. The active item also reveals a description paragraph below the title with a high-performance layout expansion (using CSS Grid 0fr to 1fr) instead of max-height.
The motion should be choreographed as follows:
- The Curve: The expansion should use a 0.8s duration with a dramatic cubic-bezier(0.4, 0, 0.2, 1) curve to ensure the movement feels snappy yet weighted.
- The Stagger: To add depth, the description text should stagger its entrance with a 0.2s delay, fading in while simultaneously translating upwards by 10px to meet the expanding container.
- The Progress Bar: Below each item is a thin horizontal progress bar. The active item's bar fills left-to-right over 6 seconds. To ensure sub-pixel smoothness, animate the transform: scaleX() property rather than width to keep the rendering on the GPU.
Inactive titles are muted gray, active titles are full black, with a smooth color transition. Clicking any item makes it active, resets the timer, and triggers the sequence. Keep it minimal — no images, no card, just the accordion with timer bars, centered on the page.

## Version 1

The first take. It works, but `max-height` transitions can stutter and the timing is less exact.

Build an auto-rotating feature accordion component. It has 4 text items stacked vertically. Each item shows a bold title. The active item also reveals a description paragraph below the title with a smooth expand animation. Below each item is a thin horizontal progress bar — the active item's bar fills left-to-right over 6 seconds to show the timer, then it advances to the next item and repeats. Clicking any item makes it active and resets the timer. The description expands with a slow max-height transition (1.4s cubic-bezier) and the text fades in with a slight delay. Inactive titles are muted gray, active titles are full black, with a smooth color transition. The progress bar uses a CSS keyframe animation that fills from 0% to 100% width over 6 seconds. Keep it minimal — no images, no card, just the accordion with timer bars, centered on the page.

## What changed between versions, and why

| | Version 1 | Version 2 |
|---|---|---|
| Expansion | `max-height`, 1.4s | CSS Grid rows `0fr` to `1fr`, 0.8s. Grid animates to the content's real height, so there's no guessed max-height and no lag at the end. |
| Easing | cubic-bezier, unspecified | `cubic-bezier(0.4, 0, 0.2, 1)`, snappy at the start and settled at the end. |
| Text entrance | Fade with a delay | Fade plus a 10px rise, 0.2s after the container starts opening, so the text meets the box instead of popping in. |
| Progress bar | Animates `width` | Animates `transform: scaleX()`, which the browser can hand to the GPU, so it doesn't repaint every frame. |
