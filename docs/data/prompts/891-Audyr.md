# THEME: Audyr Monochrome Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typeset monograph on cold-pressed paper; near-monochrome black ink on white stock, hairline rules, editorial breathing room; light-default with mandatory dark mode; no brand color accent, no gradients, no illustrations; typography carries all hierarchy.
- brand: Fictional SaaS product; invent fictional brand name, product, and all English marketing copy; never reference "Audyr", its logo, trademarks, or product names.

## TOKENS
- light: `--color-ink:#262626` (primary action fill); `--color-pure-paper:#ffffff` (card/elevated); `--color-soft-mist:#ededed` (1px borders, dividers, input outlines); `--color-charcoal:#171717` (secondary dark surface, highlighted pricing card); `--color-ash:#686868` (secondary text, nav links); `--color-slate:#515151` (tertiary text, icon strokes); `--color-muted:#737373` (helper/caption); `--color-fog:#929292` (placeholder, disabled, desaturated logos); `--color-chalk:#cbcbcb` (shadow residue, ultra-low markers, dark-card subtext); `--color-mint-whisper:#ecfdf5` (badge wash only); `--bg-primary:#ffffff` (`#fefefe` where near-white needed); `--bg-secondary:#ffffff`; `--text-primary:#262626`; `--text-secondary:#686868`; `--text-success:#16a34a`; `--text-error:#dc2626`; `--border-default:#ededed`; `--border-error:#dc2626`; `--border-success:#ecfdf5`; dark `--color-charcoal` surface pairs `#ffffff` text + `#cbcbcb` subtext.
- dark: Invert via `@media (prefers-color-scheme:dark)` and `.dark`: page canvas `#171717`-ish, card `#1f1f1f`, borders `#2a2a2a`, light text maintaining contrast pairing.
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:14px`; `--radius-xl:18px`; `--radius-pill:9999px`; `--shadow-subtle:rgba(0,0,0,0.04) 0px 1px 3px 0px`; `--shadow-subtle-2:lab(0 0 0 / 0.05) 0px 1px 2px 0px`; `--shadow-md:rgba(0,0,0,0.1) 0px 10px 15px -3px, rgba(0,0,0,0.1) 0px 4px 6px -4px`; `--shadow-xl:lab(0 0 0 / 0.1) 0px 25px 50px -12px`; `--shadow-button:inset 0 0 0 1px oklab(0.999 0 0 / 0.16), 0 1px 2px oklab(0.269 0 0 / 0.24)`; spacing `--spacing-4` to `--spacing-128` (4px base: 4/8/12/16/20/24/32/36/40/48/56/64/80/96/128); max-width 1200px; section pad 80-160px; card pad 32px; element gap 16-20px; z-index `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif` (weights 400, 500, 600); global OpenType `"cv11", "ss01"`; letter-spacing `-0.025em` on every text element.
- scale: `--text-caption`: 400 12px/1.5 -0.3px; `--text-body-sm`: 400 14px/1.5 -0.35px; `--text-body`: 400 16px/1.56 -0.4px; `--text-subheading`: 400 18px/1.63 -0.45px; `--text-heading-sm`: 600 20px/1.5 -0.5px; `--text-heading`: 600 24px/1.4 -0.6px; `--text-heading-lg`: 600 30px/1.38 -0.75px; `--text-display`: 600 48px/1.11 -1.2px.
- icons: Google Material Symbols only; 24px square X-mark logo; 16px circular check `#262626` on checklists; white speech-bubble icon on chat bubble.

## COMPONENT OVERRIDES
- btn: Dark Filled primary (`#262626` bg, `#ffffff` text, 14px Inter 500, pad 10px 20px, radius 4px, `--shadow-button`, only button with visual weight); Ghost Outline secondary (transparent, 1px `#ededed` border, `#262626` text, same pad/radius).
- card: `#ffffff` surface, 1px `#ededed` border, radius 14px, pad 32px.
- other: Pill Badge (radius 9999px, pad 4px 12px, 12px Inter 500; default `#ededed` bg / `#262626` text; highlight `#ecfdf5` bg / `#16a34a` text); Pricing Toggle (40px tall segmented control, radius 4px, 1px `#ededed` border; active `#262626` bg / `#ffffff` text, inactive transparent / `#686868`, "Save 20%" pill floating above active); Tab Group (36px tall horizontal pill cluster, radius 4px, 1px `#ededed` border, 4px gaps; active `#ededed` bg / `#262626` text, inactive transparent / `#686868`); Feature Checklist Item (14px Inter 400 `#262626`, 16px circular check `#262626`, 8px row gap); Chat Bubble (fixed bottom-right 32px circle, `#262626` bg, white speech-bubble icon).

## SECTIONS
- header: Full-width, 64px tall, 1px `#ededed` bottom border, no shadow; left 24px square X-mark logo; center nav links 14px Inter 500 `#686868` (hover `#262626`); right ghost "Sign In" link + dark filled "Get Started" btn.
- hero: Centered, max-width 720px, 80-120px vertical pad; 48px Inter 600 `#262626` headline (-1.2px tracking, 1.11 lh); 18px Inter 400 `#686868` subtext; filled + ghost button row; "No credit card required" 12px microcopy below.
- features: 3 cards (icon + heading + body); supports Two-Column Feature motif (left 30-36px Inter 600 `#262626` headline, right 18px Inter 400 `#686868` body, 80-120px gap, no card/bg).
- how_it_works: 3 steps (number + heading + body).
- testimonials: 2-3 quote cards.
- pricing: 3 tiers with Pricing Toggle; standard (`#ffffff`, 24px Inter 600 `#262626` tier name, 36px Inter 600 `#262626` price + 14px `#686868` "/ month", 14px feature list with 8px gap + dark checks); middle tier highlighted (`#171717` bg, `#ffffff` text, `#cbcbcb` subtext, floating `#ecfdf5` "Popular Option" pill with `#16a34a` text).
- faq: Expand/collapse accordion.
- cta: Headline + button.
- footer: Secondary links, copyright.
- extra: Product Mockup Frame (below hero: `#ffffff` surface, 1px `#ededed` border, radius 18px, `--shadow-xl`, inner UI chrome radius 8px, contains Tab Group); Logo Bar (single centered row of `#929292` competitor wordmarks, 80-100px vertical pad).

## DO / DONT
- do: Use `#262626` as only filled btn bg; apply `-0.025em` tracking globally; use `#ededed` at 1px for all dividers/borders/outlines; restrict radii to 4/8/14/18/9999px; restrict `#ecfdf5` to small badges; keep shadows within documented levels; keep 80-160px section pad.
- dont: No brand color accent; no radii outside 4/8/14/18/9999px; no shadows heavier than card shadow; no second typeface; no `#ffffff` text on white surfaces; no `#ededed` body text; no gradients; no colored status indicators on marketing site; no "Audyr".
