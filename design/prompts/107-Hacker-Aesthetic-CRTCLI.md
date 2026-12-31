# THEME: Hacker Aesthetic CRT/CLI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark tech and cyber retro-tech terminal UI; CRT monitor scanlines, phosphor green on black, ASCII art, CLI prompts (`$ command`, "ACCESS GRANTED", "Initialize"), binary rain streams, digital noise; recurring `border-left: 5px solid var(--primary)` on panels/quotes/steps and `text-shadow: 2px 2px 4px var(--glow)` on headings/prompts
- brand: one consistent invented fictional product/brand name and realistic English CLI/hacker copy; no stubs, no TODOs

## TOKENS
- light: none (Dark-Only theme; never build a light palette; never use `#FFFFFF` as background; use `#fefefe` only if near-white ever needed)
- dark: `:root`, `.dark`, `@media (prefers-color-scheme: dark)`: `--bg-primary`: `#050505`; `--bg-secondary`: `#111111` (panels, cards, modal, header); `--primary`: `#2CFF56` (phosphor green, brand, buttons, borders, glow); `--secondary`: `#FFB200` (amber accent, highlights, featured tier, focus rings); `--text-primary`: `#2CFF56`; `--text-secondary`: `rgba(44,255,86,0.72)` (verify WCAG AA >= 4.5:1 on `#050505` and `#111111`); `--text-success`: `#2CFF56`; `--text-error`: `#FF3333`; `--text-cursor`: `#FFFFFF` (blinking cursor/highlights only, never bg); `--border-default`: `rgba(44,255,86,0.35)`; `--border-error`: `#FF3333`; `--border-success`: `#2CFF56`; `--glow`: `#00FF00`; `--glow-soft`: `rgba(0,255,0,0.35)`; modal backdrop `rgba(5,5,5,0.85)`; primary button inverts `#2CFF56` bg + `#050505` text
- shape: `--radius-sm`: `2px`, `--radius-md`: `4px`, `--radius-lg`: `6px` (sharp terminal geometry); `--shadow-sm`/`--shadow-md`: green-tinted glow box-shadows; `--spacing-gap`: `1.5rem`; `--z-crt`: 900 (above content, below interactive layers), `--z-dropdown`: 1000, `--z-modal`: 2000, `--z-toast`: 3000; signature `border-left: 5px solid var(--primary)` on steps/quotes/panels
- motion: `--transition-fast`: `120ms`, `--transition-normal`: `250ms`, `--ease-standard`: `cubic-bezier(0.4,0,0.2,1)`; `steps()` for blinking cursor and decorative animations; visible FX toggle (CRT effects ON/OFF, replaces light/dark toggle) persisted in `localStorage` with `aria-pressed`/`aria-label`, defaulting from `prefers-reduced-motion`; reduced-motion disables rain, flicker, shimmer, typewriter, and converts modal power-on to simple fade

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base`: `'VT323', monospace` (base size >= 18-20px since VT323 renders small); optional `--font-alt`: `'Share Tech Mono', monospace` for dense body copy
- scale: base >= 18-20px; `<pre>` ASCII art scaled with viewport-relative font sizes to prevent horizontal overflow at >= 320px, paired with `sr-only` accessible descriptions
- icons: Google Material Symbols Sharp style only (pixel-art flavor); raw inline SVGs and local icon files forbidden (ASCII `<pre>` art permitted as typography)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`#2CFF56` bg, `#050505` text), `.btn--ghost` (transparent, green border/text), `.btn--danger` (`#FF3333`); terminal bracketed labels via `::before`/`::after` allowed; amber focus ring `outline: 2px solid var(--secondary); outline-offset: 2px`
- card: `.card`, `.card--terminal`, `.card--featured`; `#111111` bg, 1px `rgba(44,255,86,0.35)` border, optional `~/path` title bar, `translateY(-2px)` + intensified green glow shadow on hover; `.skeleton` boot sequence <= 600ms (instant under reduced motion)
- other: `.input-group` monospace with CSS prompt prefix and `var(--text-cursor)` caret; `.modal` ("Request Access") CRT power-on opening expanding from horizontal line (fade on reduced motion); `::selection` green-on-black inversion; themed scrollbar; `body::after` fixed scanlines via `repeating-linear-gradient` (`pointer-events: none`, `--z-crt`), CRT opacity flicker, CSS-only animated gradient static noise; fixed `<canvas aria-hidden="true">` binary rain (`0`/`1` in `--primary`, DPR-aware, pauses on `visibilitychange`, off/static when FX off or reduced motion)

## SECTIONS
- header: skip-to-content link; slim sticky header with ASCII/text logo, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), and FX toggle (`aria-pressed`/`aria-label`)
- hero: full-viewport terminal scene behind binary rain canvas and under scanline overlay; `<pre>` ASCII brand banner (`sr-only` desc); typewriter command `<h1>` (full text in accessibility tree via `sr-only` + `aria-hidden` animated span); subheadline; primary CTA (opens Request Access modal) + ghost secondary CTA (anchors to Features); boot-log status lines; blinking block cursor
- features: 3 equal-height terminal-window cards with `~/path` title bar, Sharp Material Symbol, title, description
- how_it_works: 3 numbered command steps (`$ step-01 ...`), `border-left: 5px solid var(--primary)`, CSS connector line or ASCII arrows
- testimonials: 3 IRC/terminal chat-log quotes in `<figure>/<blockquote>/<figcaption>`, author handle + role, Material Symbol avatar in pixel-style frame
- pricing: 3 terminal panels; middle `.card--featured` with `--secondary` `#FFB200` amber accents + "RECOMMENDED" badge; Material Symbol checkmarks; each CTA opens Request Access modal
- faq: 5-6 shell-prompt accordion items with rotating Material Symbol chevron
- cta: large prompt panel with headline, terminal email capture form with inline validation (`aria-live`), submit button exercising loading -> "ACCESS GRANTED" / error
- footer: `man`-page/directory listing of secondary links (Docs, Source/GitHub, Community/X, Privacy, Terms, Status), Material Symbol social icons with `aria-label`, copyright, version/uptime status line

## DO / DONT
- do: BEM for custom components with Tailwind utilities for layout only; `text-shadow: 2px 2px 4px var(--glow)` on headings/prompts/accents; `border-left: 5px solid var(--primary)` on steps/quotes/panels; gate all CRT/rain/flicker/typewriter FX via FX toggle + `prefers-reduced-motion`; keep VT323 base >= 18-20px and scale `<pre>` ASCII blocks cleanly >= 320px
- dont: never build a light palette; never use `#FFFFFF` as a background; never put `--glow` text-shadow on body paragraphs (use `--glow-soft` where needed); never omit `sr-only` accessible text on ASCII `<pre>` or typewriter `<h1>`; never use raw inline SVGs
