# THEME: Altitude
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: midnight financial editorial; near-black surface stack, off-white Libre Baskerville serif headlines (weight 400), razor-thin Inter secondary type, hairline borders, 1px mountain ridge SVG, painterly blue-gray mountain landscapes, single `#2b7fff` accent
- brand: invent fictional brand, product, and realistic English copy; never use "Altitude", its logo, trademarks, or product names

## TOKENS
- light: optional (dark-first); where near-white is needed use `#fefefe` (never `#ffffff` page bg) with dark text contrast pairing; Workflow Tile surface `#e7e5e4` to `#ffffff` with `#181818` text
- dark: ascending surface stack `--color-obsidian:#111111` -> `--color-carbon-canvas:#181818` -> `--color-graphite-card:#1f1f1f` -> `--color-slate-elevated:#262626` -> `--color-iron-peak:#323232`; text/neutrals `--color-bone:#eeeeee` (body text), `--color-ash:#e4e4e4`, `--color-fog:#a4a19b` (muted/ridge), `--color-smoke:#5e5d59` (placeholders/badges), `--color-pewter:#4b4b4b`, `--color-pure-white:#ffffff`, `--color-voltage-blue:#2b7fff` (inline links & 2px focus glow only), `--color-mid-navy:#1a365d` (workflow icon stroke)
- shape: `--radius-sm:4px` (buttons/inputs/badges), `--radius-md:8px` (cards/terminal/feature split), `--radius-lg:16px` (large image containers only); `--spacing-4`..`--spacing-224`, 8px element gaps, 12px card pad, 24/32/64/80px section rhythm, max-width 1200px; card shadow `0px 2px 15px 0px rgba(51,51,51,0.05), 0px 1px 2px -1px rgba(51,51,51,0.05)`; button shadow `0px 0px 0px 1px oklab(0 0 0 / 0.2), 0px 2px 15px 0px rgba(51,51,51,0.05), 0px 1px 2px -1px rgba(51,51,51,0.05)`; modal shadow `0px 0px 0px 1px oklab(0.999994 0.0000455678 0.0000200868 / 0.1), 0px 8px 24px 0px rgba(0,0,0,0.3), 0px 2px 8px 0px rgba(0,0,0,0.2)`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-libre-baskerville` (`Libre Baskerville`, 400/500); `--font-inter` (`Inter`, 400/500/600/700, `--font-base`); `--font-fira-code` (`Fira Code`, 400/600)
- scale: `--text-display:72px` (Libre Baskerville 400 `#eeeeee` ls -0.025em); `--text-heading:48px` (Libre Baskerville 400 `#eeeeee` lh 1.15 ls -0.025em); `--text-heading-sm:36px`; `--text-heading-lg` per spec; subhead 16-18px Inter `#a4a19b`; `--text-body:14px` Inter 400 `#eeeeee`; `--text-caption:11px` Inter 500 uppercase +0.05em tracking
- icons: Google Material Symbols/Icons outline-style 1.5px stroke in monochrome `#1a365d` or `#a4a19b`, never filled; only SVG allowed is continuous 1px `#a4a19b` mountain ridge line across hero

## COMPONENT OVERRIDES
- btn: Ghost default (transparent bg, 1px `#eeeeee` border, `#eeeeee` Inter 14px/500, `4px` radius, `8px 16px` pad, hover `#262626` bg); filled-inverse (white bg, black text) rare
- card: Workflow Tile (`#e7e5e4`–`#ffffff` off-white on dark canvas, `8px` radius, `24px` pad, centered 24px `#1a365d` outline icon, Inter 13px/500 `#181818` label); Image Card `16px` radius, 1px `#262626` border, `#1f1f1f` fallback, atmospheric blue-gray mountain photography (no gradients/3D)
- other: Input `#1f1f1f` bg, 1px `#323232` border, `4px` radius, `12px` pad, Inter 14px/400 `#eeeeee`, `#5e5d59` placeholder, `2px #2b7fff` outer focus glow; Badge/Status Pill `#5e5d59` or `#323232` bg, Inter 11px/500 `#eeeeee`, `4px` radius, `6px 10px` pad, uppercase `+0.05em` tracking (no colored fill); Data Table alternating transparent/`#262626` rows, 1px `#262626` bottom border, `16px` v-pad, Inter 13px/400 `#eeeeee` (header 11px/500 uppercase `+0.05em` `#a4a19b`); Terminal Window `#1f1f1f` bg, `8px` radius, 1px `#262626` border, traffic-light dots (`#ff5f57`, `#febc20`, `#28c840`), `200px` `#181818` sidebar Inter 13px `#eeeeee`, main pane Fira Code 14px `#eeeeee`

## SECTIONS
- header: single 64px top bar, no sticky, no hamburger; left wordmark; center 3 nav links (`Platform`, `Security`, `Blog`) Inter 14px/400 `#eeeeee` (active 1px `#aeaeae` bottom border, no bg/border); right `Login` + theme toggle
- hero: full-viewport `#181818` canvas; centered single stack: 72px Libre Baskerville `#eeeeee` headline -> 18px Inter `#a4a19b` single-line subhead -> ghost CTA; continuous 1px `#a4a19b` mountain ridge SVG full-width near bottom
- features: 3 Workflow Tile cards in 5-col grid (`12px` gaps) or responsive light-section interruption; Product Feature Splits (max-w 1200px, 80px v-gap, 40% left serif copy + `#2b7fff` `"Try Me ->"` link / 60% right terminal-over-mountain-landscape window, `8px` container radius) alternating with dark copy-right + light workflow grid left
- how_it_works: 3 steps with 48px Libre Baskerville 400 header + 16px `#a4a19b` subhead
- testimonials: dark-surface cards with hairline borders
- pricing: 3 tiers with ghost buttons, status badges, data table rows
- faq: keyboard-accessible accordion (`aria-expanded`)
- cta: centered Final CTA with ghost button
- footer: `#111111` bg, `64px` v-pad, 1px `#1f1f1f` top border, wordmark, nav/secondary links, legal in Inter 13px/400 `#a4a19b`

## DO / DONT
- do: Libre Baskerville weight 400 (36-72px) for all headlines; maintain `#111->#181->#1f->#26->#32` stack; 4px buttons/inputs/badges, 8px cards, 16px large image containers; reserve `#2b7fff` solely for inline links & focus ring; communicate status via weight/border/tracking; mountain ridge line + atmospheric landscape photography
- dont: bold (700) headlines; extra accent colors; heavy shadows (>0.05 opacity); radii >16px or pill shapes; `#ffffff` as body text (use `#eeeeee`); sans-serif headings; gradients on UI surfaces; 3D orbs, neon glows, or stock lifestyle photos
