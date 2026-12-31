# THEME: Ameba
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cold midnight supply-chain intelligence SaaS; deep `#00052e` space, electric `#0428cb` CTAs, atmospheric `#34fcff` cyan dot glow, hairline precision without drop shadows.
- brand: Invent fictional supply-chain intelligence SaaS brand, product, and English copy; never use "Ameba", its logo, trademarks, or real product names.

## TOKENS
- light: `--color-midnight-ink:#00052e` (canvas, hero/feature bg); `--color-signal-blue:#0428cb` (`--primary` CTA fill, active timeline bars, particle viz only); `--color-arc-cyan:#34fcff` (atmospheric glow & status dot only); `--color-halo-violet:#afb4db` (radial gradient midtone); `--color-carbon:#222222` (dark text on light); `--color-slate-body:#4f5166` (body text on light); `--color-fog:#6b6b83` (muted, helper, ghost nav links); `--color-mist:#8185a0` (tertiary/disabled); `--color-silver-border:#dbdcdf` (light hairlines); `--color-paper:#fefefe` (light sections/product surfaces; `#ffffff` allowed for product paper token); hero radial `#06105a` -> `#00052e`; semantic `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: `.dark` & `@media (prefers-color-scheme: dark)` enforce cold dark/light contrast pairings across midnight-ink and paper surfaces.
- shape: max-width 1200px; `--spacing-gap:10px`; card pad 20px; section gap 80px; `--radius-sm:4px`, `--radius-md:8px`, `--radius-lg:8px` (max 8px everywhere); `--shadow-sm`/`--shadow-md` subtle or none (hairline borders + radial glow instead of card shadows).
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` / `GT America` substitute for F37 Bolton (display/headlines wt 300, negative ls), `Inter` substitute for Open Sauce Sans (body), `IBM Plex Mono` (micro-labels/data/timestamps), bound to `--font-base` + component font vars.
- scale: `--text-micro:11px`, `--text-caption:14px`, `--text-body-sm:16px`, `--text-body:18px`, `--text-subheading:27px`, `--text-heading-sm:35px`, `--text-heading:40px`, `--text-heading-lg:54px`, `--text-display:59px`; tracking -0.019em at 54-59px (-1.12px at 59px), -0.014em at 35px, -0.012 to -0.015em at 27-33px, 0.05em eyebrows, 0.077-0.091em (0.08em) mono micro-labels.
- icons: Google Material Symbols/Icons only (chevrons, status/feedback icons).

## COMPONENT OVERRIDES
- btn: Primary CTA (`#0428cb` fill, white text, 14px display font wt 400, 8px radius, 20px v/h pad, no border); Ghost nav links (text-only uppercase 13-14px, 0.05em ls, `#6b6b83` -> `#ffffff` hover on dark); Sign-in link (uppercase white text, no chrome).
- card: Floating Notification Card (solid `#00052e` fill, 1px `#6b6b83` or `#4f5166` border, 8px radius, 20px pad, no shadow; 8px status dot `#34fcff` success / amber delay; IBM Plex Mono 11-13px 0.08em ls `#6b6b83` label; sans 13-14px white body); standard cards use hairline borders, no shadows.
- other: Status Pills/Tags (4px radius, IBM Plex Mono 11px 0.08em ls, muted green/red/gray tints).

## SECTIONS
- header: Fixed top nav: wordmark left; centered uppercase links (`PRODUCT`, `CUSTOMER TYPES`, `COMPANY`, `RESOURCES`, `SECURITY`) in `#6b6b83`; right: language selector with chevron, `SIGN IN`, Primary CTA.
- hero: `#00052e` bg with radial gradient `#06105a` -> `#00052e` + cyan dot particle sphere behind centered 59px wt 300 white headline (`-1.12px` ls), 18px `#6b6b83` subtext, and floating notification cards scattered at edges.
- features: 3 cards on dark/light rhythm; eyebrow 14px 0.05em ls (`#34fcff` on dark or `#0428cb`), 40px wt 300 headline.
- how_it_works: 3 steps with `#0428cb`/`#34fcff` diamond markers, mono timestamps, sans event text.
- testimonials: Hairline-bordered cards, no shadows.
- pricing: 3 tiers with Status Pills/Tags.
- faq: Accordion with focus states.
- cta: Dark band with Primary CTA.
- footer: Minimal secondary links.
- extra: Rhythm flows from full-bleed dark hero -> dark feature band with gradient transition -> light `#fefefe` product showcase.

## DO / DONT
- do: Strictly cold palette; solid `#00052e` dark cards with 1px hairline borders; use gradients only for hero atmosphere and section transitions.
- dont: Never use `#34fcff` for text, buttons, or borders; no warm brand hues; no drop shadows on cards/panels; no radius >8px and no pill buttons; no semi-transparent white fills on dark cards; no gradient fills on UI elements.
