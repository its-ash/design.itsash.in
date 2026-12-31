# THEME: Cluely-Inspired Atmospheric SaaS
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Atmospheric SaaS pairing dramatic blue mountain gradient hero + 80px editorial serif display headline with crisp modern sans UI, soft cool-gray neutrals, compact lightweight cards, and floating tilted dark-UI laptop frames
- brand: Invent a fictional brand, product, copy, testimonials, pricing, and FAQ; NEVER use real brand name "Cluely", its logo, trademarks, product names, or real company logos (use Material Symbols or abstract CSS shapes)

## TOKENS
- light: `--color-signal-blue:#3c83f6`; `--color-deep-dusk:#022c70`; `--color-azure-crest:#0544a5`; `--color-hover-glow:#81b6ff`; `--color-ink-black:#000000`; `--color-carbon:#18181b`; `--color-slate:#2e3038`; `--color-steel:#5e616e`; `--color-fog:#777a88`; `--color-mist:#afb3c4`; `--color-vapor:#edeef2`; `--color-frost:#f3f8ff`; `--color-chalk:#ffffff` (exception: permitted ONLY for Chalk/page bg & card surfaces); `--color-near-white:#fefefe` (all other near-white surfaces); `--color-bone:#e4e4e7`; `--color-ash:#d7d7d7`; `--color-neon:#00ff26` (decorative only, never functional status); `--color-cyan-veil:#7df0f8`; `--color-success-muted:#15803d`; `--color-error:#dc2626`; meta map: `--primary:var(--color-signal-blue)`, `--secondary:var(--color-azure-crest)`, `--bg-primary:var(--color-chalk)`, `--bg-secondary:var(--color-frost)`, `--text-primary:var(--color-carbon)`, `--text-secondary:var(--color-steel)`, `--text-success:var(--color-success-muted)`, `--text-error:var(--color-error)`, `--border-default:var(--color-bone)`, `--border-error:var(--color-error)`, `--border-success:var(--color-success-muted)`; hero gradient stops `#73a8e8`, `#1e82e0`, `#1c38ea`, `#022c70`, `#0544a5`
- dark: `--bg-primary:#0b0f1a`; `--bg-secondary:#111827`; `--text-primary:#f5f7fa`; `--text-secondary:#a1a1aa`; `--border-default:#27272a`; `--primary:#3c83f6`; deep navy/charcoal surfaces keeping cards, borders, and dark app mockups legible
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:12px`; `--radius-button:4px`; `--radius-input:8px`; `--radius-card:12px`; `--radius-feature-card:24px`; `--radius-mockup:16px`; `--radius-pill:9999px`; `--shadow-sm:rgb(12,68,161) 0px 0px 0px 0.5px, rgb(2,44,112) 0px -1px 0px 0px`; `--shadow-md:rgba(207,226,255,0.24) 0px 0px 0px 1px, rgba(255,255,255,0.25) 0px -1px 0px 0px`; `--shadow-cta-hover:0 0 0 0.5px #0544a9, inset 0 -1px 0 0 #022c70, inset 0 0.5px 0 0 #81b6ff`; `--shadow-mockup:0 0 0 1px rgba(207,226,255,0.24), inset 0 -0.5px 0 0 rgba(255,255,255,0.8)`; `--shadow-input-inset:inset 0 2px 20px -1px rgba(0,0,0,0.05)`; `--shadow-highlighted:20px 20px 24px 0 rgba(148,172,243,0.4), inset -3px -3px 4px 0 rgba(191,229,251,0.4), inset 4px 4px 4px 0 rgba(19,26,228,0.1)`; `--spacing-4`..`--spacing-40`, `--spacing-73:73px`, `--spacing-gap:8px`, `--section-gap:64px`, `--card-padding:24px`, `--element-gap:8px`, max-width `1200px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `EB Garamond` (`--font-display:'EB Garamond','Playfair Display',serif`) and `Geist` (`--font-base:'Geist','Inter',system-ui,sans-serif`, Inter fallback only); `--font-mono:ui-monospace,'SF Mono','JetBrains Mono',monospace`
- scale: `--text-display:80px` (`EB Garamond`, `500`, white over blue gradient, `lh:1.02`, `tracking:-0.012em`, hero `h1` ONLY); `--text-heading-lg:48px` (`Geist` `500`, `-0.036em`, `lh:1.13`); `--text-heading:36px` (`Geist` `500`, `-0.031em`, `lh:1.20`); `--text-heading-sm:28px`; `--text-subheading:20px` (`18-20px` `Geist` `400`, Steel); `--text-body:16px` (`Geist` `400`, `-0.01em`, `lh:1.5`); `--text-caption:10px` (`10-12px` `500`, uppercase `0.15em` tracking, Fog/Mist); mono `10px` `400` inside product mockups only
- icons: Google Material Symbols/Icons only; raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`, `.btn-pill`; primary `#3c83f6` fill, white text, Geist `16px` `500`, `4px` radius, `10px 20px` padding (ensure `44x44px` min target), hover layered `--shadow-cta-hover`
- card: No decorative drop shadows; Feature Blue (`24px` radius, `#f3f8ff` bg, `24px` padding, Geist `20px` `500` Carbon heading + `16px` `400` Steel body); Feature White (`24px` feature / `12px` grid, `#ffffff` bg, `1px` `#e4e4e7` border, `24px` padding); 3-col grid (`12px` radius, mockup area + Geist `18px` `600` heading + body, `24-32px` gap)
- other: Public inputs (`8px` radius, `12px` padding, `1px` `#e4e4e7` border, Geist `14-16px`); dark mockup inputs (`8px` radius, `12px` padding, `--shadow-input-inset`, muted placeholder, circular `#3c83f6` send button with white arrow); tilted laptop mockup frames (`16px` radius, `--shadow-mockup`, CSS-built dark app UI inside, no drop shadows)

