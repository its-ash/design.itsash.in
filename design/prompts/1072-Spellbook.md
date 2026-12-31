# THEME: Midnight Editorial (Spellbook Style)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark editorial; nocturnal ink canvas with crisp parchment contrast and coral action punctuation
- brand: invent fictional brand, product, and English copy; never use "Spellbook", its logo, trademarks, or product names; single naming convention (BEM or fixed utilities)

## TOKENS
- light: near-white fallback `#fefefe` (never `#ffffff` as light bg); `--color-parchment:#f1f3f4` (light inversion card surface, pairs with `#121719` text)
- dark: default dark; `--color-courtroom-ink:#121719` (`--bg-primary`); `--color-lectern-surface:#222729` (card surface); `--color-document-drawer:#2b3133` (input bg); `--color-manuscript-white:#ffffff` (primary text, ghost borders, inverted CTA text); `--color-parchment:#f1f3f4` (light inversion surface); `--color-ashen-type:#909394` (borders, muted text); `--color-smoke:#acaeaf` (tertiary text, dividers); `--color-coral-verdict:#f94d1e` (`--primary` action); `--color-indigo-statute:#7834b5` (non-action accent); `--color-cyan-margin:#029cff` (links, logo gradient, icon strokes)
- shape: base 4px; spacing 4,8,12,16,20,24,28,32,40,48,60,64,112px; max-w 1200px; section-gap 96px; card-pad 24px; elem-gap 12px; radius: 4px cards/inputs, 100px badges, 1600px pill buttons (nothing 5-99px); shadow: none on standard cards, single elevated card `rgba(0,0,0,0.05) -20px 20px 30px -13px, rgba(0,0,0,0.15) 5px 5px 35px 15px`
- motion: `var(--transition-normal)` state transitions; `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: display `Playfair Display` (Arizona Mix substitute) 500 at 28px+, tracking `-0.04em` to `-0.02em`, leading `1.0-1.15`; UI/body/btns/inputs `Inter` 400/500/600/700 (`--font-base`), tracking `-0.01em`
- scale: `--text-caption:13px/1.4`; `--text-body:16px/1.5`; `--text-subheading:18px/1.6`; `--text-heading-sm:20px/1.5`; `--text-heading:24px/1.3`; `--text-heading-lg:28px/1.0`; `--text-display:51px/1.1`; `--text-display-lg:67px/1.0`; `--text-display-xl:77px/1.0`
- icons: Google Material Symbols/Icons (dropdown chevrons, form/modal states)

## COMPONENT OVERRIDES
- btn: Primary Coral `#f94d1e` bg, `#ffffff` text, Inter 16px 500-600, pad `14px 20px`/`24px`, radius 1600px, no border; Ghost Outline: transparent bg, 1px `#ffffff` border (reduced opacity ok), `#ffffff` text, pill; Inverted Light: `#f1f3f4` bg, `#121719` text, pill
- card: Dark Card `#222729` bg, 4px radius, 24px pad, 1px `#ffffff` ~10% opacity border, no shadow; Light Inversion Card `#f1f3f4` bg, `#121719` text, 4px radius, 24px pad; Feature Document Preview Card: dark card with mock document screenshot + annotation overlays (underlined blue phrases, floating white "Review Contract" pill, "26 suggestions..." counter badge)
- other: Input `#2b3133` bg, 1px low-opacity `#acaeaf`/`#909394` border, 4px radius, pad `14px 16px`, Inter 16px `#ffffff`, placeholder `#909394`, label above Inter 14px 500 `#ffffff` mb 8px; Pill Badge varying bg (`#222729` or tinted), Inter 13-14px 500, 100px radius, pad `6px 12px`

## SECTIONS
- header: sticky; transparent or `#121719` bg, no shadow; left fictional wordmark + cyan-to-violet diamond icon via gradient (only gradient allowed); center Inter 14px `#ffffff` nav links with Material Symbols chevrons; right "Login" text link + coral "Book a Demo" pill CTA + theme toggle
- hero: centered on `#121719`, ~120px top/bottom pad; Playfair Display 67-77px 500 `#ffffff`, tracking `-2.01px` to `-3.08px`, leading `1.0`; subhead Inter 18px `#909394`; centered two-button stack (coral primary + ghost secondary)
- features: 3 cards (featuring Document Preview Card with annotation overlays)
- how_it_works: 3 steps
- testimonials: testimonial section/cards
- pricing: 3 tiers
- faq: FAQ section
- cta: closing form: Playfair Display ~51px heading, Inter 16px `#909394` subtext, `#2b3133` dark inputs, single coral CTA "Try [Brand] Free", Inter 14px `#909394` legal disclaimer, thin low-opacity `#ffffff` divider
- footer: secondary links + thin low-opacity `#ffffff` divider
- extra: Trust Logo Grid: 3x6 monochrome white logos on `#121719`, no card containers, ~24px height, 48px row spacing, even horizontal distribution; caption above Inter 16px `#909394` ("4,400+ in-house teams and law firms trust [Brand]")

## DO / DONT
- do: keep standard cards shadowless; restrict radii strictly to 4px, 100px, and 1600px; pair Playfair Display 500 headings (28px+) with Inter UI/body
- dont: never use "Spellbook" or trademarks; never use radii between 5px and 99px; never use gradients outside the nav diamond logo icon; never default light bg to `#ffffff` (use `#fefefe`)
