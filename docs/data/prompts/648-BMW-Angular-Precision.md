# THEME: BMW Angular Precision
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: razor-sharp 0px-radius, shadowless luxury automotive showroom; alternating high-contrast dark/photography and showroom-white zones; "whispered authority" (short, declarative, zero exclamation marks)
- brand: flagship performance automotive line; English copy; multi-brand `--site-context-*` layer feeding core tokens so re-skinning swaps only that block

## TOKENS
- light: `--site-context-accent:#1c69d4` (BMW Blue); `--site-context-accent-focus:#0653b6` (Focus Blue); `--site-context-bg-light:#ffffff`; `--site-context-bg-dark:#000000`; `--site-context-surface-dark:#262626` (Near Black); `--site-context-text-on-light:#262626`; `--site-context-text-on-dark:#ffffff`; `--site-context-meta:#757575` (Meta Gray); `--site-context-silver:#bbbbbb` (Silver). Core: `--primary:var(--site-context-accent)`; `--secondary:var(--site-context-accent-focus)`; `--bg-primary:#ffffff` (explicit showroom-white override of `#fefefe` rule); `--bg-secondary:#262626`; `--text-primary:#262626`; `--text-secondary:#757575`; `--text-success:#188038`; `--text-error:#d93025`; `--border-default:#bbbbbb`; `--border-error:#d93025`; `--border-success:#188038`; `--border-on-media:#ffffff`
- dark: `--bg-primary:#000000`; `--bg-secondary:#262626`; `--text-primary:#ffffff`; `--text-secondary:#bbbbbb`; `--border-default:#404040`; `--text-success:#81c995`; `--text-error:#f28b82`; `--border-error:#f28b82`; `--border-success:#81c995`; blue text on light uses `#0653b6`, in dark mode lighten blue text (~`#5c9df0`) for AA `>=4.5:1`; solid `#1c69d4` fills always pair with `#ffffff`
- shape: `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px` (strict 0px override everywhere); `--shadow-sm:none`; `--shadow-md:none` (zero shadows override; depth via photo contrast, 1px borders, hard edges); `--spacing-gap:1.5rem`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; `localStorage` key `theme`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo` (`300;400;700;900`, `--font-base:'Archivo',system-ui,'Helvetica Neue',Helvetica,Arial,sans-serif`; proprietary BMWTypeNext substituted by Archivo)
- scale: weights `300` display headings, `400` body, `700` buttons, `900` nav; `text-transform:uppercase` + tracking `0-0.03em` on display headings, nav, buttons, labels, eyebrows (body sentence case); hero `h1` `clamp(2.5rem,6vw,3.75rem)` (60px desktop), `line-height:1.15`; section headings + body `line-height:1.30` (never exceed 1.30)
- icons: Google Material Symbols Outlined (`dark_mode`/`light_mode`, `menu`, `progress`, `check`, `error`, `add`/`remove` or chevron, social icons); decorative icons render in `#bbbbbb` or current text color (never BMW Blue)

## COMPONENT OVERRIDES
- btn: `.btn` variants `--primary`, `--outline`, `--danger`; 0px radius, 700 uppercase; hover `filter:brightness(1.1)` primary, border-color shift outline; `:focus-visible` 2px outline in `var(--secondary)` + 2px offset; active `scale(0.97)`; `.is-loading` spinning `progress` icon
- card: 0px radius, no shadow, `1px solid var(--border-default)`, `var(--bg-primary)`; hover shifts border to `var(--primary)` + subtle bg tint (`translateY(-2px)` permitted but border-accent shift preferred); `.card--skeleton` shimmer sweep; `.empty-state` icon + text
- other: BMW Blue `#1c69d4` strictly for interactive elements ONLY (buttons, links, focus, active accordion triggers, recommended CTA), NEVER decorative fills/bands/ornaments; FAQ `<button>` triggers with CSS-only icon rotation + `grid-template-rows:0fr->1fr` + border/typo open cue; newsletter `.input-group` with loading->success/error inline `role="status"`

## SECTIONS
- header: sticky; left 900 wordmark; 900 uppercase nav links (Features, How It Works, Testimonials, Pricing, FAQ), blue only on hover/focus; theme toggle + primary CTA; mobile `menu` opens full-width angular panel (`--z-dropdown`)
- hero: full-viewport automotive Unsplash photo (`images.unsplash.com`, eager, high priority, `object-fit:cover`) + black-to-transparent gradient overlay for AA white text; 300 uppercase 60px clamp headline (`1.15` lh), 1 support line, primary BMW Blue CTA + outline white CTA (e.g. "PRECISION IS NOT A PROMISE. IT IS A MEASURED STANDARD.")
- features: 3 cards (row->col); uppercase eyebrow, silver decorative Material icon, 300 uppercase title, precision-engineering copy (aerodynamics, materials, calibration)
- how_it_works: 3 steps `01 / 02 / 03` oversized 300 numerals connected by 1px lines (vertical mobile), icon, title, description
- testimonials: 3 quote cards, large 300 quote treatment, 700 uppercase name, Meta Gray role, >=1 includes secondary data point (e.g. lap time)
- pricing: 3 equal-height cards ("SPORT", "M SPORT", "M PERFORMANCE"); middle recommended tier has solid BMW Blue CTA + uppercase "RECOMMENDED" label; outer tiers outline CTAs; `check` icon lists; 300 large price numerals
- faq: 5-6 accordion items on engineering, delivery, support
- cta: dark section (near-black photo or solid `#262626`/`#000000`), white display text (e.g. "ENGINEERED FOR THOSE WHO MEASURE EVERYTHING."), primary blue CTA + newsletter form
- footer: `#262626` near-black both themes, `#ffffff` text; brand + 3 link cols (Vehicle, Company, Support), Material social icons, copyright row; links turn blue on hover/focus only
- extra: showroom rhythm alternates dark (photo or `#262626`/`#000000`) and `#ffffff` zones (never two adjacent white sections; in dark mode alternate `#000000` <-> `#262626`)

## DO / DONT
- do: keep 0px radius and zero shadows globally; restrict `#1c69d4` to interactive states only; keep line-height `<=1.30` everywhere; enforce showroom dark/white alternation; wrap core tokens with `--site-context-*`
- dont: never round corners, add box-shadows, use exclamation marks in copy, color decorative fills/icons in BMW Blue, or use inline SVGs/lorem ipsum
