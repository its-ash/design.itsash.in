# THEME: LE CAMP
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Alpine expedition base-camp aesthetic; near-monochrome canvas pierced by single flare-red accent (`#fe3a3a`), dramatic 100vh mountain photography, and shield patch badges.
- brand: Fictional brand, product, and copy in English; never use "LE CAMP", its logo, trademarks, or real product names.

## TOKENS
- light: `--color-signal-red:#fe3a3a` (primary CTAs, brand logo, emphasis text only); `--color-carbon-ink:#000000` (primary text, 1px structural borders); `--color-summit-white:#fefefe` (use `#fefefe` instead of `#ffffff`); `--color-ridge-gray:#767676` (input borders & placeholders ONLY); `--bg-primary:var(--color-summit-white)`; `--bg-secondary:#f5f5f5`; `--bg-cream:#f5f0e8` (card surface only, never full page); `--bg-dark:#0a1628` (hero); `--text-primary:var(--color-carbon-ink)`; `--text-secondary:var(--color-ridge-gray)`; `--text-on-dark:var(--color-summit-white)`; `--text-success`, `--text-error`; `--border-default:var(--color-carbon-ink)`; `--border-input:var(--color-ridge-gray)`; `--border-error`, `--border-success`; secondary badge accent `#4a7fc5`.
- dark: Switch bg/text tokens under `.dark` & `@media (prefers-color-scheme: dark)` preserving light/dark contrast pairings.
- shape: Strict radii only 10px, 20px, 35px (`--radius-sm:10px` secondary/inputs/menu; `--radius-md:20px` cream cards; `--radius-lg:35px` primary pill CTA); never 0px or 4px; `--shadow-sm:0 2px 12px rgba(254,58,58,0.25)` (primary CTA only); `--shadow-md:0 4px 20px rgba(10,22,40,0.4)` (hero badges only); `--spacing-5:5px`, `--spacing-10:10px`, `--spacing-15:15px`, `--spacing-20:20px`, `--spacing-30:30px`, `--spacing-40:40px`, `--spacing-60:60px`, `--spacing-gap:10px`; max-width 1200px, section gap 60px.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Bricolage Grotesque (Google Fonts, Agrandir substitute); `--font-base`: Inter (DM Sans substitute); `--font-mono`: JetBrains Mono or IBM Plex Mono.
- scale: `--text-caption:10px` (mono w400, 1.3 leading, 0.04em tracking, uppercase); `--text-body:16px` (never >18px, never display font for running prose); `--text-subheading:26px`; `--text-display:90px` (Bricolage Grotesque w600, 1.0 leading, normal tracking, `#fefefe` on dark, `#000000` on light).
- icons: Google Material Symbols only (3-line hamburger trigger, badge line-art icons, close).

## COMPONENT OVERRIDES
- btn: Primary CTA Pill: `#fe3a3a` bg, `#fefefe` text, `--font-display` 14px w400, 35px radius, 10px 20px pad, no border, `--shadow-sm`. Secondary Rounded: transparent or `#fefefe` bg, `#000000` text, `--font-base` 14px w400, 10px radius, 10px 20px pad, 1px solid `#000000`. Menu Trigger: transparent bg, surface-adaptive text, `--font-base` 14px w400, hamburger icon left, 10px radius, 10px 20px pad.
- card: Cream Feature Card: `#f5f0e8` bg, 20px radius, 40px pad, no border/shadow, mono 10px `#000000` label + `#fe3a3a` heading (26-90px display). Feature Card: `--bg-secondary`, subtle border, hover `translateY(-2px)`, no card drop shadow.
- other: Program Patch Badge: shield-shaped (rounded top, flat/pointed bottom), ~120px wide, 2px stroke, monochromatic fill (`#fe3a3a`, `#4a7fc5`, or `#fefefe` outline on dark), line-art icon + 10-12px `--font-base` w400 name, `--shadow-md`. Input Field: `#fefefe` bg, 1px solid `#767676` (focus `#000000`), 10px radius, `--font-base` 16px w400, 10px 15px pad, `#767676` placeholder. Stat Block: no card wrapper, `--font-base` 16px body + 26px emphasis number.

## SECTIONS
- header: Fixed top bar (transparent over hero / `#fefefe` + 1px `#000000` bottom border over light sections), 15px v-pad; left: red triangle brand mark; right: primary CTA pill + menu trigger + dark mode toggle.
- hero: Full-bleed `#0a1628` mountain photo at 100vh; centered 10px mono uppercase `#fefefe` section label, 90px display `#fefefe` headline, 16px `#fefefe` (0.85 opacity) subtext, 3 floating shield Program Patch Badges around headline.
- features: 3 cards on `#fefefe` (max-width 1200px, 60px v-pad) with Material Symbols icon, heading, body.
- how_it_works: 3 numbered steps on `#f5f5f5` with 10px mono uppercase labels.
- testimonials: Centered single-column on `#fefefe`.
- pricing: 3 tiers using `#f5f0e8` cream cards (20px radius, 40px pad); `#fe3a3a` primary pill CTA on recommended tier.
- faq: Accordion on `#fefefe` with 1px `#000000` borders.
- cta: `#fefefe` or `#f5f5f5` section bg; `#fe3a3a` reserved strictly for primary CTA pill button.
- footer: `#fefefe` bg, `#000000` text, 1px `#000000` top border, secondary links.
- extra: Surface rhythm: `#0a1628` hero -> `#fefefe` -> `#f5f5f5` -> `#f5f0e8` cards, 60px vertical gaps.

## DO / DONT
- do: Reserve `#fe3a3a` strictly for primary CTAs, brand logo, and emphasis text; signal action weight via 35px (primary) vs 10px (secondary) radius; keep structural borders 1px solid `#000000` and input borders `#767676`.
- dont: Never use "LE CAMP" brand/marks; never use 0px or 4px border-radius; never use gradients or card drop shadows; never use `#f5f0e8` cream as full-page bg; never set body prose >18px or in display font; never place red text on red bg or white on white.
