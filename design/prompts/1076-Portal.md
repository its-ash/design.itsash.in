# THEME: Portal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-first obsidian cosmos; stark `#000000` void canvas, `#0f0f13` elevated slabs, uniform 10px geometry, single `#b296f8` violet action accent
- brand: invent fictional brand, product, and English copy; never use "Portal" or real brand names, logos, or trademarks; BEM naming throughout

## TOKENS
- light: define light tokens for completeness via toggle (`#fefefe` near-white instead of `#ffffff`, dark-on-light pairing), dark is default
- dark: `--color-void-black:#000000` (`--bg-primary`); `--color-obsidian-surface:#0f0f13` (`--secondary`, `--bg-secondary`); `--color-carbon-border:#292929` (`--border-default`); `--color-graphite-card-edge:#1d1d1d`; `--color-ash-mist:#2a2a36`; `--color-platinum-text:#e6e6e6` (`--text-primary`, body); `--color-foil-highlight:#ffffff` (display headings, brand marks, primary btn text); `--color-steel-muted:#9e9e9e` (`--text-secondary`, eyebrows); `--color-portal-violet:#b296f8` (`--primary` sole action fill, icon strokes); `--color-wisteria:#594b7c`; `--color-indigo-plum:#4b3f71` (violet badge border); `--color-lavender-mist:#ede9fe` (violet/pink badge text); `--color-fuchsia-ink:#571c60` (pink badge border); `--color-verdant-edge:#0e4f26` (`--border-success`, success badge border); `--color-mint-whisper:#dcfce7` (`--text-success`, success badge text); `--color-cobalt-vein:#264264` / `--color-deep-tide:#06425d` (info badge border); `--color-ice-blue:#dbeafe` (info badge text); error `#f87171` (`--text-error`, `--border-error`)
- shape: base 4px (compact density); `--spacing-gap:16px`; max-w 1200px; section-gap 48px; card-pad 16px; elem-gap 16px; uniform `--radius-sm/md/lg:10px` across ALL elements (cards, btns, badges, inputs, nav); shadows: `--shadow-sm:rgba(0,0,0,0.05) 0px 1px 2px 0px` (primary btn), `--shadow-md:rgba(178,150,248,0.2) 0px 25px 50px -12px` (all cards); z-index: dropdown 100, modal 200, toast 300
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; smooth scroll for anchor links; `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Suisse Intl substitute), weights 400,500,600,900
- scale: caption `12px/1.5` 500 tracking `0.20em` (eyebrows, badges); body-sm `14px/1.43` 400 tracking `0.05em`; body `16px/1.5` 400 tracking `0.05em`; subheading `18px/1.56` 600 tracking `0.05em`; heading-sm `36px/1.11` 900 tracking `-0.025em`; heading `48px/1.11` 900 tracking `-0.025em`; display `72px/1.00` 900 tracking `-0.025em`
- icons: Google Material Symbols/Icons; line-based thin-to-medium stroke in `#b296f8` or `#e6e6e6`

## COMPONENT OVERRIDES
- btn: Primary `#b296f8` bg, `#ffffff` text, 14px 500, pad `16px 24px`, 10px radius, `--shadow-sm`; Ghost: transparent bg, 1px `#292929` border, `#e6e6e6` text, 14px 500, pad `16px 24px`, 10px radius
- card: `#0f0f13` bg, 1px `#1d1d1d` border, 10px radius, 16px pad, violet `--shadow-md` (`rgba(178,150,248,0.20) 0px 25px 50px -12px`); top image flush with 0px own radius (clipped by card); title 18px 600 `#ffffff`, body 16px 400 `#e6e6e6`
- other: Badge: transparent fill, 1px saturated border, desaturated pastel text, 12px 500, tracking `0.20em`, pad `2px 10px`, 10px radius (Success `#0e4f26`/`#dcfce7`; Info `#264264` or `#06425d`/`#dbeafe`; Violet `#4b3f71`/`#ede9fe`; Pink `#571c60`/`#ede9fe`); Section Eyebrow: all-caps 12px 500 tracking `0.20em` `#9e9e9e`; Input: 10px radius, `#292929` border, violet focus ring

## SECTIONS
- header: top bar on `#000000` or `#0f0f13`; left white brand mark in 10px radius container + 600 `#ffffff` fictional wordmark; center 14px 400 `#e6e6e6` links (8px spacing, 10px pill radius, no underline); right contact CTA + mobile hamburger with focus management + theme toggle
- hero: full-viewport-height abstract violet/indigo gradient or illustrated scene; upper-left overlaid text block: eyebrow, 72px 900 `#ffffff` display headline, subtext, 2 CTAs (filled `#b296f8` + ghost)
- features: 3-col grid, 16px gap; `#0f0f13` cards with flush top abstract violet/indigo illustration, 18px 600 `#ffffff` title, 16px 400 `#e6e6e6` body, violet shadow
- how_it_works: 3 steps with `#b296f8` numbered indicators, titles, descriptions
- testimonials: cards with quote, author, role, avatar placeholder, `#0f0f13` + violet shadow
- pricing: 3 tiers with feature lists, price, CTA; middle tier highlighted with `#b296f8` border or glow
- faq: keyboard-operable accordion with Material Symbols expand/collapse icons
- cta: centered headline, subtext, primary `#b296f8` CTA, violet glow background accent
- footer: dark `#0f0f13` surface, multi-col secondary links, brand mark, copyright
- extra: Announcement Bar (above header): full-width `#0f0f13` slim band, 8px v-pad, `#e6e6e6` 14px text, optional Material Symbols close icon

## DO / DONT
- do: use `#b296f8` as sole chromatic action fill; set display heads 48-72px weight 900 (`-0.025em`, `1.00-1.11` leading); give every card `rgba(178,150,248,0.20) 0px 25px 50px -12px` shadow; use 10px radius uniformly across ALL elements; keep canvas `#000000`, elevated `#0f0f13`, borders `#292929`/`#1d1d1d`; track body `0.05em` & captions/badges `0.20em`; keep section gap >=48px
- dont: never use "Portal" or real brand trademarks; never introduce a second accent color; never use 400-600 weight for display headings; never use neutral gray card shadows; never use any radius other than 10px; never use `#ffffff` for body copy (use `#e6e6e6`); never put light text on light badge fills or dark text on dark borders; never add JS form validation/modal logic beyond explicit request (ask user if needed)
