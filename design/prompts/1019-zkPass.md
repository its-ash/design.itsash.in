# THEME: zkPass
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark encrypted terminal meets editorial broadsheet
- brand: invent fictional brand/product/copy in English; never use "zkPass", logo, trademarks, or product names ("TransGate", "TransGate SDK", "$ZKP")

## TOKENS
- light: fallback canvas `#fefefe` (never pure white); enforce dark-text contrast pairing
- dark: `--primary:#c5ff4a`; `--secondary:#597321`; `--bg-primary:#060606`; `--bg-secondary:#1f1f1f` (card); `--bg-tertiary:#252525` (raised); `--bg-hover:#313131`; `--text-primary:#ffffff`; `--text-secondary:#e5e5e5`; `--text-muted:#7a7a8a`; `--text-caption:#8a8a8a`; `--border-default:#252525`; `--border-strong:#3d3d3d`; `--border-accent:#c5ff4a`; `--text-success:#c5ff4a`; `--text-error:#ff4a4a`; `--border-error:#ff4a4a`; `--border-success:#c5ff4a`; `--color-void:#000000`; `--color-olive-depth:#597321`; `--color-moss-shadow:#314013`; `#c5ff4a` accent restricted strictly to 3 roles: filled CTA, glowing border, 1 italic accent word per headline
- shape: `--radius-sm:2px` (tags); `--radius-md:4px`, `--radius-lg:4px` (buttons 4px, cards 0px, pills 9999px); `--shadow-glow:0 0 8px 0 rgba(197,255,74,0.45)` (only shadow allowed; separate surfaces via border color steps); `--spacing-gap:16px`; `--z-dropdown`, `--z-modal`, `--z-toast`; nav max-width 1280px
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(.4,0,.2,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts PT Serif (300), Inter Tight (400/500/600), JetBrains Mono (400/500/600)
- scale: Display PT Serif 300, negative tracking (`-0.025em` at 56px -> `-0.035em` at 130px; hero 89px lh 0.94 ls -3.1px), lh 0.88-0.95, OpenType `"liga","dlig"`; UI Inter Tight uppercase labels 0.18-0.26em tracking (nav 13px 500 0.18em, eyebrow 11px 500 0.22em, body 14px 400 lh 1.55); Code JetBrains Mono 13px lh 1.55
- icons: Google Material Symbols; no inline SVGs or local icon files except the single pointillist dotted-globe SVG hero illustration (white dots opacity 0.4-0.7)

## COMPONENT OVERRIDES
- btn: lime CTA `#c5ff4a` fill with `--shadow-glow`, 4px radius, dark ink text
- card: `#1f1f1f` bg, 1px `#252525` border, 0px radius (40px padding on feature cards), elevation via border steps
- other: bottom code-block panel inside feature cards using JetBrains Mono + `#c5ff4a` tokens + status pill

## SECTIONS
- header: sticky, black bg, 1px `#252525` bottom border, 64px height, max-width 1280px centered; left PT Serif 300 20px white wordmark; center 5 ghost uppercase Inter Tight 13px 500 0.18em white nav items; right lime CTA with glow
- hero: `#060606` canvas; bracket eyebrow `[ BUILT FOR HUMANS & AGENTS ]` Inter Tight 11px 500 uppercase 0.22em `#7a7a8a`; PT Serif 300 89px lh 0.94 ls -3.1px white headline with 1 italic `#c5ff4a` accent word; Inter Tight 14px 400 lh 1.55 `#e5e5e5` max-width 480px centered body; dotted-globe SVG (white dots opacity 0.4-0.7) behind headline; lime CTA below; full-width 6px `#c5ff4a` divider bar beneath hero
- features: 3 sharp cards (`#1f1f1f`, 1px `#252525`, 40px padding, 0px radius), tracked metadata label, PT Serif 300 32-40px title, Inter Tight 14px body, bottom JetBrains Mono code-block panel with lime tokens + status pill
- how_it_works: 3 steps, numbered metadata labels, serif titles, body text, left/right mirrored layout
- testimonials: 2-3 monochrome cards with quote, author, role, border separation
- pricing: 3 tiers; middle tier highlighted with `#c5ff4a` border/glow, feature lists, CTA per tier
- faq: accordion with expand/collapse, focus states, `aria-expanded`
- cta: centered headline with 1 italic `#c5ff4a` accent word + lime CTA button
- footer: monochrome secondary links, wordmark, copyright

## DO / DONT
- do: restrict `#c5ff4a` to filled CTA, glowing border, and 1 italic accent word per headline; separate surfaces via border steps; enable PT Serif OpenType `liga`/`dlig`; use dotted-globe SVG as sole large graphic
- dont: no pure white light background (use `#fefefe`); no drop shadows except `--shadow-glow` on CTAs; no photographs; no inline SVGs other than dotted globe; no "zkPass" branding or product names
