# Luxury hero with a glass nav

A full-screen hero for a made-up luxury home builder, "Oasis": a big photo, a frosted-glass pill nav with dropdowns, an editorial headline and two buttons. There are two prompts: the base spec, and a refined pass that fixes what the first one gets wrong.

- **Works with:** any AI coding tool that writes Tailwind (Claude, Cursor, v0, Lovable).
- **Fonts:** Mulish and Playfair Display, both free on Google Fonts.

## Base prompt

Create a full-viewport hero landing page for a luxury home builder called "Oasis" with these exact specifications:
Background: Full-bleed background image covering the entire viewport with a dark overlay (hsla(0,0%,0%,0.3)) for text contrast.
Logo: "Oasis" in the top-left corner, using Playfair Display italic at white, sized at text-xl on mobile and text-2xl on desktop. Left-aligned on all screen sizes.
Navigation: A glassmorphic floating pill-shaped navbar, fixed and horizontally centered on desktop. Uses a translucent white background (hsla(0,0%,100%,0.1)), backdrop-blur-md, rounded-full, with a subtle white border (hsla(0,0%,100%,0.2)). Nav items are Mulish, uppercase, 0.75rem, semibold, 0.05em letter-spacing. Items with submenus expand on hover (desktop) with an animated dropdown panel using the same glassmorphic style. On mobile, replace with a glassmorphic hamburger button (top-right), opening an accordion-style dropdown panel.
Hero content: Positioned at the bottom of the viewport on desktop (justify-end, pb-20), centered vertically on mobile (justify-center). Left-aligned on desktop, center-aligned on mobile. Max-width 2xl.
- Headline: Mulish bold, clamp(3rem, 8vw, 3.75rem), -0.02em tracking, leading-[1.05], text-wrap: balance. Text: "Luxury builds that make your dream a home." — where "dream" is Playfair Display italic at normal weight.
- Body: Mulish regular, text-lg, 80% white opacity, max-w-md, text-wrap: pretty. Text: "Serving the Miami area for 25 years with luxury home builds and remodeling. Where architectural vision meets master craftsmanship."
- Two CTA buttons side by side, centered on mobile, left-aligned on desktop:
   1. "Build Your Home" — solid white background, black text, bold uppercase, rounded-[4px]
   2. "See Work" — glassmorphic style matching the nav (translucent bg, backdrop-blur, white border), rounded-[4px]
Layout rules: The entire hero must fill exactly one viewport height (min-h-svh). Content below must never be visible above the fold. Add enough top padding (pt-24 md:pt-28) so the nav never overlaps hero content even when dropdowns are open. On mobile, add a spacer between the logo and content to push the hero text toward center.
Design system: Dark background (hsl(0,0%,8%)), white foreground (hsl(0,0%,98%)). Fonts: Mulish (headlines/UI) + Playfair Display (logo/accents). All interactive transitions use cubic-bezier(0.2, 0, 0, 1).

## Refined prompt ("Apple-standard")

Run this after the base prompt, in the same chat, to raise the polish. It replaces top padding with layering, tightens the type, and makes the nav feel like one physical object.

- **Background & Composition:** Create a full-bleed hero experience for "Oasis." The background is a high-resolution architectural shot with a progressive vignette overlay (heavier at the bottom) to naturally cradle the hero text. The container is a strict 100vh (using svh for mobile) with overflow: hidden.

**The Navigation (The "Sticky" Fix):**

- **The Pill:** A centered, glassmorphic floating navbar. Instead of just backdrop-blur, use backdrop-blur-2xl and backdrop-saturate-150 for a high-end "liquid" feel.
- **Interaction:** Use Intent-Based Hover. Submenus should have a 0.3s exit delay so they don't disappear instantly. On click, the pill should subtly expand its width to "house" the active dropdown, making the UI feel like a single physical object.
- **Mobile:** The hamburger doesn't just open a list; it triggers a full-screen "Takeover" with a blurred background, keeping the luxury feel consistent.

**Typography & Logo:**

- **Logo:** "Oasis" in Playfair Display Italic. Sized at 40px (desktop) / 32px (mobile) with 0.05em letter-spacing. Position it with generous "Safe Zone" padding (4rem from edges).
- **Headline:** Mulish Bold, using leading-[0.95] (tight leading) to create a sophisticated, "editorial" look. The word "dream" remains Playfair Display Italic but with a slight weight increase to match the visual density of the Mulish bold.

**Hero Content Positioning:**

- **Desktop:** Pin content to the bottom-left using a grid system. Use a "Safe Harbor" padding of pb-24.
- **Mobile:** Center-aligned vertically, but optically adjusted (pushed 5% above the true center) to avoid looking "bottom-heavy."

**The CTA Refinement:**

- **Shape:** Move away from generic rounded-[4px]. Use rounded-full for the "Build Your Home" button to mirror the navbar's pill shape, creating shape harmony.
- **Hover State:** The "See Work" button should not just change color; it should slightly scale (1.02x) and increase its backdrop-blur depth using the cubic-bezier(0.4, 0, 0.2, 1) "Apple Ease."
- **Layout Rule Update:** Instead of "top padding" to avoid overlap, use z-index layering with a "Masking" strategy. The navbar should sit in a "Safe Layer" that dims the background slightly when a dropdown is active, forcing focus onto the navigation.

## What the refined pass changes

| | Base | Refined |
|---|---|---|
| Overlay | Flat 30% black | Vignette, heavier at the bottom, where the text sits |
| Nav glass | `backdrop-blur-md` | `backdrop-blur-2xl` plus `backdrop-saturate-150` |
| Dropdowns | Open on hover | 0.3s exit delay, and the pill widens to hold the open menu |
| Buttons | `rounded-[4px]` | Pill-shaped, to match the nav |
| Avoiding overlap | Extra top padding | A dimmed layer behind the open menu |
| Mobile menu | Accordion list | Full-screen blurred takeover |
