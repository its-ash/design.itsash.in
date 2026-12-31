# THEME: Vaporwave (2010s Channels 80s/90s Consumer Tech)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: neon intense, glitch effects, Greek busts, old computer graphics, dreamy anti-consumerist corporate satire
- brand: original English satirical vaporwave voice (deadpan anti-consumerist, retro-tech references)

## TOKENS
- dark: default / `.dark` & `@media (prefers-color-scheme: dark)`; `--primary: #FF71CE`; `--secondary: #01CDFE`; `--bg-primary: #0D0221`; `--bg-secondary: #1A0B33` (surfaces & retro window chrome); `--text-primary: #AEEFFF`; `--text-secondary: #D9B3FF`; `--text-success: #01CDFE`; `--text-error: #FF00FF`; `--border-default: rgba(185,103,255,0.45)`; `--border-error: #FF00FF`; `--border-success: #01CDFE`; extended `--neon-purple: #B967FF`, `--neon-magenta: #FF00FF`, `--pastel-pink: #FFB3DE`, `--pastel-blue: #AEEFFF`, `--lavender: #D9B3FF`, `--dark-teal: #005F73`, `--gradient-neon: linear-gradient(135deg, #FF71CE, #01CDFE, #B967FF)`
- light: `.light` & `@media (prefers-color-scheme: light)` partial "pastel daydream" variant; `--bg-primary: #FDF0FA` (never `#ffffff`; `#fefefe` only for window "paper" surfaces); `--bg-secondary: #EAF7FF`; `--text-primary: #005F73`; `--text-secondary: #4A2E7A`; neon accents sit on dark surfaces or pair with dark text (e.g. dark violet text on neon pink buttons)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--glow-pink`, `--glow-cyan`, `--spacing-gap`, beveled CSS-only OS window borders; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`, `--z-scanline: 400`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS glitch (`clip-path` inset slices + `translate` jitter via `::before`/`::after` `content: attr(data-text)` in `#FF00FF` & `#01CDFE`); VHS scanlines (`repeating-linear-gradient`, opacity <= 0.12, `pointer-events: none`); `filter: saturate(1.5) hue-rotate()` sparingly; max 3 flashes/sec (never strobe-like); `prefers-reduced-motion` disables/freezes glitch, scanline drift, shimmer, hue-rotate

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `VT323` monospace (`--font-display`, headlines, prices, terminal text, OS chrome; never body paragraphs; >= 1.1rem) & `Cormorant Garamond` serif (`--font-base`, body copy, testimonials, FAQ answers)
- scale: fluid `clamp()`; chromatic aberration `text-shadow: 2px 0 #FF00FF, -2px 0 #01CDFE` & `--gradient-neon` `background-clip: text` on display text only
- icons: Google Material Symbols only; exception: decorative Greek bust/statue inline SVGs allowed solely as `aria-hidden="true"` ornaments; retro Windows/Mac OS chrome built purely in CSS (no images)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost` (terminal-styled in hero), `.btn--danger` (satirical e.g. "DECLINE CONSUMPTION"); VT323 label; neon fill/gradient with paired dark violet text; `--secondary` focus ring
- card: `.card` & retro `.window` variant (CSS-only title bar with VT323 label + `aria-hidden` fake window buttons + beveled border); hover lift + neon glow
- other: Tailwind CDN or custom CSS `@layer`/`@apply` mapped to tokens; BEM naming; `.modal` (satirical retro OS dialog); `.toast` (`aria-live="polite"`, neon-bordered retro window, auto-dismiss); `localStorage` key `vaporwave-theme`

## SECTIONS
- header: sticky Mac System 7 menu bar; VT323 logo (glitch on hover), anchor nav (`scroll-margin-top`), theme toggle (`aria-pressed`, `aria-label`)
- hero: glitch headline (`data-text`) with `--gradient-neon` `background-clip: text` + chromatic aberration; serif subheading; `.btn--primary` + terminal `.btn--ghost`; checkerboard perspective floor (`perspective` + `rotateX`, `overflow: hidden`, masked fade into `--bg-primary`); `aria-hidden` Greek bust SVG; optional retro terminal window with typed lines
- features: 3 retro OS `.window` cards, Material Symbol icon, VT323 title, serif body
- how_it_works: 3 steps as retro install wizard / boot sequence (flex row desktop, column mobile; connectors hidden on mobile)
- testimonials: 3 `.window` quote cards, serif quote, VT323 attribution, Material Symbol or decorative bust avatar
- pricing: 3 satirical tiers; middle tier highlighted with neon gradient border + "MOST CONSUMED" badge; VT323 prices; each CTA opens `.modal` confirmation dialog
- faq: 5-6 `<details>`/`<summary>` items (VT323 summary, rotating Material Symbol chevron on `[open]`)
- cta: neon gradient headline, email `.input-group` with client-side validation, loading state, inline success + `.toast`
- footer: satirical Product/Company/Legal link columns, Material Symbols social icons, copyright, deadpan legal line

## DO / DONT
- do: enforce >= 1.1rem on VT323 and pair pixel display with Cormorant Garamond body; pair dark text on neon/pastel fills; disable/freeze glitch, scanline drift, shimmer, hue-rotate under `prefers-reduced-motion`
- dont: use VT323 for body paragraphs or chromatic aberration on body copy; flash > 3 times/sec; use `#ffffff` in light mode (`#fefefe` only for window paper); use images for OS chrome