## SECTIONS
- header: Minimal top nav: left wordmark (`Geist` `20px` `600`), 3 centered links (`Features`, `How It Works`, `Pricing`), right small primary CTA (`12px` text, `4px` radius) + `.theme-toggle` + mobile menu; transparent white text over hero -> white bg + Carbon text on scroll via JS class
- hero: Full-viewport blue gradient (`#73a8e8`/`#1e82e0` -> `#1c38ea` -> `#022c70`/`#0544a5`) with CSS-only subtle mountain landscape overlay; optional small announcement pill; centered `80px` `EB Garamond` white `h1`, Geist subhead, primary + secondary CTAs; floating slightly perspective-tilted `16px`-radius laptop frame with dark CSS app UI
- features: 3 equal-width cards (`12px` radius, white bg, `1px` `#e4e4e7` border, `24-32px` gap), product mockup area + `18px` `600` title + body; first card may use `#f3f8ff` Frost highlight
- how_it_works: 3 steps in responsive row; numbered badge, Geist heading, body in Frost or white cards (`12-24px` radius, `24px` padding) with subtle connecting rhythm
- testimonials: 3 white cards (`1px` `#e4e4e7` border, `12-24px` radius); quote, fictional name, role, initials circle avatar (no photos)
- pricing: 3 tier cards; name, price, `check` icon list, CTA; middle tier highlighted with `#3c83f6` border or `#f3f8ff` Frost bg + `.btn-primary` (others `.btn-secondary`)
- faq: Accessible accordion (`aria-expanded`, `aria-controls`) with `#e4e4e7` borders and compact padding
- cta: Centered `#f3f8ff` Frost band (no full-page gradient); headline, supporting copy, primary + optional secondary CTA
- footer: `1px` `#e4e4e7` top border; secondary columns (Product, Company, Resources, Legal), fictional wordmark + copyright, Steel/Fog links

## DO / DONT
- do: Reserve `EB Garamond` `80px` exclusively for hero `h1`, use `1px` `#e4e4e7` hairlines (`#d7d7d7` secondary dividers), carry Frost `#f3f8ff` into first post-hero band, build mountain overlay & dark app mockups purely with CSS
- dont: Never mention "Cluely" or real brands/logos, never use Neon `#00ff26` for functional status (use muted green/bordered tag), never use card radii outside `12-24px` (`4px` buttons only, `32px+` pills), never use white-on-white without border/tint, never use blue gradient for full-page bg, never use stock photos or inline SVGs
