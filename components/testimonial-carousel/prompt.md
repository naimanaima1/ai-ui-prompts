# Testimonial carousel with tab timers

A testimonial section with a tab per customer. Each tab has a thin bar that fills over 6 seconds; then the quote crossfades to the next one. Clicking a tab jumps to it and restarts the timer. It uses the same timer-bar idea as the [feature accordion](../feature-accordion/).

- **Works with:** React plus Tailwind (shadcn-style color names like `muted-foreground`). Paste the spec into Claude, Cursor, v0 or Lovable.
- The company names and quotes are placeholders. Swap in your own.

## Prompt

Build a TestimonialCarousel React component with Tailwind to this spec.

**Layout:** A full-width section (max-w-6xl, centered) with a header row and a card below.
**Header Row:** Left-aligned heading ("Content teams everywhere love [Product].") in bold 2xl/3xl type, with a right-aligned green CTA button ("See all stories") using the accent-green color, rounded-lg, with a hover opacity transition.
**Navigation Tabs:** A horizontal row of equally-spaced buttons (one per testimonial — "Company A", "Company B"). Each tab shows the company name in small semibold text. The active tab's label is full foreground black; inactive tabs are muted-foreground gray, with a 500ms cubic-bezier(0.4, 0, 0.2, 1) color transition between states. Below each tab label is a 2px-tall progress bar on a border-colored track. The active tab's bar fills left-to-right over 6 seconds using transform: scaleX() with transform-origin: left for GPU-accelerated, sub-pixel-smooth animation. Clicking a tab sets it active and resets the timer by bumping a `timerKey` that remounts the bar.
**Card:** A border border-border rounded-xl container, split 50/50 on md: breakpoints into an image half (left, bg-muted placeholder, min-h-[320px]) and a copy half (right). The card has a minHeight of 380px.
**Testimonial Copy (Crossfade):** All testimonials are absolutely positioned within the right half, stacked on top of each other. The active testimonial has opacity: 1 and pointer-events: auto; inactive ones have opacity: 0 and pointer-events: none. The crossfade uses a 700ms cubic-bezier(0.4, 0, 0.2, 1) opacity transition. Each testimonial contains:
- Company name in uppercase, tracked-wide, extra-small, bold, muted text
- A blockquote in lg/xl semibold foreground text with relaxed leading, wrapped in curly quotes
- A thin 48px horizontal divider line
- Author name in medium-weight foreground, followed by their title in normal-weight muted text
**Auto-rotation:** A setInterval fires every 6 seconds, advancing activeIndex modulo the testimonial count and bumping timerKey to restart the progress bar animation. Manual clicks override and reset the cycle.
**Responsive:** Stacks vertically on small screens (flex-col), goes side-by-side on md: (flex-row). Padding scales from p-8 to md:p-12.
