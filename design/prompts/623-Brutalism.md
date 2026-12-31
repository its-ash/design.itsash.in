# THEME: Brutalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Raw neo-brutalist web aesthetic; exposed grid lines, large flat primary color blocks, asymmetric layouts, intentional broken-grid accents (offset headings, rotated stamps/badges, overlapping blocks) without sacrificing a11y or responsiveness
- brand: Author real English copy using short, blunt, declarative sentences; no lorem ipsum or unrequested placeholders

## TOKENS
- light: `--primary: #FF0000`; `--secondary: #0000FF`; `--accent-yellow: #FFFF00`; `--accent-green: #00FF00`; `--accent-pink: #FF00FF` (green/pink used sparingly); base `#000000` and `#FFFFFF` (`#fefefe` for near-white); `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; yellow bg pairs strictly with `#000000` text; red/blue bg pair strictly with `#FFFFFF` text
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `#000000` bg, `#FFFFFF` text, `#FFFFFF` borders; `#FF0000`, `#0000FF`, `#FFFF00` stay saturated; lighten `#0000FF` variant for text-on-black WCAG contrast
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`: `0px` everywhere; `2px-4px solid #000000` (`#FFFFFF` in dark) borders on all structural/interactive elements and grid containers; `--shadow-sm`, `--shadow-md`: hard-edged offset shadows (e.g., `6px 6px 0px #000000`), zero blur; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`: `0s`; `transition: none` globally; instant state swaps only; `prefers-reduced-motion` replaces loading spinner with static `"LOADING"` label

## TYPOGRAPHY & ICONS
- fonts: `--font-base: system-ui, -apple-system, "Segoe UI", monospace`; do NOT load Google Fonts for text; `font-weight: 700` or heavier throughout
- scale: massive `700+` weight hero headline; oversized numerals on step blocks
- icons: Google Material Symbols via Google Fonts `<link>`; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: flat fill, `2px-4px` black border, hard offset shadow; hover: instant color/shadow swap; active: instant shadow collapse to `0` offset (no scale); focus: `3px` solid outline; `.btn-danger` visually distinct in both themes; dark-mode toggle is a bordered square button, `0px` radius, instant swap
- card: `--bg-secondary`, `2px-4px` border, hard offset shadow; hover: instant shadow/offset shift or `translateY(-2px)`; skeleton: flat grey bordered blocks, zero animation
- other: inputs `0px` radius, `2px` black border, system/monospace font; modals instant open/close (`0s`, no fade/slide); flex containers default to `align-items: center` unless documented in a CSS comment

## SECTIONS
- header: visible bordered bar with logo, nav links, square brutalist dark-mode toggle
- hero: asymmetric layout, massive `700+` weight headline, large flat primary color blocks, primary CTA button
- features: 3 bordered cards in flex row (column on mobile), each with Google Material Symbols icon, bold title, blunt description
- how_it_works: 3 numbered steps with visible exposed grid lines and large step numerals
- testimonials: bordered quote cards with attribution
- pricing: 3 tiers; middle tier visually elevated with thicker border, `#FF0000` primary fill, and rotated/offset `"MOST POPULAR"` stamp
- faq: accessible accordion (`<details>`/`<summary>` or ARIA toggle) with instant `0s` open/close
- cta: full-width flat primary color block with bold headline and CTA button
- footer: secondary links, copyright, social links using Google Material Symbols icons

## DO / DONT
- do: enforce `0px` radius, `0s` transitions, `2px-4px` borders, hard offset shadows, exposed grid containers, `700+` system fonts, blunt declarative copy, `prefers-reduced-motion` static `"LOADING"` fallback
- dont: never use `border-radius > 0`, blurred shadows, smooth transitions/easing, Google Fonts for text, inline SVGs/local icons, yellow text on white bg, or lorem ipsum
