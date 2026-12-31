# THEME: Amrit Palace
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Editorial culinary hospitality; warm parchment canvas (`#d8cbb8`), midnight-roast photographic overlays (`#292622`), muted saffron accents (`#d49653`), sharp 0px cards, hairline dividers.
- brand: Invent fictional brand, product, and English copy; never use "Amrit Palace", its logo, trademarks, or real product names.

## TOKENS
- light: `--color-parchment:#d8cbb8` (`--bg-primary` canvas; use `#fefefe` where near-white needed, never pure white canvas); `--color-linen:#bfb4a3` (`--bg-secondary`); `--color-warm-stone:#b6ab9c` (`--border-default` hairlines); `--color-walnut:#978e81` (muted); `--color-espresso:#615b53`; `--color-onyx-warm:#2c2c2c` (`--text-primary`); `--color-midnight-roast:#292622` (dark overlays); `--color-saffron-glow:#d49653` (stars/active/decorative only, 2-3 per fold); semantic `--primary`, `--secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`.
- dark: `.dark` & `@media (prefers-color-scheme: dark)` invert parchment/linen and onyx-warm/midnight-roast contrast pairings while preserving `#d49653` saffron accent.
- shape: compact density; spacing scale 4/5/6/7/8/10/12/16/17/20/24/28/32/42/92/206px; `--spacing-gap` 12-16px; card pad 28px; section gap 120-160px; max-width 1440px (full-bleed sections, no centered max-width wrapper); radius: cards/sections/images 0px, buttons/tags/inputs/controls 3px; zero box-shadows (`--shadow-sm`/`--shadow-md` none).
- motion: primary `0.4s` ease, interactive `cubic-bezier(0.25, 0.46, 0.45, 0.94)`, marquee `27s` linear (signature dish scrolling only); `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`; no parallax, scroll-triggered effects, or loading sequences.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cormorant Garamond` (display serif substitute, weight 300 only, uppercase, `--font-display`) + `Inter` (Satoshi sans substitute, weights 500/700, `--font-base`).
- scale: Serif 22/26/50/65/69/115px (lh 0.80-1.20; ls -0.0400em at 115/69/65px, -0.0300em at 50px, -0.0350em at 22px, -0.0060em at 26px); Sans 12/13/14/15/42/199px (ls -0.0160em at 199px, -0.0400em at 42px, -0.0100em at 14/15px, -0.0110em at 13px, -0.0120em at 12px); tokens `--text-caption` (13px/1.3/-0.143px), `--text-body` (15px/1.4/-0.15px), `--text-body-lg` (26px/1.2/-0.156px), `--text-subheading` (42px/1/-1.68px), `--text-heading-sm` (50px/0.9/-1.5px), `--text-heading` (65px/0.85/-2.6px), `--text-heading-lg` (69px/0.9/-2.76px), `--text-display` (115px/0.8/-4.6px).
- icons: Google Material Symbols only (15px filled saffron stars, chevrons, gift icon).

## COMPONENT OVERRIDES
- btn: Ghost Outlined (transparent bg, 1px solid `#2c2c2c` light / `#d8cbb8` dark overlays, sans 500 14px uppercase, -0.14px ls, 20px v/h pad, 3px radius, no shadow); Text Link (no bg/border, underline on hover, sans 500 13-15px uppercase, context color).
- card: Testimonial Card (`#d8cbb8` bg matching canvas, 0px radius, pad 52px top / 28px sides / 32px bottom, no shadow/border, 5 saffron stars, sans 500 14px `#2c2c2c` body, micro caps source top-right, `#978e81` author); Menu Item Card (transparent bg, no border, 0px container pad, 16px internal gap, image + serif 300 or sans 500 name + body-sm description).
- other: Editorial Heading (serif 300, 50-115px, uppercase, lh 0.8-0.9, ls -0.0400 to -0.0300em, `#d8cbb8` on dark / `#2c2c2c` on light); Image Overlay Container (100vh image, gradient `transparent` to `rgba(41,38,34,0.7+)`, top-left/centered `#d8cbb8` text); Star Rating Widget (floating white card with subtle border, 5 filled 15px saffron stars, large sans 700 score, sans 500 13px source label); Section Divider Rule (1px solid `#b6ab9c` full-width, 0 v-pad); Caption Label (sans 500 12px uppercase, -0.144px ls, `#978e81` or `#d8cbb8`); Hero Meta Label (sans 500 12-14px uppercase, -0.14px ls, flanks hero heading).

## SECTIONS
- header: Transparent floating nav over hero (no bg bar); logo mark left; center-left links (`Home`, `Catering`, `Gift Cards`, `About`, `Contact`, sans 500 14px uppercase `#d8cbb8`, -0.14px ls); right: `Menu` link, 3px square icon button, `Order Now` + chevron, gift icon.
- hero: Full-bleed dark photo overlay (`rgba(41,38,34,0.7+)`), 199px sans 500 wordmark (`-0.0160em` ls), flanking Hero Meta Labels, Ghost Outlined CTA.
- features: 3 sharp-cornered flat cards with `#b6ab9c` hairlines.
- how_it_works: 3 steps in left-aligned editorial rhythm.
- testimonials: Horizontal Testimonial Card row on `#d8cbb8` parchment + floating Star Rating Widget.
- pricing: 3 tiers.
- faq: Accordion.
- cta: Full-bleed atmospheric / parchment CTA with Ghost Outlined button.
- footer: Secondary links, hairline dividers.
- extra: Signature dish 27s linear marquee; Menu Item Card showcase; alternating full-bleed Image Overlay Containers and parchment sections.

## DO / DONT
- do: Keep serif at weight 300 (use sans 700 for emphasis); uppercase + tight tracking on 50px+ headings; saffron only for stars/active/decorative (2-3 per fold); 0px cards/sections/images, 3px buttons/tags/controls; 1px `#b6ab9c` hairlines; left-align body 14px sans 500 `-0.0100em`.
- dont: Never round cards; no box-shadows/elevation; no second accent; no body <13px or >16px; no centered body paragraphs; no filled solid chromatic buttons; no pure `#000000` text; no UI gradients (dark photo overlay only); no bold serif or extra display faces; no parallax or scroll triggers.
