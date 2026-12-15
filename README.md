# ai-ui-prompts

**ai-ui-prompts is a set of tested prompts, with working code where it helps, for building polished, animated UI with AI coding tools.**

![The feature accordion: each item opens in turn while a thin timer bar fills underneath](components/feature-accordion/demo.gif)

Most AI-made UI looks the same because the prompts are vague. These prompts name the exact easing curve, timing, layout trick and fallback, so Claude, Cursor, v0 or Lovable builds the component right on the first try. Where a first prompt fell short, the folder keeps both versions and says what changed and why, so you can learn the pattern, not just copy it.

## What's here

| Folder | What you get | Code |
|---|---|---|
| [Feature accordion](components/feature-accordion/) | Auto-rotating accordion with a 6-second timer bar under each item. Two prompt versions, plus what changed. | [Live demo file](components/feature-accordion/index.html), plain HTML, CSS and JS |
| [Luxury hero](components/hero-oasis/) | Full-screen hero with a frosted-glass pill nav and dropdowns. A base prompt and a refined "Apple-standard" pass. | Prompt only |
| [Testimonial carousel](components/testimonial-carousel/) | Tabbed testimonials with timer bars and a crossfade. | Prompt only (React plus Tailwind) |
| [Apple-style product page](page-frameworks/apple-style-product-page.md) | A full product-page prompt, then a reusable framework for any SaaS product. | Prompt only |

## How to use a prompt

1. Open the component's `prompt.md` and copy the prompt.
2. Paste it into your AI coding tool and ask it to build the component.
3. Change the copy, colors and timing to fit your product.

To see the accordion without any tools, download [`index.html`](components/feature-accordion/index.html) and open it in a browser.

## The ideas these share

- **Ease, don't snap.** Almost everything uses `cubic-bezier(0.4, 0, 0.2, 1)`: quick to start, soft to land.
- **Animate on the GPU.** Progress bars use `transform: scaleX()`, not `width`, so they stay smooth.
- **Animate to real height.** The accordion opens with CSS Grid rows (`0fr` to `1fr`) instead of guessing a `max-height`.
- **Stagger the parts.** Text arrives a beat after its container, so the motion reads as one movement.
- **Respect the user.** The demo works with a keyboard and turns its motion down for people who ask their system for less.

## What's next

- Working code for the hero and the carousel, next to their prompts.
- A short screen recording of each component in the README.

Made by [naimanaima1](https://github.com/naimanaima1). Related: [ux-copy-mcp](https://github.com/naimanaima1/ux-copy-mcp) checks the words on these components.

## License

MIT. See [LICENSE](LICENSE).
