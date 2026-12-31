# THEME: Linearity
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: void-black AI/creative SaaS; uninterrupted `#000000` canvas, 5-10% white translucent glass cards, Signal Orange circular send orb, and sparse multi-stop Spectrum Rail accent
- brand: invent fictional SaaS brand, product name, and English copy; never use "Linearity", its logo, trademarks, or product names

## TOKENS
- dark: `--color-void:#000000` (default page canvas), `--color-near-black:#050505`, `--color-carbon:#292929`, `--color-graphite:#4d4d4d`, `--color-ash:#666666`, `--color-steel:#808080` (placeholder), `--color-fog:#999999` (supporting copy), `--color-silver:#bfbfbf`, `--color-white:#ffffff`, `--color-signal-orange:#ff4800` (primary CTA/send orb), `--color-ember:#ff5e23` (hover), `--color-burnt-orange:#ca4e17`, `--color-electric-yellow:#ffd900` (orange button glow), `--color-vector-green:linear-gradient(to right, #08c380 0%, #fd7c0f 31.73%, #ff2b2b 62.5%, #9500ff 100%)` (Spectrum Rail)
- light: toggleable via `.dark` & `@media (prefers-color-scheme: dark)`; light-mode bg `#fefefe` (never `#ffffff`) paired with dark text
- shape: `--spacing-4:4px`, `8,12,16,24,56,168`; max-width 1680px, 40px horizontal padding, section gap 27px; `--radius-sm:8.57143px`, `--radius-md:17.1429px` (dark cards/composer), `--radius-lg:25.7143px` (large product-demo panels), `--radius-pill:9999px` (public buttons/chips/links); `--shadow-subtle:rgba(255,94,35,0.4) 0px 0px 0px 1px inset`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Space Grotesk (400,500 -> `--font-acidgrotesk` & `--font-acidgrotesksubset`, AcidGrotesk substitutes) + Inter (400,500,600 -> `--font-inter`)
- scale: `--text-micro-label` Inter 400 10px/1.4; `--text-button-label` Inter 500 12px/1.5; `--text-body` Inter 400 14px/1.5; `--text-nav` Inter 500 14px/1.4; `--text-footer-body` Space Grotesk 400 14px/1.5; `--text-hero-display` Space Grotesk 400 34px/1.2; `--text-section-display-tight` Space Grotesk 400 45px/1.0; `--text-section-display` Space Grotesk 400 45px/1.2; `--text-section-display-compressed` Space Grotesk 400 45px/0.9
- icons: Google Material Symbols only (compact monochrome white/gray line marks; orange circular role symbols as principal multicolor accent; no inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: Dark Outline Pill (5% `#ffffff` fill, `#ffffff` text, 1px `#ffffff` border, 9999px radius, `10.2857px 17.1429px` padding, Inter 500 12px, `--color-carbon` halo); Signal Orange Pill (`#ff4800` fill, `#ffffff` text, 1px `#ffffff` border, 9999px radius, `12px 20.5714px` padding, Inter 500 12px, `#ffd900` Electric Yellow glow, `#ff5e23` Ember hover)
- card: Standard Dark Card (`17.1429px` radius & padding, 5-10% translucent white surface, 1px low-opacity white outline, subtle inset white glow; hover `translateY(-2px)`); Large Product-Demo Panel (`25.7143px` radius)
- other: Carbon Prompt Composer (`#292929` bg, `17.1429px` radius, `20.5714px` padding, Inter 12px/1.71 `#808080` placeholder, small brand token, circular `#ff4800` send orb 9999px radius)

## SECTIONS
- header: slim top nav on `#000000`, `#bfbfbf`/`#ffffff` Inter 500 14px/1.4 links, "Get Started" Dark Outline Pill (`10.2857px 17.1429px`, Carbon halo)
- hero: centered on `#000000`; Space Grotesk 400 34px/1.2 `#ffffff` headline; Carbon Prompt Composer; `#999999` Fog supporting copy; paired Dark Outline Pill + Signal Orange Pill buttons
- extra: trust_marquee (1px `rgba(255,255,255,0.1)` top divider, subdued `#bfbfbf`/`#4d4d4d` logos, compact 12px labels, isolated dark pill play-control)
- features: 3 dark translucent cards (`17.1429px` radius/padding) with product UI/abstract graphics
- how_it_works: 3 steps in flex layout, numbered indicators, Inter 14px/1.5 body
- testimonials: dark translucent cards matching standard card rules
- pricing: 3 tiers; highlighted tier uses `#ff4800` Signal Orange accent & pill CTAs
- faq: keyboard-accessible accordion with `aria-expanded`
- cta: centered editorial statement Space Grotesk 400 45px `#ffffff`; short Spectrum Rail (`--color-vector-green`) gradient underline beneath one emphasized phrase only; paired pill buttons
- footer: Space Grotesk 400 14px/1.5 links, secondary nav, theme toggle

## DO / DONT
- do: `#000000` Void default canvas with large uninterrupted black areas; 9999px radius on all public buttons/chips/links; Space Grotesk weight 400 for display; product UI & bold abstract graphics (Vector Green curved stroke, Spectrum Rail accent) instead of lifestyle photography
- dont: no light page sections, white cards, or pale gray canvases in default theme; no 4px/6px/square corners on public buttons/chips/links; no bold display headlines; no `#ff4800` as general surface/panel fill; no neutral gray shadow on orange buttons; no heavy floating-card shadows; no Spectrum Rail across full backgrounds or body text
