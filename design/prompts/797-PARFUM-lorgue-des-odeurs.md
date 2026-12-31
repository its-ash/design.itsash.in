# THEME: PARFUM - l'orgue des odeurs
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital Neumorphism (soft UI) with warm olfactory luxury; fragrance treated as music (top, heart, base notes played on a scent organ); cream surfaces, espresso text, golden accents, dual soft shadows, subtle frosted blur
- brand: keep proper noun `PARFUM - l'orgue des odeurs` exact; all other copy in polished English

## TOKENS
- light: primary default; `--primary: #17110b` (espresso); `--secondary: #e8c98f` (golden top note); `--accent-bronze: #a08c6c`; `--accent-umber: #8a795c`; `--bg-primary: #e8dcc8` (cream neumorphic surface, never `#ffffff`; near-white `#fefefe`); `--bg-secondary: #efe3d0`; `--text-primary: #17110b`; `--text-secondary: #8a795c` (darken e.g. `#6f5f44` if needed for AA on cream); `--text-success: #3f6b4f`; `--text-error: #a8402f`; `--border-default: rgba(34,26,18,0.18)`; `--border-error: #a8402f`; `--border-success: #3f6b4f`; `--shadow-neu-out: 9px 9px 18px rgba(34,26,18,0.35), -9px -9px 18px rgba(255,251,242,0.90)`; `--shadow-neu-in: inset 6px 6px 12px rgba(34,26,18,0.30), inset -6px -6px 12px rgba(255,251,242,0.85)`; `--shadow-neu-out-hover: 12px 12px 24px rgba(34,26,18,0.42), -12px -12px 24px rgba(255,251,242,0.95)`; `--gradient-gold: linear-gradient(135deg, #e8c98f, #a08c6c)`; `--gradient-surface: linear-gradient(145deg, #efe3d0, #e2d4bd)`
- dark: `.dark` on `<html>`, `localStorage` key `parfum-theme` + `prefers-color-scheme` fallback; `--bg-primary: #17110b`; `--bg-secondary: #221a12`; `--text-primary: #e8dcc8`; `--text-secondary: #a08c6c`; `--secondary: #e8c98f`; `--shadow-neu-out: 9px 9px 18px rgba(0,0,0,0.65), -9px -9px 18px rgba(232,220,200,0.06)` + matching inset; retains `--gradient-gold`
- shape: `--radius-sm: 10px; --radius-md: 18px; --radius-lg: 28px`; `--shadow-sm: 0 2px 6px rgba(34,26,18,0.15); --shadow-md: 0 8px 24px rgba(34,26,18,0.20)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100; --z-modal: 1000; --z-toast: 1100`; pure custom CSS in `@layer base, components, utilities` (no framework CDN); `overflow-x: clip` on `body`
- motion: `--transition-fast: 150ms ease; --transition-normal: 300ms cubic-bezier(0.4, 0, 0.2, 1); --ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; blur restricted to 2-3 drifting radial-gradient `.orb`s per band (`filter: blur(60px)`) and frosted sticky nav (`backdrop-filter: blur(12px)` + `-webkit-` + solid translucent fallback)

## TYPOGRAPHY & ICONS
- fonts: `Cormorant Garamond` (500-700, italic, serif, `--font-display`) + `Jost` (300-600, sans-serif, `--font-base`) via Google Fonts
- scale: body >= 16px, generous line-height; one gradient-text headline (`--gradient-gold`, `background-clip: text` with solid fallback declared first)
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">`); glyphs: `graphic_eq`, `favorite`, `layers`, `format_quote`, `star`, `check`, `check_circle`, `error`, `expand_more`

## COMPONENT OVERRIDES
- btn: pill (`border-radius: 999px`), >= 44px; `.btn--primary` (`--gradient-gold`, `--primary` text), `.btn--ghost` (raised cream `--bg-primary`), `.btn--danger` (terracotta fill/border, distinct in both themes); hover `brightness(1.05)` + `--shadow-neu-out-hover`; `:active` flips to `--shadow-neu-in` + `scale(0.97)`; `:focus-visible` `2px solid var(--secondary); outline-offset: 3px`
- card: `background: var(--bg-primary)` or `--gradient-surface`, `--radius-lg`, `--shadow-neu-out`, `--border-default`; `.card--featured` larger, gold border, deeper shadow, `--gradient-gold` "Most Popular" badge; focus-within gold border; `.skeleton` shimmer
- other: `--shadow-neu-in` pressed wells for inputs, circular icon badges, step numbers; mandatory bottom toast (`--z-toast`) for newsletter + pricing CTA feedback; optional plan-detail modal (`--z-modal`)

## SECTIONS
- header: frosted sticky navbar; brand wordmark, smooth-scroll anchors, theme toggle, mobile hamburger (`--z-dropdown`)
- hero: `<h1>` ("Every fragrance is a symphony. Compose yours."), organ-metaphor subheadline, primary "Compose Your Scent" (to Pricing) + ghost "How It Works"; pure-CSS Scent Organ flex row (`align-items: flex-end` justified exception) of 9-12 rounded vertical pipes of varying heights (some `--gradient-gold`), hover raises `translateY(-6px)` + brightens; 2-3 blurred gold/cream orbs behind
- features: 3 cards ("The Three Notes"): Top Notes (`graphic_eq`), Heart Notes (`favorite`), Base Notes (`layers`) in circular inset neumorphic icon wells
- how_it_works: 3 numbered circular neumorphic badges (1, 2, 3, current gold) + connecting line: "Choose Your Notes" -> "Play the Composition" -> "Bottle & Receive" (maceration time, flacon size detail)
- testimonials: 3 cards; `format_quote`, 5 stars (`aria-label="Rated 5 out of 5"`), authored quote, circular CSS monogram initials avatar (inset circle), name + role
- pricing: 3 tiers: Discovery / Signature (featured) / Maestro (e.g. $49 / $89 / $199) + `check` lists; click triggers loading -> toast
- faq: 5 questions (longevity, naturality/ingredients, shipping, returns, allergen safety); `expand_more` rotates 180deg
- cta: full-bleed warm gradient + blurred orbs (light: cream->gold; dark: espresso + gold glow); display headline, `.input-group` newsletter + gold submit btn + ghost secondary CTA
- footer: flex-wrap columns; brand + 1-line description + circular neumorphic social buttons; Explore, Company (About, Journal, Contact), Legal (Privacy, Terms, Accessibility); copyright

## DO / DONT
- do: keep Light default; sink pressed buttons with `--shadow-neu-in`; pair shadows with explicit color/icon/text and gold `:focus-visible` ring
- dont: use `#ffffff`, framework CDNs, heavy blur outside orbs/navbar, or shadow-only focus/state cues
