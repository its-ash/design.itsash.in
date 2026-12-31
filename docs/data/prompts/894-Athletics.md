# THEME: Athletics
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Gallery-grade monograph on black velvet editorial aesthetic; full-bleed dark flat surfaces with no visible container; chromatic color forbidden in UI (only inside editorial photography / brand mark).
- brand: Fictional brand, product, and English copy; never use "Athletics", its logo, trademarks, or product names.

## TOKENS
- light: Light-mode bg `#fefefe` where white/near-white needed; light bg -> dark text (dark mode toggle persisted via `localStorage`).
- dark: `--color-obsidian:#000000` (base page bg, hero, footer); `--color-charcoal:#1d1d1d` (elevated section bands, cards, inputs); `--color-paper-white:#ffffff` (all readable text, pill button/tag fill); `--color-ash:#d6d5d0` (1px hairline borders, dividers, input bottom-border only; never for text); semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (tags/buttons `9999px`; cards `8px`); `--shadow-sm`, `--shadow-md` defined but MUST remain unused (flat surfaces only: no shadows, gradients, glows, or elevation; separate via flat color shifts + hairlines); spacing base 8px, scale 16/24/32/48/64/128/144px; max-width 1440px; section gaps 128-144px; card pad 24px; element gap 24-32px; z-index `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`; Display serif (Feature Deck not on Google Fonts -> substitute Fraunces or Playfair Display) weight 300, 72px+ display only; Grotesque (Sohne not on Google Fonts -> substitute Inter) weights 300, 400.
- scale: `--text-body-sm`: 16px/1.5 (grotesque 300/400; 17px/1.5 body in opener); `--text-subheading`: 22px/1.3; `--text-heading`: 72px/1.1 -0.65px (serif 300); `--text-heading-lg`: 82px/1.05 -0.74px (-0.009em, serif 300); `--text-display`: 116px/1.05 -2.09px (-0.018em, serif 300).
- icons: Google Material Symbols/Icons only; no raw inline SVGs.

## COMPONENT OVERRIDES
- btn: Pill Button (`9999px` radius, `#ffffff` bg, `#000000` text, 16px grotesque 400, pad 12px 24px, no border/shadow; keep monochrome flat on hover, no color-change hover).
- card: `#1d1d1d` bg, 8px radius, 24px pad, subtle hairline border, no shadows.
- other: Specialty Tag pill (`9999px` radius, `#ffffff` bg, `#000000` text, 16px grotesque 400, pad 8px 16px, no border/shadow); Forms/Inputs (1px bottom-border only `#d6d5d0` on dark, `#ffffff` placeholder/text, no box/fill); Hairline Divider (1px solid `#d6d5d0`).

## SECTIONS
- header: Transparent/black (`#000000`), no border/shadow; left 16px grotesque 400 `#ffffff` wordmark; right-aligned links (Work, About, Approach, Careers, Contact) 16px grotesque 400 `#ffffff`, 16px column gap, no bg fill/border/underline.
- hero: Centered stack on `#000000`; large editorial mark (letterform 'A' or fictional initial filled with red/magenta-tinted editorial photo; only chromatic element) above 116px display serif 300 `#ffffff` (-0.018em tracking).
- features: 3 cards (`#1d1d1d`, 8px radius, 24px pad).
- how_it_works: 3 steps.
- testimonials: Quote cards.
- pricing: 3 tiers.
- faq: Accordion.
- cta: Final CTA with monochrome pill button.
- footer: Secondary links on `#000000`.
- extra: Section Opener two-column (`#1d1d1d` bg, 128-144px vertical pad; left ~60% small uppercase 16px grotesque 400 `#ffffff` label above 72px serif 300 `#ffffff` -0.65px; right ~35% 17px grotesque 400 `#ffffff` max-width 480px lh 1.5); Service Index List (stacked 82px serif 300 `#ffffff` -0.74px lh 1.05 names, single uppercase letter A/B/C/D 16px grotesque 400 `#ffffff` flush-left per row, no dividers/bullets).

## DO / DONT
- do: Separate via flat `#000000`/`#1d1d1d` shifts and 1px `#d6d5d0` hairlines; keep `#ffffff`/`#000000` pill buttons/tags monochrome flat; restrict display serif 300 to 72px+.
- dont: No chromatic color in UI (editorial mark/photo only); no `#d6d5d0` for text; no shadows, gradients, glows, or blur elevation; no box/fill on inputs; no color-change hover on pill buttons; no "Athletics".
