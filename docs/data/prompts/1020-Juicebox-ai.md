# THEME: Juicebox
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial plum-and-parchment SaaS; crisp 2px architectural geometry; Obsidian ink with Royal Plum washes
- brand: invent fictional brand/product/copy in English; never use "Juicebox", logo, trademarks, or product names ("PeopleGPT", "Juicebox Agents")

## TOKENS
- light: `--color-parchment:#f8f6f8` (bg, never pure white); `--color-paper:#fefefe` (card surface); `--color-plum-mist:#eee8fd`; `--color-royal-plum:#6a2f8d` (accent only: hero/CTA washes, active states, product frames, search submit, banner; never body text); `--color-lilac-outline:#da9efd`; `--color-forest-mark:#2f8d6e`; `--color-obsidian:#1d161d` (primary text, never `#000000`); `--color-graphite:#2a232a` (filled dark CTAs); `--color-smoke:#574e57`; `--color-warm-gray:#786c78`; `--color-mist-gray:#a89ea8`; `--color-hairline:#d9d9d9` (all structural borders); `--color-carbon:#000000`; Royal Plum bg pairs with white text
- dark: define dark mode tokens under `@media (prefers-color-scheme: dark)` and `.dark`, switching bg/text seamlessly with preserved contrast pairing
- shape: `--radius-sm:2px` (2px on every interactive element and card; 0px on Purple Product Frame); `--shadow-md:inset 0 0 12px 0 rgba(0,0,0,0.5)` (active/pressed button state only; zero drop shadows on cards/sections); spacing `--spacing-4` (4px) through `--spacing-160` (160px); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:'Inter Tight', sans-serif` (Roobert substitute); `--font-body:'Inter', sans-serif` (Haas Grot substitute); `--font-mono:'JetBrains Mono', monospace` (DM Mono substitute)
- scale: `--text-caption:10px`, `--text-label-mono:12px`, `--text-body-sm:14px`, `--text-body:16px`, `--text-body-lg:18px`, `--text-heading-sm:28px`, `--text-heading:40px`, `--text-heading-lg:48px`, `--text-display:64px`, `--text-display-lg:72px`; Display headlines 40-72px weight 400 (never bold), ls -0.03em to -0.04em (hero 72px -0.04em, heading-lg 48px -1.44px); Body 14-18px weight 400 lh 1.43-1.56 ls -0.01em; Mono 12-13px 0.077em tracking on every eyebrow, tab, technical tag
- icons: Google Material Symbols/Icons only; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn-filled-dark` `#2a232a` bg, white text, 2px radius, 13px/14px padding, body 16px 500; `.btn-ghost` transparent bg, 1px `#1d161d` border, `#1d161d` text, same footprint; `.btn-pill-announcement` `#eee8fd` bg, `#6a2f8d` text, 2px radius, 6px/12px padding, mono 12-13px 0.077em uppercase + trailing arrow icon; `:active` uses `scale(0.97)` + `--shadow-md` inset shadow
- card: Paper `#fefefe` bg, 1px `#d9d9d9` hairline border, 2px radius, 20px padding, zero drop shadows (surface stack Parchment -> Paper -> Plum Mist -> Royal Plum)
- other: Purple Product Frame (`#6a2f8d` bg, 0px radius, noise dot overlay, product screenshot inside); search bar (Paper/white bg, 1px hairline border, 2px radius, magnifying-glass icon left, `"Mar |"` Mist Gray placeholder, Royal Plum square submit btn with white arrow right)

## SECTIONS
- header: Top Announcement Banner (`#6a2f8d` bg, white 14px centered single line + `"-> Watch Announcement"` link) + Top Nav (white bg, 1px hairline bottom border, ~64px height; left Obsidian wordmark; center FEATURES, PRICING, RESOURCES, CUSTOMERS in 14px Smoke with dropdown carets; right SIGN IN link, BOOK A DEMO ghost btn, TRY FOR FREE filled dark CTA)
- hero: centered single column on Royal Plum wash; announcement pill chip -> 72px display headline (-0.04em) -> 18px body -> paired dark+ghost CTAs -> interactive search bar
- features: mono eyebrow `[01] FEATURES` (12px Smoke 0.077em, 24px above heading) -> 48px Obsidian heading (-1.44px tracking) -> 1px hairline divider -> 3 Paper cards in row (2px radius, 1px hairline, 20px padding, Material icon, heading, body, optional link)
- how_it_works: `[02] HOW IT WORKS` mono tag -> 3-tab bar (`SEARCH`, `INSIGHTS`, `ENGAGEMENT` uppercase mono separated by 1px Smoke dividers, active tab 2px Royal Plum bottom border) -> 2-col block (left Purple Product Frame 0px radius + noise dot overlay; right 20px Royal Plum-on-Plum-Mist subheading chip, 48px headline, 18px body, paired CTAs)
- testimonials: 2-3 Paper quote cards with 1px hairline, 2px radius, quote, bold Obsidian author, Smoke role/company
- pricing: 3 Paper tier cards (2px radius, 20px padding, hairline border, mono tier label, display price, feature list, CTA); middle tier highlighted with Royal Plum border or Plum Mist bg
- faq: accordion Q&A with body-medium questions, body-regular answers, hairline dividers
- cta: Royal Plum full-bleed wash, white display headline, white body, paired CTAs (white filled + ghost on purple)
- footer: Parchment bg, hairline top border; columns for brand+tagline, product, company, resources, legal; bottom row copyright + Material Symbols social icons
- extra: Customer Logo Strip after hero on Parchment band; monochrome Smoke logos 18-24px height, 48px spacing, centered, no cards

## DO / DONT
- do: 2px radius on all interactive elements/cards; display weight 400 at 40-72px with -0.03em to -0.04em tracking; DM Mono 0.077em on every eyebrow/tab/tag; surface stack Parchment->Paper->Plum Mist->Royal Plum; `#1d161d` Obsidian text, `#2a232a` dark CTAs, `#d9d9d9` structural borders
- dont: no drop shadows on cards/sections (inset shadow on active btn only); never bold display headlines; never use Royal Plum for body text; never `#000000` for body text or pure `#ffffff` for light canvas; no inline SVGs; no "Juicebox" branding or product names
