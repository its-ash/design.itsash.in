# THEME: VHS / Analog Video
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s-90s home-video analog aesthetic; scanlines/interlacing, cyan/magenta chromatic bleed, tracking distortion, tape warble, grain, REC/timestamp HUD, warm nostalgic degradation.
- brand: Invent ONE coherent fictional product (e.g., VHS digitization & restoration service or retro analog media platform); all English copy; zero external images or JS libraries.

## TOKENS
- dark: Default in `:root`; `--color-bg:#0a0a0f`; `--color-surface:#16161f`; `--color-surface-strong:#1e1e2a`; `--color-border:#3a3a4a`; `--color-text:#f0ece0`; `--color-text-muted:#a3a0ae`; `--color-primary:#ff3b5c`; `--color-accent:#2de2e6`; `--color-tape-yellow:#f5c518`; `--color-on-primary:#0a0a0f`; `--text-success`/`--border-success` (from `#2de2e6`, AA compliant); `--text-error`/`--border-error` (e.g., `#ff5c5c`, AA compliant); aliases `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`; `--chroma-shadow:-1.5px 0 var(--color-accent),1.5px 0 var(--color-primary)`; `--scanlines:repeating-linear-gradient(0deg,rgba(255,255,255,.05) 0 1px,transparent 1px 3px)`; `--tape-grain:radial-gradient(ellipse at 50% 0%,rgba(255,255,255,.06),transparent 70%)`.
- light: `.light` on `<html>` ("daylight dub / faded tape label"); warm off-white bg (`#fefefe` or `#f0ece0` paper tones, never `#ffffff`), dark ink `#1a1a22` family, surfaces 1 step darker than bg, visible borders; flipped `--color-on-primary`; dark `--scanlines` (`rgba(0,0,0,0.05)`-`0.08`), adjusted `--tape-grain` and `--chroma-shadow` ghosts; `localStorage` key `vhs-theme` (`prefers-color-scheme` fallback, else dark).
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:6px`; `--radius-pill:999px`; `--shadow-sm:0 2px 6px rgba(0,0,0,.5)`; `--shadow-md:0 6px 18px rgba(0,0,0,.55)`; `--shadow-lg:0 12px 32px rgba(0,0,0,.6)`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--spacing-gap:var(--space-4)`; `--z-dropdown:100`; `--z-modal:400`; `--z-toast:500`.
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:steps(6,end)` (signature mechanical micro-interactions); `--ease-smooth:cubic-bezier(0.4,0,0.2,1)` (large fades); `prefers-reduced-motion` disables tracking sweeps, tape warble, grain flicker, REC blink, shimmer, spinner motion, and smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-sans`/`--font-base`: `'Inter','Helvetica Neue',Arial,sans-serif`; `--font-display`: `'VT323','Courier New',monospace` (Google substitute for VCR OSD Mono); `--font-mono`: `'VT323','Share Tech Mono','Courier New',ui-monospace,monospace`.
- scale: `--text-xs:.75rem`; `--text-sm:.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`.
- icons: Google Material Symbols only (features, FAQ chevrons, theme toggle, form validation, footer/social, eject, status); no inline SVGs, local icons, or emoji-as-icons.

## COMPONENT OVERRIDES
- btn: `.btn` (`600 var(--text-base)/1 var(--font-display)`, `--color-surface-strong` bg, `1px solid var(--color-border)`, `--radius-sm`, `--shadow-sm`); hover `translateX(1px)`, `--chroma-shadow`, `border-color:var(--color-accent)`; active `translateX(0) scale(0.97)`; focus `2px solid var(--color-accent)`; `.btn--primary` uses `--color-primary` bg and `--color-on-primary` text; `.btn-danger` distinct in both themes.
- card: `.card` (`--color-surface` bg, `1px solid var(--color-border)`, `--radius-md`, `--shadow-md`, `--scanlines` overlay); `h3` uses `--chroma-shadow`.
- other: Plain custom CSS (order: tokens->base->components->sections->themes->animations->reduced-motion); BEM only (`block__element--modifier`); 1100-1200px max container; `.input` (`--font-mono`, `--color-surface-strong` bg, focus `box-shadow:0 0 0 2px color-mix(in srgb,var(--color-accent) 35%,transparent)`); `.badge` (`700 var(--text-xs) var(--font-display)`, `--radius-pill`, `--color-primary` bg, `--color-on-primary` text).

## SECTIONS
- header: `.nav` (`--color-surface`, `border-bottom:2px solid var(--color-primary)`, `--scanlines`); wordmark in `--font-display` with `--chroma-shadow`; section links; Material Symbol theme toggle (`Switch to light theme` / `Switch to dark theme`); primary CTA; mobile menu panel at `--z-dropdown`.
- hero: Near-full-viewport centered column on `--color-bg` + `--tape-grain` + `--scanlines`; `.badge` eyebrow; `<h1>` in `--font-display` with `--chroma-shadow` and `<=2px` stepped tape-warble; supporting copy; `.btn--primary` + `.btn`; decorative corner HUD (`aria-hidden="true"`, `pointer-events:none`, `--font-mono`, blinking REC dot paired with `REC` text + live `script.js` timestamp e.g. `PM 11:58 12.24.87` + `SP/LP` label, hidden/repositioned on small viewports if overlapping); fixed pseudo-element tracking-error band sweeping every 8-14s over ~700ms.
- features: Display heading (`--chroma-shadow`) + 3 equal-height `.card` articles (stretch exception); Material Symbol icon (`--color-accent` or `--color-tape-yellow`), `<h3>`, description, `Learn more` link demonstrating `:focus-within`.
- how_it_works: 3 steps styled as tape-counter tracks (`TRACK 01/02/03` or `COUNTER 0001` in `--font-mono`), title, text, desktop connector borders.
- testimonials: 3 tape-label cards with quote, mono credits (`name / role`), `.badge` (e.g., `VERIFIED PLAYBACK`), `--color-tape-yellow` accents.
- pricing: 3 tiers; middle tier highlighted (`.badge` `BEST VALUE` in `--color-tape-yellow`, accent border, `--shadow-lg`, slightly larger on desktop); display name, large mono price, feature list with Material check icons, `.btn--primary` on highlighted tier; CTAs scroll to Final CTA form.
- faq: Accessible ARIA accordion (`<h3>` > `<button class="faq__trigger">` + `role="region"`), 6+ substantive Q&As, rotating Material chevron, consistent initial state.
- cta: `--color-surface-strong` band with `--scanlines`, display heading (`--chroma-shadow`), email `.input-group` with full validation state machine and `aria-live` feedback.
- footer: Flex columns on mobile, brand + 1-line summary, 2-3 secondary anchor link groups, Material Symbol social icons, mono copyright, decorative `EJECT` tape legend with Material eject icon; muted text AA compliant.

## DO / DONT
- do: Limit `--chroma-shadow` (`<=2px` offset) to headings/labels/badges/wordmark; pair REC dot with `REC` text; tokenize `--color-on-primary`; redefine `--scanlines`/`--tape-grain`/`--chroma-shadow` in `.light`.
- dont: Apply chromatic bleed to body copy; load VCR OSD Mono from non-Google sources; hardcode hexes in component rules; use SVGs, external images, or JS libraries.
