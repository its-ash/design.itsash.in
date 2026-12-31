# THEME: Kawaii Doodle Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cute, playful, hand-drawn Japanese pop aesthetic (1970s-present); chibi, stickers, sparkles, pastel, rounded, never corporate or sterile (Playful & Youth)
- brand: ONE fictional kawaii product (e.g., kawaii sticker & doodle studio app); bubbly, sparkly, youthful English copy

## TOKENS
- light: "Sakura Day" (`:root`); `--primary: #FFB7C5` (Sakura Pink); `--secondary: #89CFF0` (Baby Blue); `--accent-mint: #98FB98`; `--accent-lavender: #E6E6FA`; `--accent-peach: #FFDAB9`; `--accent-lemon: #FFFACD`; `--accent-coral: #FF7F7F`; `--accent-lilac: #DDA0DD`; `--bg-primary: #FFF8FB` (never `#ffffff`); `--bg-secondary: #FEFEFE`; `--text-primary: #4A3B52`; `--text-secondary: #7A6B85`; `--text-on-accent: #4A3B52` (constant on pastel fills in BOTH themes); `--text-success: #2E7D5B`; `--text-error: #C9384E`; `--border-default: #4A3B52`; `--border-error: #FF7F7F`; `--border-success: #6FBF8F`; `--shadow-sm: 0 2px 6px rgba(74, 59, 82, 0.08)`; `--shadow-md: 0 6px 18px rgba(74, 59, 82, 0.14)`; `--shadow-sticker: 3px 3px 0 var(--border-default)`; `--bg-gradient: linear-gradient(135deg, #FFD9E8 0%, #D9EEFF 50%, #DFF7E6 100%)`; `--bg-gradient-soft: linear-gradient(180deg, #FFF3F7 0%, #F3F9FF 100%)`
- dark: "Kawaii Night" (`.dark` on `<html>`, single source of truth); `--bg-primary: #2B2337`; `--bg-secondary: #382E4A`; `--text-primary: #FFF0F6`; `--text-secondary: #C9BBD6`; `--text-success: #7FD9A2`; `--text-error: #FF9AA5`; `--border-default: #F2DCE8`; `--border-error: #FF9AA5`; `--border-success: #7FD9A2`; `--shadow-sm: 0 2px 6px rgba(0, 0, 0, 0.35)`; `--shadow-md: 0 6px 18px rgba(0, 0, 0, 0.45)`; `--shadow-sticker: 3px 3px 0 #1C1528`; `--bg-gradient: linear-gradient(135deg, #352A4D 0%, #2B2337 50%, #2F2B45 100%)`; `--bg-gradient-soft: linear-gradient(180deg, #2E2540 0%, #2B2337 100%)` (pastel accents stay light and keep `--text-on-accent`)
- shape: `--radius-sm: 14px`; `--radius-md: 20px`; `--radius-lg: 28px`; `--shadow-sticker` hard offset; organic doodle borders `3px solid var(--border-default)` + `border-radius: 255px 20px 225px 20px / 20px 225px 20px 255px` (+ mirrored variant); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; `@keyframes wobble` (±2deg, 3-4s staggered loop); `@keyframes float` (0 to -8px)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Quicksand', sans-serif` (500-700; display/headings); `--font-base: 'Nunito', sans-serif` (400-800; body)
- scale: fluid `clamp()` sizing; uppercase + tracked eyebrow labels; bubbly rounded headings
- icons: Google Material Symbols Rounded (prefer `FILL 1`); glyphs: `auto_awesome`, `star`, `favorite`, `cloud`, `face`, `check_circle`, `error`, `light_mode`, `dark_mode`, `menu`

## COMPONENT OVERRIDES
- btn: pill or `--radius-md`, 3px ink border, `--shadow-sticker`, bold `--font-base`; `.btn--primary` Sakura fill + `--text-on-accent`; `.btn--secondary` Baby Blue fill + `--text-on-accent`; `.btn--ghost` transparent + ink border; `.btn--danger` Coral; hover `scale(1.05) rotate(2deg)` + larger sticker shadow (`5px 5px 0`); focus-visible `outline: 3px dashed var(--border-default); outline-offset: 3px`; active `scale(0.97)`; loading rotating dashed circle or pulsing Material Symbol
- card: `--bg-secondary`, 3px ink border, organic doodle radius, `--shadow-sticker`; hover `translateY(-2px) scale(1.03) rotate(-1deg)` + larger sticker shadow; `:focus-within` shifts border to `--primary` + shadow glow
- other: Tailwind CSS CDN (`https://cdn.tailwindcss.com`) strictly for layout/spacing/breakpoints (no inline config script, no raw hex in classes); all visual styles via custom BEM in `style.css`; FAQ uses `<button class="faq__question" aria-expanded="false">` + CSS `grid-template-rows`/`max-height` transition + rotating plus icon; no modals needed; scroll reveal gated behind `html.js`

## SECTIONS
- header: sticky translucent pastel + `backdrop-filter: blur`, ink bottom border, `--shadow-sm` on scroll, <=`--z-dropdown`; `auto_awesome` icon + Quicksand wordmark, anchor nav, theme toggle (init `.dark` in first lines of `script.js` before paint), mobile `menu` drawer
- hero: `var(--bg-gradient)`, floating `aria-hidden` `auto_awesome`/`star`/`favorite` (`float`/`wobble`), soft CSS clouds; lemon/lavender pill eyebrow sticker; `--font-display` headline with highlighted word (pastel highlighter or squiggle underline); `.btn--primary` + `.btn--ghost`; trust row (CSS avatar circles + `star` icons + short text)
- features: heading with pseudo-element doodle squiggle underline; 3 `.card` stickers with Material icon in alternating pastel organic blob, bold title, 2-3 lines copy
- how_it_works: 3 steps; desktop dashed ink connector (pseudo-element) / mobile left dashed rail; numbered circle badges (ink border, sticker shadow, alternating pastel fills, `--text-on-accent` numbers), Material icon, title, copy
- testimonials: 3 quote cards with alternating `rotate(-1deg)` / `rotate(1deg)` sticker tilt; oversized pseudo-element quote mark, quote, `star` rating + sr-only "Rated 5 out of 5", pastel CSS avatar (`face` or initials), name + role
- pricing: 3 tiers; middle tier featured (larger, thicker ink border or accent header, rotated "Most Popular" coral/lilac sticker badge); `--font-display` price with `<sup>` currency; `check_circle` feature list; featured `.btn--primary`, others `.btn--ghost`
- faq: 5-6 on-theme Q&As in doodle-bordered container
- cta: doodle-bordered `var(--bg-gradient)` panel, sparkle decorations, headline, subcopy, email `.input-group` + `.btn--primary`
- footer: `--bg-secondary` (or deep plum with light text in light mode, AA verified), ink top border; mini logo + tagline, 2-3 link columns (Product, Company, Support), 44px Material Symbol social buttons, copyright

## DO / DONT
- do: recreate all chibi, doodle, and wavy effects in pure CSS (`border-radius`, pseudo-elements, gradients, `clip-path`) + Material Symbols; keep `--text-on-accent` on all pastel fills in both themes; gate scroll-reveal hidden state behind `html.js`; disable animations, transforms, floats, and smooth scroll on `prefers-reduced-motion: reduce`
- dont: use any inline SVG (even for wavy borders or chibi art), emoji as functional icons, `#ffffff`, `alert()`/`confirm()`, inline Tailwind config scripts, or raw hex values in HTML classes
