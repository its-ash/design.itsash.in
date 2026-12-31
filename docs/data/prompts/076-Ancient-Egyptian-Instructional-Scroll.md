# THEME: Ancient Egyptian Instructional Scroll
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage (Ancient Egypt); Authoritative, Mythological, Timeless; aged papyrus scroll frame (`border-top:10px solid var(--gold); border-bottom:10px solid var(--secondary)`), hieroglyphic borders, flat profile figures, architectural diagrams, aged papyrus grain, stone-carved aesthetic
- brand: Instructional Egyptology masterclass (e.g., "The House of Life: Master the Art of Hieroglyphs", tone "Decipher the words of the gods"); grounded in cartouche, stele, uniliteral signs, Per-Ankh; all English copy

## TOKENS
- light: `--bg-primary:#DCCB96` (aged papyrus); `--bg-secondary:#E8DBB5` (lighter papyrus); `--text-primary:#2B2118` (soot ink); `--text-secondary:#5C4A33` (faded ink); `--primary:#009DA0` (faience turquoise: borders/icons/large accents); `--primary-deep:#007679` (AA turquoise for text on papyrus); `--secondary:#26619C` (lapis lazuli: bands, primary buttons, CTA); `--gold:#FFD700` (ornamental only on papyrus; text allowed only on dark lapis/stone); `--carnelian:#B31B1B`; `--border-default:#C4AE7C`; `--text-success:#1E7A46`; `--border-success:#1E7A46` (malachite green); `--text-error:#B31B1B`; `--border-error:#B31B1B`; near-white `#fefefe` (never `#ffffff`)
- dark: mandatory "torch-lit tomb" (`@media (prefers-color-scheme: dark)` + `.dark`); `--bg-primary:#1B150C`; `--bg-secondary:#261D10`; `--text-primary:#EFE3C3`; `--text-secondary:#C7B58E`; `--gold:#FFD700` (luminous); `--secondary:#6FA0DC` (lightened lapis for text-level use); `--primary:#2FC0C4` (brightened turquoise); `--text-error:#E05252` (carnelian); `--border-default:#3A2F1D`; deeper shadows
- shape: `--radius-sm:4px`; `--radius-md:10px`; `--radius-lg:20px`; `--shadow-sm:0 1px 3px rgba(43,33,24,0.15)`; `--shadow-md:0 6px 18px rgba(43,33,24,0.25)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1050`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; gentle hero fade/rise entrance (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Cinzel Decorative', cursive`; `--font-heading:'Cinzel'`; `--font-base:'EB Garamond'`; `--font-glyphs:'Noto Sans Egyptian Hieroglyphs'` (decorative hieroglyph strips only, `aria-hidden="true"`); Google Fonts `<link>` w/ `preconnect` & `display=swap`
- scale: Cinzel Decorative for hero title, section headings, step numerals, tier names; Cinzel for subheadings; EB Garamond for body; fluid `clamp()` typography & spacing
- icons: Google Material Symbols (`dark_mode`, `light_mode`, `format_quote`, `check`, `expand_more`, social icons); all decorative art CSS-constructed (`clip-path` pyramids/obelisks, radial-gradient sun discs, layered-gradient hieroglyph bands & papyrus grain); no inline SVGs, local icons, or emojis

## COMPONENT OVERRIDES
- btn: `.btn--primary` lapis bg + papyrus-light text; `.btn--gold` gold bg + ink text (hero & final CTA); `.btn--ghost` transparent + gold border; `.btn--danger` carnelian bg + light text; gold focus ring
- card: `--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`; gold `:focus-within` border; feature cards place Material Symbol inside a gold cartouche ring
- other: scroll wrapper `border-top:10px solid var(--gold); border-bottom:10px solid var(--secondary)`; gold focus outline on `.input-group`; Tailwind allowed for layout utilities only (no hardcoded hex values)

## SECTIONS
- header: sticky w/ subtle backdrop; brand name inside CSS cartouche (gold-bordered, `--radius-lg`); nav (Features, Method, Testimonials, Pricing, FAQ); theme toggle; mobile collapses vertically
- hero: full-viewport papyrus panel inside gold/lapis scroll frame; Cinzel Decorative display title, EB Garamond subhead, `.btn--gold` + `.btn--ghost`; CSS backdrop (`aria-hidden`, `pointer-events:none`) w/ `clip-path` pyramids, radial-gradient sun disc, horizon band; Noto Sans Egyptian Hieroglyphs border strips above & below
- features: 3->2->1 grid of 3 cards (uniliteral alphabet, reading stelae/monuments, guided instruction); Material Symbol in gold cartouche ring, Cinzel heading, EB Garamond copy
- how_it_works: 3 numbered "stone tablet" steps joined by gold rule (vertical on mobile); Cinzel Decorative numerals inside gold-ringed discs
- testimonials: 3 inscribed stelae / papyrus fragment quote panels (`format_quote`, quote, author name, title); optional mobile scroll-snap
- pricing: 3 tiers (Scribe, Priest, Pharaoh); middle tier `.card--featured` w/ gold border, elevated shadow, "Most Revered" badge, `.btn--gold` CTA; `check` feature lists
- faq: 5-6 course Q&As in `<details>/<summary>` or button+region accordion w/ rotating `expand_more`
- cta: full-width lapis lazuli band (`--secondary`) w/ papyrus-light text, gold hieroglyph border strips, large Cinzel Decorative headline, prominent `.btn--gold` (optional email `.input-group` w/ `aria-live` toast)
- footer: deep ink/stone surface (invert `--text-primary`, papyrus-light text); grouped links (About, Curriculum, Instructors, Contact; Privacy, Terms), Material Symbol social icons, copyright, back-to-top

## DO / DONT
- do: implement mandatory "torch-lit tomb" dark mode; use `--primary-deep` (`#007679`) for turquoise text on papyrus; mark all hieroglyph strips and CSS illustrations `aria-hidden="true"`
- dont: never use `#FFD700` for small text on papyrus (ornamental or dark lapis/stone surfaces only); never use `#009DA0` for small text on papyrus; never use pure white (use `#fefefe`); never use Noto Sans Egyptian Hieroglyphs for semantic content
