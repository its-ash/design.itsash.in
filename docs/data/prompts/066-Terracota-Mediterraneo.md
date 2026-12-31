# THEME: Terracotta Mediterranean
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm, rustic-elegant, sun-kissed Mediterranean villa with olive groves, arch motifs, earthenware, coastal artisanal craft (Nature & Organic)
- brand: English copy throughout in warm artisanal Mediterranean voice (olive groves, sun-baked craft, coastal living); consistent naming (BEM or fixed utility set via Tailwind `@layer components`/`@apply`: `.btn`, `.card`, `.input-group`, `.arch-frame`, `.section-title`)

## TOKENS
- light: `--primary: #C2452D` (Terracotta); `--secondary: #1565C0` (Mediterranean Blue); `--accent-olive: #6B7F3B`; `--accent-clay: #D4956B`; `--accent-fig: #4A1942`; `--accent-foam: #A8D8C8`; `--bg-primary: #FFF8F0` (Sun White; never `#ffffff`, use `#fefefe` if near-white needed); `--bg-secondary: #E8D5B7` (Sandy Beige); `--text-primary: #4A1942`; `--text-secondary: #6B4A3F`; `--text-success: #6B7F3B`; `--text-error: #C2452D`; `--border-default: #D4956B`; `--border-error`; `--border-success`
- dark: mandatory "Mediterranean Night" override under `@media (prefers-color-scheme: dark)` and `.dark` (`localStorage` + `dark_mode`/`light_mode` toggle): deep fig backgrounds (`#2A0F26` / `#3A1533`), `#FFF8F0` sun-white text, `#C2452D` terracotta and `#A8D8C8` sea foam accents with valid contrast
- shape: `--radius-sm: 8px`, `--radius-md: 16px`, `--radius-lg: 24px`, `--arch-radius: 50% 50% 0 0 / 100% 100% 0 0` (signature Mediterranean arch); `--shadow-sm`, `--shadow-md: 0 6px 20px rgba(194,69,45,0.12)` (terracotta shadow layering); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `golden-hour` 6s ease infinite alternate gradient position shift on hero; scroll-listener coastal parallax on hero decorative elements in `script.js`; `prefers-reduced-motion` disables parallax, golden-hour animation, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `DM Serif Display` (`--font-heading` for headings) and `Nunito Sans` or `Inter` (`--font-base` for body)
- scale: fluid typography via `clamp()`
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `eco`, `spa`); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`#C2452D` terracotta bg, `#FFF8F0` sun-white text), `.btn-secondary` (`#1565C0` Mediterranean blue), `.btn-danger` (distinct in both themes); Google icon + label
- card: `--bg-secondary`, `border: 2px solid var(--border-default)`, `--shadow-sm`, flex column; feature card body copy uses `stretch` alignment exception; feature card media uses `--arch-radius`
- other: `.arch-frame` (`border-radius: var(--arch-radius)`); olive branch dividers between sections (Material Symbol `eco`/`spa` flanked by CSS gradient lines); plaster texture via layered CSS repeating radial-gradients with `background-blend-mode: soft-light`; mosaic tile strips via `repeating-conic-gradient` or `repeating-linear-gradient`

## SECTIONS
- header: nav + Material Symbols `dark_mode`/`light_mode` theme toggle
- hero: animated `golden-hour` CSS gradient (`#FFF8F0` -> `#E8D5B7` -> `#D4956B`, 6s ease infinite alternate), subtle CSS plaster texture, arch-framed hero visual (`--arch-radius`), scroll-driven coastal parallax decorative elements
- features: 3 cards with `--arch-radius` media areas and `stretch` body copy alignment; olive branch divider between sections
- how_it_works: 3 steps in flex row (collapses to column on mobile)
- testimonials: 3 quote cards with `--arch-radius` avatars
- pricing: 3 tiers with mosaic-tile (`repeating-conic-gradient`/`repeating-linear-gradient`) header strips; middle tier visually emphasized as "recommended" (mosaic-accent header, slight scale/elevation)
- faq: native `<details>/<summary>` or ARIA accordion; optional FAQ search `.input-group`
- cta: mosaic tile accent band + email capture `.input-group` (valid: `#6B7F3B` olive-leaf border + check icon; invalid: `#C2452D` terracotta border + error icon + `aria-live="polite"`)
- footer: secondary links (About, Contact, Privacy, Terms, Social) + small olive-branch motif (`eco`/`spa` + gradient lines)

## DO / DONT
- do: simulate plaster texture and mosaic accents purely with CSS gradients/`background-blend-mode: soft-light`; disable parallax, golden-hour, and shimmer under `prefers-reduced-motion`
- dont: do not use `#ffffff`; do not use inline SVGs for olive branch dividers or icons; do not omit Dark Mode
