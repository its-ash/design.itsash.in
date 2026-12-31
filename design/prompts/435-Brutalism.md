# THEME: Brutalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Raw, stark, anti-design Brutalism; thick borders, hard offset shadows, instant state switches (zero transitions), intentional overlaps, raw index markers (`[ 01 ]`, `///`, `>>>`).
- brand: Loud, blunt, anti-marketing English copy ("NO GRADIENTS. NO MERCY."); real copy in all sections, no lorem ipsum.

## TOKENS
- light: `--primary: #000000`; `--secondary: #FFFFFF`; `--bg-primary: #fefefe` (pure `#FFFFFF` reserved for blocks/borders); `--bg-secondary`; `--text-primary`; `--text-secondary`; `--text-success: #00FF00`; `--text-error: #FF0000`; `--border-default`; `--border-error`; `--border-success`; accents `--accent-neon-green: #00FF00`, `--accent-hot-pink: #FF00FF`, `--accent-electric-blue: #0000FF`, `--accent-yellow: #FFFF00`, `--accent-grey: #808080`, `--accent-bright-red`.
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `--bg-primary: #000000`; `--text-primary: #FFFFFF`; borders flip to white; hard shadows become white/black offset blocks.
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--shadow-sm` / `--shadow-md` hard offset only (`8px 8px 0 #000000`); `3px-5px solid` borders; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`.
- motion: `--transition-fast: none`; `--transition-normal: none`; `--ease-standard: none` (all transitions disabled, instant switches only); `prefers-reduced-motion` disables loading spinner animation and marquee/blink effects.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts monospace (`Space Mono` or `IBM Plex Mono`) bound to `--font-base`; fallback `'Courier New', monospace, system-ui`.
- scale: `font-weight: 900`, `text-transform: uppercase` on headings and buttons; hero `clamp(2rem, 8vw, 10rem)` with tight/negative letter-spacing.
- icons: Google Material Symbols only (`+`/`-` in FAQ, pricing checks, modal close, empty state); theme toggle uses bordered monospace label (`MODE: LIGHT` / `MODE: DARK`).

## COMPONENT OVERRIDES
- btn: weight 900 uppercase, 3px border, hard shadow; instant hover (inverts black/white or fills accent, shrinks shadow offset, no transition); focus `4px` offset `--accent-electric-blue` outline; active `translate(4px, 4px)` with shadow removed instantly; loading rotating CSS bordered square or Material Symbol; `.btn-danger` uses `--accent-bright-red`.
- card: `--bg-secondary`, 4px border, hard shadow; instant hover shadow-shift + `translateY(-2px)`; focus-within border shifts to accent; skeleton blinking (`steps` timing) grey block; empty state Material Symbol + guidance in bordered block.
- other: `.input-group` 4px accent focus ring, neon green valid border + check icon, `--border-error` invalid; `<details>`/`<summary>` FAQ with thick borders and instant toggle; modal 90% opacity solid black backdrop with instant visibility toggle.

## SECTIONS
- header: sticky bar, thick bottom border, monospace logo, nav links, bordered monospace theme toggle (`MODE: LIGHT` / `MODE: DARK`); instant mobile stacked/bordered menu.
- hero: full-viewport (`#fefefe` light / `#000000` dark), `clamp(2rem, 8vw, 10rem)` weight-900 uppercase headline, 1 accent word (neon green or hot pink), bordered sub-line, 2 CTAs (filled + outlined), plus overlapping element using `mix-blend-mode: difference` (simplified on mobile).
- features: 3 cards (flex row -> col), thick border, hard shadow, large Material Symbol, `[ 01 ]` index label, uppercase heading, body.
- how_it_works: 3 numbered steps with oversized 900-weight numerals, connected by visible border lines, alternating black/white blocks.
- testimonials: 3+ quote blocks with monospace names/roles; 1 intentionally rotated (`rotate(-1deg)`) or overlapping section edge.
- pricing: 3 tiers; middle tier emphasized (inverted colors, larger border, "MOST RAW" badge); oversized price, Material Symbol checks, CTA.
- faq: native `<details>`/`<summary>`, thick borders, `+`/`-` Material Symbol, instant toggle.
- cta: full-width inverted block (black on light, white-on-black on dark) with massive headline and 1 loud button.
- footer: thick top border, secondary link columns, monospace copyright, repeating decorative strip (`BRUTAL /// BRUTAL /// BRUTAL`).

## DO / DONT
- do: plain hand-written CSS (no Tailwind); 4px solid section rules; mismatched column widths; brief CSS comments justifying `align-items` exceptions and broken layout choices; `script.js` scoped to theme toggle, mobile nav, newsletter validation, FAQ aria, and button loading demo; BEM recommended.
- dont: any `transition` duration, rounded corners, blur, soft shadows, or gradients; yellow text on white; mobile horizontal overflow from overlaps; inline SVGs or local icons.
