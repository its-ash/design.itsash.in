# THEME: Akash Tyagi
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark editorial gallery-wall portfolio; stark obsidian canvas, warm sepia neutral hierarchy, extreme 200px vertical breathing room, single neon-pink CTA per view, uncropped edge-to-edge imagery
- brand: fictional brand name, product, and copy; never use "Akash Tyagi", its logo, trademarks, or product names; all user-facing copy in English

## TOKENS
- light: dark-only theme (`#fefefe` noted only as generic light fallback, never resting canvas)
- dark: default canvas; `--color-obsidian-canvas:#000000` (universal bg, card surfaces, text on pink); `--color-parchment:#efe6d8` (primary text/headings); `--color-bone:#aca69c` (secondary text, button borders, metadata); `--color-ash:#736e68` (muted body, link borders, inactive labels); `--color-charcoal:#605c56` (hairline dividers, low-emphasis borders); `--color-neon-petal:#ffa1f7` (single chromatic CTA per view, active nav, selected markers); `--color-acid-lime:#4dff00` (live availability dot only; decorative green wash note); maintain toggle infrastructure
- shape: base 8px; `--spacing-8:8px`; `--spacing-16:16px`; `--spacing-24:24px`; `--spacing-104:104px`; `--spacing-200:200px`; radii: pills/indicators 1000px, buttons 40px, project images 0px; zero shadows/gradients/glows; max-width 1400px centered; section gap 200px (never below 104px); card padding 0px; element gap 16px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard` respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts substitutes: `--font-geist` (Inter/Satoshi, 500/600, 13/14/15px, lh 1.14/1.23/1.33, ls -0.031em/-0.029em/-0.013em); `--font-geist-pixel-triangle` (Space Mono Bold/Departure Mono, 400, 30px, lh 1.33, ls -0.033em); `--font-geist-mono` (JetBrains/IBM Plex Mono, 400/500, 13px, lh 1.23/1.54, ls -0.031em); `--font-sans-serif` (400, 12px, lh 1.2); OpenType `"blwf" on, "cv03" on, "cv04" on, "cv09" on, "cv11" on` on Geist families
- scale: `--text-caption:12px` (lh 1.2); `--text-body-lg:15px` (lh 1.4, ls -0.2px); `--text-display:30px` (lh 1.33, ls -1px)
- icons: Google Material Symbols/Icons for UI/modal controls only; zero icons in header or footer (plain text links only); only graphic indicator is the 8px Acid Lime status dot

## COMPONENT OVERRIDES
- btn: `.btn-pill` `#ffa1f7` fill, `#000000` text, 40px radius, 12px 24px padding, Geist 500 13px (max 1 filled CTA per screen); `.link-ghost` transparent bg, Parchment text, 1px Ash/Bone `border-bottom` visible on hover only, Geist 500 13-14px
- card: `.project-card` full-width edge-to-edge image on `#000000`, 0px padding/border/radius/shadow, caption below in Geist 500 14px Parchment
- other: `.status-dot` (8px `#4dff00` circle, 1000px radius, 8px gap to Parchment "Available for work" 13px Geist 500); `.section-header` (section name left in Parchment + date range right in Ash, Geist Pixel Triangle 400 30px, ls -0.033em, 104px space below); edit rule: stop and ask before adding unrequested markup or behavioral form/popup JS

## SECTIONS
- header: `.header-bar` static single row (no sticky nav/sidebar/mega-menu/logo/hamburger): designer name left (Geist 600 Parchment), current time + email right (Geist Mono 400 Ash)
- hero: `.intro-block` asymmetric 2-column (gap 24-48px): left bio (2-3 short paragraphs, Geist 500 14px Parchment, 16px paragraph spacing), right `.btn-pill` CTA + `.status-dot` availability indicator; no hero image
- features: `.section-header` "SELECTED WORK" with date range; 3 `.project-card` full-bleed device/product mockups edge-to-edge with captions below
- how_it_works: 3 text-driven steps with 200px vertical spacing
- testimonials: text-only quotes in warm Parchment `#efe6d8`
- pricing: 3 flat tiers; single highlighted tier uses `#ffa1f7` accent on CTA only
- faq: accessible accordion
- cta: single `.btn-pill` CTA with generous whitespace
- footer: `.footer-link` plain text social/secondary links (e.g., X.com, LinkedIn, Dribbble) in Geist Mono 400 13px Ash, 24px gaps, left-aligned; no icons/badges

## DO / DONT
- do: use `#000000` universally on every screen; restrict `#ffa1f7` to one primary CTA per view; set section labels in Geist Pixel Triangle 30px (-0.033em); maintain 200px section gaps and warm sepia text hierarchy (`#efe6d8` -> `#aca69c` -> `#736e68` -> `#605c56`); render project imagery edge-to-edge with zero chrome; use `#4dff00` strictly for live status dot
- dont: never add box-shadows, gradients, or glows; never use `#ffa1f7` for body text, bgs, or decoration; never round project image corners; never place >1 filled CTA per screen; never use cool blue-grays or pure white text; never add icons to header/footer; never reduce section gaps below 104px
