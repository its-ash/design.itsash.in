# THEME: Clowncore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful & Youth; 2019-present chaotic, loud, campy circus/clown maximalism; polka dots, stripes, checkerboard, harlequin patterns, playful-creepy circus motifs, hard offset "clown shadows", primary + rainbow color clash.
- brand: English copy in playful-creepy campy circus voice (e.g., "Step Right Up", "The Greatest Show on the Web"); overrides any source Portuguese note.

## TOKENS
- light: `--color-bg: #fef7e0` (never pure white); `--color-surface: #ffffff` (`#ffffff` reserved strictly for `--color-surface`); `--color-surface-strong: #fff2f8`; `--color-border: #16161d`; `--color-text: #16161d`; `--color-text-muted: #514f5c`; `--color-primary: #ff2d55`; `--color-accent: #ffd400`; `--color-blue: #2f6fed`; `--color-green: #17b26a`; `--polka-dots: radial-gradient(circle, var(--color-primary) 2px, transparent 2.5px)`; `--rainbow-stripe: linear-gradient(90deg, #ff2d55, #ffd400, #17b26a, #2f6fed, #ff2d55)`. Map semantic aliases (`--bg-primary`, `--text-primary`) as needed.
- dark: mandatory dual-mode (`@media (prefers-color-scheme: dark)` and `.dark`, `localStorage` persistence); `--color-bg: #16161d`; `--color-surface: #1f1f28`; `--color-surface-strong: #26262f`; `--color-text: #fef7e0`; `--color-text-muted: #b9b7c4`; keep `--color-primary`, `--color-accent`, `--color-blue`, `--color-green` saturated; hard-offset shadows use light border color for visibility.
- shape: `--radius-sm: 8px`; `--radius-md: 20px`; `--radius-lg: 32px`; `--radius-pill: 999px` (bouncy circus-tent scallops); `--shadow-sm: 3px 3px 0 var(--color-border)`; `--shadow-md: 5px 5px 0 var(--color-border)`; `--shadow-lg: 8px 8px 0 var(--color-border)` (solid, zero blur); `--space-*` scale; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (bouncy); `transition: transform .18s var(--ease-standard), box-shadow .18s var(--ease-standard)`; disabled under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Fredoka'` (display); `--font-sans: 'Baloo 2'` (base).
- scale: `--text-*` scale; multi-card rows collapse to single column on mobile.
- icons: Google Material Symbols (`progress` loading spinner, `face` testimonial avatars).

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn-danger`; pill radius, 3px solid border, hard clown shadow; hover `translate(-2px,-2px)` + `--shadow-md`; `:focus-visible` `outline: 3px solid var(--color-blue); outline-offset: 3px`; active shadow collapses to `1px 1px 0`; success/error driven by `--color-green` / `--color-primary`.
- card: `.card` with `--color-surface-strong` + `--polka-dots` texture, 3px border, `--radius-lg`, `--shadow-md`; hover `translateY(-2px)` + shadow shift; `:focus-within` border shifts to `--color-blue`.
- other: `.nav` top border uses `--rainbow-stripe`, body/nav/cards use `--polka-dots`, section dividers use `--rainbow-stripe`; `.badge`; `.input` focus uses blue border + soft ring, valid green border + icon, invalid red border + text + icon.

## SECTIONS
- header: `.nav` with `--rainbow-stripe` top border rule and `--polka-dots` texture, theme toggle, responsive collapse.
- hero: `--rainbow-stripe` divider, oversized `Fredoka` headline, `.badge`, primary CTA + secondary CTA, `--polka-dots` background.
- features: 3 `.card`s, each with distinct Material Symbol + one accent color (`--color-primary`, `--color-accent`, `--color-blue`, `--color-green`).
- how_it_works: 3 numbered steps in flex row (column on mobile), checkerboard or harlequin motif accents.
- testimonials: 3 quote cards with `face` icon avatar placeholders and badges.
- pricing: 3 tiers; middle tier highlighted with `--color-primary` background + "Most Popular" badge.
- faq: 5-6 questions, `<details>`/`<summary>` or ARIA accordion with CSS transition.
- cta: full-width band with `--rainbow-stripe` top border, email `.input` + `.btn--primary`.
- footer: wrapping flex row of secondary links, muted text, polka-dot or stripe accent.

## DO / DONT
- do: enforce solid hard-offset shadows (zero blur) adapting border color in dark mode; keep all CSS variables, class names, filenames, and user copy in English.
- dont: use `#ffffff` as `--color-bg` (`#fef7e0` only; `#ffffff` reserved for `--color-surface`); leave dark mode unimplemented; use Portuguese copy.
