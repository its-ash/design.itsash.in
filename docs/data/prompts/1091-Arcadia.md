# THEME: Arcadia
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: botanical enterprise SaaS, deep forest Canopy + Cream Paper palette, Mint Pulse + Orb Violet accents, diagrammatic/isometric visual language
- brand: fictional product; invent brand name, product, English copy; forbid "Arcadia", real logo, trademarks, or product names

## TOKENS
- light: `--primary`/`--color-canopy:#104336`; `--secondary`/`--color-mint-pulse:#0fff87`; `--bg-primary:#f3f1ec` (Cream Paper canvas, never `#ffffff`; `#fefefe` where near-white needed); `--bg-secondary:#ffffff` (Sheet White cards/nav); `--text-primary:#101f1e` (Bark); `--text-secondary:#535e5d` (Slate); `--border-default:#afc4bf` (Sage Mist); `--color-pale-sage:#c2cec8`; `--color-orb-violet:#7c18d3`; `--color-ink:#000000`; `--color-charcoal:#333333`; `--color-muted-slate:#798281`; `--color-hero-wash:linear-gradient(212.12deg, #afc4bf 14.83%, #e8e7f5 52.99%, #f1eee9 79.47%)`; isometric bg `#e8f0ec` to `#f1eee9`; semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; canvas `#0d1a17`, cards `#162420`, light cream text, muted sage borders; retain `#0fff87` Mint Pulse and `#7c18d3` Orb Violet accents with verified legibility
- shape: `--radius-sm:4px` (inputs); `--radius-md:8px` (buttons); `--radius-lg:16px` (cards; 3D orbs 16-24px); `9999px` (network-diagram pill labels only); `--shadow-sm`/`--shadow-md` minimal/unused (no shadows on cards or buttons); max-w 1200px centered (hero & announcement full-bleed); section gap 80-120px; card pad 24-40px; logo gap 40-80px; `--spacing-gap`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-dm-sans:'DM Sans'` (Google Fonts, 300/400/500/700, OpenType `"ss01" on`; fallback Inter)
- scale: display 48-56px 300 `-0.02em` `#000000`; pricing price 36px 500; sub-headlines 18-24px 500 `0.01em`; body 16px 400 lh 1.5 Bark/Slate; hero copy 16-18px 400 Slate; nav/btn 14-15px 400/500; announcement 13-14px 400; eyebrows & network labels 13px 700 uppercase `0.07em` in Mint Pulse / Canopy / Orb Violet
- icons: Google Material Symbols/Icons only (no inline SVGs/local files)

## COMPONENT OVERRIDES
- btn: 8px radius, `15-16px 24px` pad, DM Sans 14-15px 500, no gradient/shadow; Primary CTA (`#104336` Canopy fill, `#ffffff` text); Mint Accent Button (`#0fff87` Mint Pulse fill, `#101f1e` Bark text; reserved for single most important action per screen); Ghost/Outlined (transparent, 1px Canopy or Sheet White border, brand text)
- card: `#ffffff` Sheet White, 16px radius, 1px `#afc4bf` Sage Mist border, no shadow, 24-40px padding
- other: inputs 4px radius; network pill labels `#ffffff` bg, 13px 700 uppercase `0.07em`, `4px 12px` pad, `9999px` radius

## SECTIONS
- header: Announcement Bar (full-bleed `#104336`, 8-12px v-pad, centered white 13-14px 400, optional right-arrow link) + sticky Top Nav (`#ffffff`, 64-72px h, Canopy wordmark left, 14-15px 400 items with caret dropdowns, ghost "Sign in", filled Canopy "Request demo")
- hero: full-bleed `#f3f1ec` with `--color-hero-wash`, centered 48-56px 300 `#000000` headline, 16-18px `#535e5d` copy, Canopy CTA, optional centered ~80%-width dashboard mockup
- features: 3 Sheet White cards (eyebrow, heading, body, Material icon)
- how_it_works: centered headline + 3 numbered steps (icons, titles, descriptions; flex row -> col on mobile)
- testimonials: 3 Sheet White cards (quote, name, role, Material Symbols avatar placeholder; no shadows)
- pricing: 3 Sheet White cards (tier name, 36px 500 price, check-icon features, CTA); middle tier highlighted with Mint Accent Button CTA
- faq: accordion (questions `#101f1e`, answers `#535e5d`, CSS transitions)
- cta: centered headline + copy + Mint Accent Button (`#0fff87`) on Cream Paper or gradient bg
- footer: `#104336` Canopy bg, white 13-15px text, 80-120px v-pad, multi-col links, white wordmark, white-outline Material Symbols social icons
- extra: Logo Strip (6-8 monochrome `#101f1e` partner logos, 40-80px col gap, no captions); Network Diagram (Cream Paper bg, eyebrow + 48px 300 headline, floating 16-24px-radius 3D orbs in `#7c18d3`/`#0fff87`/pale lavender, 1px dotted `#afc4bf` connectors + white 9999px pill labels); Isometric Feature (2-col split: 3D illustration left on `#e8f0ec`->`#f1eee9` gradient, text right, no card borders)

## DO / DONT
- do: DM Sans 300 display `-0.02em`; uppercase 13px 700 `0.07em` eyebrows; Mint Accent Button once per screen; separation via color step + 1px `#afc4bf` borders; diagrammatic/violet-orb illustrations
- dont: no drop shadows on cards/buttons; no gradients on buttons, cards, or text backgrounds (hero/isometric sections only); no photography; no pure white page canvas
