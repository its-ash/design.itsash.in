# THEME: Hyperrealism UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2008-2013 realistic skeuomorphism (Korg iMS-20 synth, early podcast/voice-memo apps); machined-metal panels, recessed input wells, inset LED glows, brushed-metal textures, stacked bevel shadows, tactile knobs, dials, switches, VU meters, corner screws
- brand: Invent one coherent tactile audio workstation or analog-style podcast studio app with name, tagline, and voice; all English copy (zero lorem ipsum)

## TOKENS
- dark: DEFAULT theme in `:root`: `--color-bg: #2a2a2c`; `--color-surface: #38383b`; `--color-surface-strong: #46464a`; `--color-border: #1c1c1e`; `--color-text: #f5f5f2`; `--color-text-muted: #b8b8b4`; `--color-primary: #3ea6ff`; `--color-accent: #ffb238`; `--color-highlight: rgba(255,255,255,0.22)`; `--text-success: #4cd97b`; `--text-error: #ff6b6b`; `--border-success: #4cd97b`; `--border-error: #ff6b6b`; aliases `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`; textures `--brushed-metal: repeating-linear-gradient(180deg, #3a3a3d 0px, #3d3d40 1px, #363638 2px)` and `--led-glow: 0 0 6px 2px color-mix(in srgb, var(--color-primary) 70%, transparent)`
- light: mandatory via `.light` and `@media (prefers-color-scheme: light)` (brushed aluminum / cream plastic early podcast-app mood): `--color-bg: #e9e9e5`, `--color-surface: #f1f1ec`, `--color-surface-strong: #dcdcd6`, `--color-border: #b4b4ae`, `--color-text: #1c1c1e`, `--color-text-muted: #55555a`, contrast-darkened `--color-primary` (e.g., `#1f7ae0`), text-safe amber accent, lighter `--color-highlight`, light `--brushed-metal`, softened inset shades in `--shadow-*`; `#fefefe` max, never `#ffffff`; `localStorage` persistence with `prefers-color-scheme` fallback
- shape: `--radius-sm: 6px`, `--radius-md: 10px`, `--radius-lg: 16px`, `--radius-pill: 999px`; `--shadow-sm: 0 1px 1px rgba(0,0,0,0.5), inset 0 1px 0 var(--color-highlight)`; `--shadow-md: 0 4px 10px rgba(0,0,0,0.55), inset 0 1px 0 var(--color-highlight), inset 0 -2px 4px rgba(0,0,0,0.35)`; `--shadow-lg: 0 12px 28px rgba(0,0,0,0.6), inset 0 1px 0 var(--color-highlight), inset 0 -3px 6px rgba(0,0,0,0.4)`; space `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`, `--spacing-gap: var(--space-4)`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`, `--transition-fast: 120ms`, `--transition-normal: 240ms`; `prefers-reduced-motion: reduce` disables spinners, shimmer, LED pulses, knob idle motion, and smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-sans: 'Inter', 'Helvetica Neue', Helvetica, Arial, sans-serif` (body; Google Font first, Helvetica Neue fallback only), `--font-display: 'Saira Condensed', 'Futura', sans-serif` (or `Oswald`, headings), `--font-mono: 'Roboto Mono', ui-monospace, 'Menlo', monospace` (LCD/LED readouts)
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`
- icons: Google Material Symbols via `<link>` (`expand_more`); all skeuomorphic hardware (knobs, dials, switches, sliders, LEDs, VU meters, corner screws) built in pure CSS only, never SVG

## COMPONENT OVERRIDES
- btn: Brushed-metal bg, `--shadow-md`, `--radius-md`; hover shifts to `--shadow-lg`; focus `outline: 2px solid var(--color-primary); outline-offset: 2px`; active `translateY(1px)` collapsing shadow to `--shadow-sm` (depresses into panel); `.btn--primary` (blue gradient `#57b6ff` to `#2f8fe0`, dark text `#06182a`, LED glow), `.btn--danger` (red anodized, distinct both themes), optional `.btn--ghost`
- card: Brushed-metal panel, `--radius-lg`, `--shadow-md`, `--space-6` padding; `focus-within` primary tint + subtle LED glow; decorative corner screws/rivets via `::before`/`::after`; `.card--featured` amber LED-lit border and/or `.badge` "Most Popular"
- other: `.nav`, `.input`, `.badge` keep brushed-metal + stacked bevel motif; `.input` styled as physically recessed well (inset shadows, never flat) with LED glow ring on `:focus`; `.faq__item` + `<button class="faq__question">` (`aria-expanded`, `aria-controls`, rotating `expand_more`, opening one closes others); `.pricing__toggle` physical switch (`role="switch"`, `aria-checked`, `aria-live` price announcement)

## SECTIONS
- header: `.nav` with brand mark, smooth-scroll anchor links, skeuomorphic physical switch theme toggle (`aria-pressed`, `aria-label` "Switch to light theme" / "Switch to dark theme"); mobile menu/wrap (`--z-dropdown`)
- hero: Headline, subcopy, primary + secondary CTAs, pure CSS skeuomorphic device panel (`aria-hidden="true"`) with knobs, sliders, LEDs, `--font-mono` LCD readout, subtle idle LED pulse and VU-meter motion
- features: 3 brushed-metal cards
- how_it_works: 3 steps
- testimonials: Card panels with pure CSS circle initials avatars (no external images)
- pricing: 3 tiers with `.pricing__toggle` monthly/yearly switch and `.card--featured` middle tier
- faq: Single-open accordion via `.faq__item` / `.faq__question`
- cta: Final CTA with recessed email `.input-group` (`.input-group__error` `aria-live="polite"`)
- footer: Secondary link groups, Material Symbol social icons, copyright

## DO / DONT
- do: Enforce contrast pairing in both dark (default) and light themes; repeat brushed-metal + top-highlight/bottom-shade bevel across nav, cards, buttons; zero horizontal overflow down to 320px; mark decorative hardware `aria-hidden="true"` and make interactive hardware keyboard-operable
- dont: Never use SVG for hardware (knobs, dials, switches, LEDs, VU meters, screws); never use flat inputs; never use pure `#ffffff`; never list Helvetica before Google Fonts
