# THEME: Portfolio Dev Full-Stack
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber; minimal, professional 2020s developer aesthetic; dark & cyan personal brand
- brand: English realistic developer portfolio copy (real projects; React, Node, PostgreSQL stacks; named client/peer testimonials; priced tiers with features; no lorem ipsum)

## TOKENS
- light: bg `#fefefe` (never `#ffffff`), text `#333333`; `@media (prefers-color-scheme: light)` + `.light` override; contrast-paired
- dark: default dark-first; `--primary: #00BCD4`; `--secondary`; `--bg-primary: #1A1A1A`; `--bg-secondary: #000000`; `--text-primary: #FFFFFF`; `--text-secondary: #E0E0E0`; `--text-success`; `--text-error`; `--border-default: #333333`; `--border-error`; `--border-success`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm`; `--shadow-md: 0 2px 10px rgba(0,0,0,0.3)`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `JetBrains Mono` (`--font-mono`, headings/code); `Inter` (`--font-base`, body) via Google Fonts `<link>`
- scale: fluid `clamp()` type; breakpoints `480px`/`768px`/`1024px`; desktop 2-col layout collapsing `<768px`
- icons: Google Material Symbols only; raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: primary CTA `--primary` (`#00BCD4`) on dark bg; `.btn-danger` distinct in both themes; active `scale(0.97)`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-md`; hover `translateY(-2px)` + shadow shift; `:focus-within` `--primary` border; links/cards hover animated underline (`0` to `100%` width pseudo-element) + soft scale
- other: `.badge` tech-stack pills (`1px solid var(--border-default)`, `JetBrains Mono`, cyan text, no fill); fixed utilities `.btn`, `.card`, `.badge`, `.section`, `.container` (strict BEM); flex defaults `align-items: center`; CSS Grid for galleries

## SECTIONS
- header: semantic nav + theme toggle
- hero: 2-col desktop; left: name, "Full-Stack Developer" role, bio, primary + secondary CTA; right: code-block card or terminal mock with token-colored syntax spans
- features: 3 cards (CSS Grid) with bordered pill tech-stack badges
- how_it_works: 3 steps
- testimonials: CSS Grid gallery with realistic names and roles
- pricing: 3 tiers; middle tier "Most Popular" via text label, `--primary` border, and slight elevation
- faq: accordion with `max-height`/grid transition, icon rotation, and border highlight
- cta: Final CTA with optional flex email input (cyan focus ring, `--border-error`/success states)
- footer: links (`Projects`, `Blog`, `GitHub`, `LinkedIn`, `Contact`) + copyright

## DO / DONT
- do: enforce `#1A1A1A`/`#FFFFFF` and `#fefefe`/`#333333` contrast; verify `#00BCD4` on `#1A1A1A`; pair text/icon/border cues on all states
- dont: no `#ffffff` light bg, raw inline SVGs, local icon files, `.badge` background fill, lorem ipsum, or mixed naming
