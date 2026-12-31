# THEME: Automate Supplier Payments (Butcher Paper Bakery Ledger)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Honest ledger on butcher paper; default light theme; confident, slightly retro, unapologetically saturated; warm cream surface layering with 1px hairline black borders and a single school-bus yellow action accent; handmade rather than enterprise; documentary warm-toned lifestyle photography.
- brand: Invent a fictional brand name, product name, and all English copy (e.g., PayBridge, LedgerFlow, SettleUp); NEVER use any real brand name, logo, trademark, or product name.

## TOKENS
- light: `--color-buttercream:#fff6d2` (`--bg-primary`, Level 0 canvas, warm cards; `#fefefe` only if near-white needed, never `#ffffff` canvas); `--color-marigold:#ffd801` (`--primary`, primary CTA fill only); `--color-ink-black:#000000` (`--text-primary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, Level 3 ink, icon strokes, outlines); `--color-bone-white:#ffffff` (`--bg-secondary`, Level 1 card surface, reversed text on dark); `--color-char:#666664` (`--secondary`, `--text-secondary`, muted fills, input placeholder); `--color-oat:#cccbc7` (Level 2 surface, neutral borders, dividers); `--color-fawn:#dcdce6` (quiet cool-tinted secondary surface/divider).
- dark: Define dark tokens under `@media (prefers-color-scheme: dark)` and/or `.dark` preserving light/dark contrast pairing.
- shape: `--radius-sm:16px` (inputs); `--radius-md:20px` (cards); `--radius-lg:9999px` (buttons, tags); `--shadow-sm:none`; `--shadow-md:rgba(70, 58, 0, 0.1) 0px 4px 12px 0px` (floating UI only); borders 1px `#000000` hairlines, 1.5px `#000000` (or `#cccbc7` on inputs) interactive; spacious 4px base (`--spacing-4` to `--spacing-236`: `4,8,12,16,20,24,28,32,36,48,60,72,80,120,132,236`), max-width 1200px, section gap 80px, `--spacing-gap:24px`, card pad 32px; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Champ (subs: Roboto Slab, Zilla Slab, Bitter) weights 500/800 for display/headlines; DM Sans (`--font-base`, subs: Inter, Manrope) weights 400/500/700 for body/UI; DM Mono (subs: IBM Plex Mono, JetBrains Mono) weight 400 for numerical/ledger/currency data.
- scale: caption 10px/1.5/+0.016em; body 16px/1.5; subheading 20px/1.4/-0.02em (-0.4px); heading-sm 26px/1.2/+0.01em (Champ 500); heading 38px/1.16/+0.01em (Champ 800); heading-lg 54px/1.01/+0.01em (Champ 800); display 72px/1.01/+0.01em (Champ 800); mono 18px/1.20/+0.01em (DM Mono 400).
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Full 9999px pill, DM Sans 16px 500; Primary Filled (Marigold `#ffd801`, text `#000000`, pad 20px 32px); Secondary Outlined (transparent, 1.5px solid `#000000`, text `#000000`, pad 12-20px 32px); High-emphasis Secondary Filled (`#000000` bg, `#ffffff` text, pad 20px 32px). Pair every Marigold CTA with a black-outlined pill partner.
- card: Surface Card (`#ffffff` bg, 20px radius, 32px pad, optional floating shadow only if floating UI); Warm Card (`#fff6d2` bg, 20px radius, 32px pad, no border); Stat Callout (Champ 54px 800 number, DM Sans 16px 400 label, DM Mono 18px currency).
- other: Input (`#ffffff` bg, 1.5px solid `#cccbc7`, 16px radius, 16px pad, DM Sans 16px 400, placeholder `#666664`, focus border `#000000`); Tag/Badge (`#fff6d2` or `#000000` bg, `#000000` or `#ffffff` text, 9999px radius, pad 6px 16px, DM Sans 13-16px 500); Section Divider (1px `#000000` line or 80px gap); UI mockups as white cards inset in cream sections.

## SECTIONS
- header: `#fff6d2` bar, ~64px height, left logo, center links (DM Sans 16px 400 `#000000`), right action buttons; no border or shadow.
- hero: Full-bleed viewport documentary photo with warm dark scrim; centered Champ 72px 800 `#ffffff` headline; DM Sans 18-20px `#ffffff` subtext; centered Marigold `#ffd801` pill CTA + black-outlined secondary pill.
- features: 3-column grid, 24px gap, 20px-radius 32px-pad cards; Material icon + Champ 26px 800 heading + DM Sans 16px 400 body.
- how_it_works: 3 numbered steps with Material icons and descriptions on alternating cream/white surfaces.
- testimonials: 2-3 quote cards (20px radius, 32px pad) with avatar, name, role.
- pricing: 3 tiers (Starter, Growth, Enterprise) with feature lists and pill CTAs.
- faq: Accordion Q&A with smooth transitions and `aria-expanded`.
- cta: Centered headline + Marigold pill button on `#fff6d2` cream or `#000000` ink surface.
- footer: Secondary links, fictional brand name, copyright.

## DO / DONT
- do: Reserve `#ffd801` exclusively for the single primary CTA per surface paired with a black-outlined pill secondary; use Champ 800 at 38-72px and 500 at 26px; layer surfaces `#fff6d2`->`#ffffff`->`#cccbc7`->`#000000`; express semantic state via borders/icons rather than chromatic hue; keep 80px section gaps and 24px element gaps.
- dont: No blue/green/red accents; no multiple yellow shades; no shadows on cards/content blocks; no DM Sans headlines or body text >24px; no `#ffffff` page canvas; no gradients, illustrations, or 3D renders; no cool grays for surfaces; no mixed radii within a component category.
