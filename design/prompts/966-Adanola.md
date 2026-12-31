# THEME: Adanola
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Editorial activewear/fashion lookbook; photography-dominant, flat, zero-shadow minimalism with crisp 1px hairlines.
- brand: Fictional activewear/fashion brand (e.g., VANTREL, MORVEN, SOLSTICE); invent original product names and English copy; never use "Adanola", its logo, trademarks, or product names.

## TOKENS
- light: `--color-carbon-ink:#000000` (primary text, filled buttons, hairlines); `--color-paper-white:#fefefe` (canvas, card surfaces); `--color-soft-mist:#e5e7eb` (alternation, disabled, skeletons); `--color-warm-fog:#f0efe7` (off-white banding); `--color-blush-sand:#f5ebd5` (warm cream highlight); `--color-smoke-charcoal:#333333` (secondary text, input borders); `--color-onyx:#1d1d1d` (dark borders/separators); `--color-stone-gray:#cccccc` (placeholders); editorial surfaces `--color-slate:#2f3440`, `--color-olive-drab:#636355`, `--color-maroon-clay:#523037`, `--color-deep-iris:#222845`, `--color-pewter:#677284`, `--color-driftwood:#dfccbe`, `--color-pale-tide:#badce4`. Map semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`); light bg pairs with dark text.
- dark: Invert surfaces under `@media (prefers-color-scheme: dark)` & `.dark`; `--bg-primary:#0a0a0a`; `--text-primary:#fefefe`; keep accent surfaces muted; dark bg pairs with light text.
- shape: `--radius-sm:0px`; `--radius-md:4px`; `--radius-lg:4px` (0px cards/images/tags, 4px buttons/inputs only; never >=8px); `--shadow-sm:none`; `--shadow-md:none`; 1px hairline borders only; `--spacing-4:4px`, `--spacing-8:8px`, `--spacing-12:12px`, `--spacing-16:16px`, `--spacing-20:20px`, `--spacing-24:24px`, `--spacing-gap:8px`; max-width 1440px full-bleed; section gap 64px+; card gap 8-16px.
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Inter (Google Fonts, Favorit substitute) with `font-feature-settings:"ss01" on, "cv11" on`; `--font-nunito-sans`: Nunito Sans (minor chrome). Tracking `0.025em` (0.35px body, 0.5px headings, 0.75px display).
- scale: announcement 9px w400; nav/btn/tab/footer 12px (w500 nav/btn/tab); body 14px; feature heading 20px w700; wordmark & hero headline 30px (w700 wordmark, w400 hero 0.75px tracking).
- icons: Google Material Symbols only (16px nav cluster: wishlist heart, search, account, bag; speech-bubble in chat widget).

## COMPONENT OVERRIDES
- btn: Ghost CTA (primary): transparent, 1px solid `--color-carbon-ink`, 4px radius, 6px 24px pad, 12px w500 `--color-carbon-ink` text; Filled (secondary/Quick Add): solid `--color-carbon-ink`, white text, 4px radius, 4px 10px pad.
- card: Flat, no shadow/border, 0px image radius, 16px pad, `--color-paper-white` bg; hover `translateY(-2px)`.
- other: Underlined input: 1px `--color-smoke-charcoal` bottom border only, no side borders, no fill, 4px terminal radius, 60% opacity placeholder. Category tabs: 12px w500, 4-6px gap, no underline; active = carbon ink bg + white text + 0px radius; inactive = black on white. Swatch row (if product cards): 12x12px squares, 4px gap, 1px carbon ink outline when active. Chat widget: bottom-right ~48px circle, carbon ink fill, white speech-bubble Material Symbol, flat, top z-index.

## SECTIONS
- header: Announcement bar (full-bleed black bg, white 9px w400 centered text, 4-6px v-pad, e.g. "FREE Standard Delivery on orders over €125") above white top nav with 1px carbon ink bottom border; left: category links (SHOP, ACTIVE, SWEATS, SPRING SUMMER) 12px w500; center: wordmark 30px w700; right: 16px icon cluster + dark mode toggle.
- hero: Full-bleed lifestyle photo (`https://picsum.photos`, 0px radius, edge-to-edge, no overlay); centered white 30px w400 headline with 0.75px tracking (e.g. "The Ultimate staples") + ghost CTA ("SHOP ACTIVE"). Below hero: 2 thin pagination bars (~30px x 2px), active carbon ink, inactive stone gray.
- features: 3-col flat card grid (1-col mobile), Google Icon, 20px w700 heading, 14px body.
- how_it_works: 3 numbered steps with icon, title, description; 4px-based spacing, 64px section gap.
- testimonials: Flat quote cards, no shadow, 14px body.
- pricing: 3-col flat tier cards with ghost/filled CTA per tier.
- faq: `<details>`/`<summary>` or flex accordion (no JS required) with hairline dividers.
- cta: Centered headline + ghost CTA on `--color-warm-fog` or `--color-blush-sand` band.
- footer: Minimal, hairline top border, secondary links, 12px text.
- extra: Optional 4-col product grid (with category tabs + 12x12px swatches) and 2-col editorial splits; bottom-right flat circular chat widget.

## DO / DONT
- do: Keep 0px radius on cards/images/tags and 4px on buttons/inputs; use 64px+ section gaps, hairline 1px borders, and edge-to-edge photography; enable Inter `"ss01"` and `"cv11"`.
- dont: Never use real "Adanola" name/logo/marks; never use shadows, gradients, decorative borders, or >=8px border-radius; never use inline SVGs.
