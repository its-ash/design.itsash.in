# THEME: Adora
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: ~87% achromatic quiet white canvas punctuated by Electric Violet CTAs and impressionist pastel oil-painting washes; oversized 40-64px radii; hairline elevation with near-zero shadows; clean product-UI screenshot hero.
- brand: Invent fictional brand name, product, and English copy; never use "Adora", its logo, trademarks, or product names.

## TOKENS
- light: `--color-electric-violet:#592eff` (1 filled CTA/viewport, active link borders, selected badge strokes); `--color-midnight-plum:#21164c` (headlines, wordmark); `--color-obsidian-charcoal:#353241` (body, list items, 1.5px icon strokes, default borders/dividers, mono partner logos); `--color-slate-smoke:#5f5f69` (secondary body, muted helper, metadata, placeholders, optional logo kicker); `--color-pearl-mist:#e0e0db` (1px hairline borders on buttons/cards/inputs/nav-pill, dividers); `--color-soft-concrete:#eeeeee` (L2 recessed surface, secondary button bg, disabled controls, alt bands); `--color-pure-white:#fefefe` (L0/L1 canvas, card/nav-pill/panel bg, text on violet; also `#ffffff` noted for L0/L1 surfaces, use `#fefefe` instead of `#ffffff` where near-white needed); `--color-sky-tint:#bcf2ff` (L3 atmospheric wash, squiggle/painterly fill); `--color-lime-spritz:#dfff9d`, `--color-cotton-candy:#ffaae6` (decorative pastel painterly washes, squiggle underline fills); `--color-neon-cyan:#2ed6ff`, `--color-lime-pop:#a2ea13`, `--color-magenta-pulse:#f843c2` (tag badge strokes and small icon accents). Shadows: avoid drop shadows; when used, neutral rgba at 4-8% opacity only.
- dark: Invert L0 canvas to deep violet-tinted dark derived from `#21164c` family; cards slightly lighter; light text; subtle borders; keep `#592eff` action color; slightly desaturate pastel accents; tone down painterly backdrops or replace with subtle gradient washes; preserve contrast pairings.
- shape: base `4px`; spacing scale `4,8,12,16,20,24,32,40,48,60,100px`; max-width `1200px`; section gap `80px` (no visible rule); card padding `32px`; element gap `12px`; radii: buttons `8px`, inputs `12px`, cards `40px`, nav-pill `40px`, product frame `40-64px` (`64px`), tag badges `200px` (stadium).
- motion: `transition: var(--transition-normal)` respecting `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: Display: `PolySans` (Google Fonts sub: `General Sans` Bold or `Plus Jakarta Sans` 700), weights `600,700`, lh `1.10,1.20`. Body/UI: `Plus Jakarta Sans` (sub: `Inter`), weights `400,500,600,700`, lh `1.00,1.10,1.60`. Universal `-0.02em` letter-spacing across all sizes.
- scale: `--text-caption` `14px/1.6/-0.28px` (badges, uppercase kicker); `--text-body-sm` `16px/1.6/-0.32px` (buttons/nav weight 500); `--text-body` `18px/1.6/-0.36px` (paragraphs weight 400); `--text-subheading` `20px/1.6/-0.4px` (logo wordmark weight 600); `--text-heading-sm` `32px/1.1/-0.64px` (sub-headings, feature headings `28-32px`); `--text-heading` `38px/1.1/-0.76px`; `--text-heading-lg` `58px/1.1/-1.16px`; `--text-display` `68px/1.1/-1.36px`.
- icons: Google Material Symbols (thin-stroke 1.5px `#353241` geometric line style); permitted single reusable decorative SVG exception: hand-drawn wavy squiggle underline stroke beneath 1-2 display headline words (`#ffaae6`, `#bcf2ff`, or `#dfff9d`), below baseline, extending 4-8px past word edges. Zero photography, 3D renders, or stock imagery.

## COMPONENT OVERRIDES
- btn: Primary: `#592eff` bg, `#fefefe` text, Plus Jakarta `16px/500`, pad `10px 20px`, radius `8px`, borderless. Ghost: transparent bg, `1px solid #e0e0db`, `#353241` text/icon (play triangle prefix), `16px/500`, pad `10px 20px`, radius `8px`. Learn More Ghost Link: underlined `#353241` text, `16px/500`, no bg/border.
- card: Feature Card: `#fefefe` bg, `1px solid #e0e0db`, radius `40px`, pad `32px`, zero drop shadow; large rounded product-screenshot image top, `#21164c` heading (`28-32px` 700), `#353241` body (`18px/1.6`), Learn More link bottom.
- other: Floating Nav Pill: white `40px`-radius pill, `1px solid #e0e0db`, never full-bleed bar; spiral/swirl continuous-line icon (`#592eff`) + `#21164c` wordmark (`20px/600`); links (`Product`, `Resources` w/ chevron dropdowns, `Pricing`, `Request demo`, `Login`) `#353241` `16px/500`; right filled `#592eff` `Get Started` CTA; collapses to hamburger/simplified pill on mobile. Product Showcase Frame: `40-64px` radius holding dashboard screenshot on full-bleed painterly backdrop (`#bcf2ff`, `#dfff9d`, `#ffaae6`), decorative only (never behind text). Tag Badge: `200px` radius, pad `6px 12px`, transparent/very light fill, `1px` border + matching `14px/500` text in `#2ed6ff`/`#a2ea13`/`#f843c2`. Input: white bg, `1px solid #e0e0db`, radius `12px`, pad `12px 16px`, placeholder `#5f5f69`, focus `1.5px solid #592eff`, no glow ring. Social Proof Strip: centered monochrome `#353241` partner logos `<=28px` tall, optional `#5f5f69` `14px` uppercase kicker.

## SECTIONS
- header: Floating white `40px`-radius pill nav above content (logo lockup, nav/dropdown links, filled `#592eff` Get Started CTA, theme toggle).
- hero: Centered text stack on white canvas (`#21164c` 700 headline w/ pastel squiggle underline on 1-2 words, subhead, dual-button row: filled violet + ghost) above full-bleed product showcase frame over painterly pastel backdrop; optional monochrome social proof logo strip.
- features: 3-column equal grid of `40px`-radius Feature Cards (product screenshot, `#21164c` heading, body, Learn More link).
- how_it_works: 3 steps (number/icon, title, description); flex row desktop, column mobile.
- testimonials: Centered quote(s) with author name/role on white canvas, subtle `1px #e0e0db` card styling.
- pricing: 3 tiers in flex row; middle tier highlighted with `#592eff` border or badge; name, price, feature list, CTA per tier.
- faq: Accessible accordion (`details`/`summary` or ARIA toggle) with internal `1px` dividers.
- cta: Centered headline, subhead, single filled `#592eff` button.
- footer: Logo lockup, secondary link columns, Material Symbols social icons, copyright.

## DO / DONT
- do: Ration `#592eff` to 1 filled CTA/viewport + active-link borders/selected badge strokes; set display headings `#21164c` 700; apply `-0.02em` tracking everywhere; use `40px`/`64px` card/frame radii; keep nav as floating `40px`-radius pill; restrict pastels to painterly backdrops and squiggle underlines.
- dont: Never use `#592eff` on text or page-bg tint; never use `#bcf2ff`/`#dfff9d`/`#ffaae6` as button fills, text colors, or behind text blocks; never set body text in `#000000` (use `#353241`); never elevate cards with drop shadows; never mix 8-12px buttons with sharp square cards; never add a 3rd display font, serif, stock photo, or 3D render.
