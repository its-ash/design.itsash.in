# THEME: Atmospheric Signal Observability (Grafana Labs-Inspired)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Clean observability platform aesthetic; cool Cloud Canvas surfaces, Electric Signal cobalt actions, pastel-edged product showcase cards, and warm-to-cool Horizon Wash atmospheric bands
- brand: Fictional brand, product, and English copy; never use "Grafana" or "Grafana Labs", its logo, trademarks, or product names; BEM class naming

## TOKENS
- light: `--color-cloud-canvas:#f4f4f6` (`--bg-primary`); `--color-white-surface:#ffffff` (`--bg-secondary`); `--color-divider-ash:#e6e6ea` (`--border-default`); `--color-input-steel:#d8d8df` (`--border-input`); `--color-charcoal-panel:#2b2d32` (simulated dark dashboard media); `--color-ink:#000000` (`--text-primary`); `--color-graphite-copy:#454554` (`--text-secondary`); `--color-slate-navigation:#67677e` (`--text-muted`); `--color-electric-signal:#1b55f5` (`--accent`/`--border-focus`, hover `#1648d0`, `--text-on-accent:#ffffff`, focus ring `0 0 0 3px rgba(27,85,245,0.3)` / input `0 0 0 3px rgba(27,85,245,0.15)`); pastel card pairs: `--color-blue-mist:#eaf0ff` (`--bg-tertiary`) + `--color-sky-edge:#8ec0ff`, `--color-peach-paper:#f4e5d9` + `--color-tangerine-edge:#ffae70`, `--color-lilac-wash:#f9e8ff` + `--color-orchid-edge:#eeaafd`, `--color-apricot-fill:#fad8ac` + `--color-tangerine-edge:#ffae70`; `--color-horizon-wash:linear-gradient(120deg, #f7bfa3 10%, #e6b3e6 40%, #a3d8f7 75%, #7be7e7)`; star `#fbbf24`; invalid `#dc2626`, valid `#16a34a`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`: `--color-cloud-canvas:#1a1b1f`; `--color-white-surface:#232429`; `--color-divider-ash:#3a3b40`; `--color-input-steel:#4a4b52`; `--color-charcoal-panel:#141518`; `--color-ink:#f4f4f6`; `--color-graphite-copy:#b0b0c0`; `--color-slate-navigation:#8a8a9e`; `--color-blue-mist:#1e2a4a`; `--color-peach-paper:#3d3028`; `--color-lilac-wash:#3a2d42`; `--color-apricot-fill:#3d3324`; `--color-orchid-edge:#5a4a66`; `--color-sky-edge:#3a5a7a`; `--color-tangerine-edge:#664a33`; `--color-electric-signal:#1b55f5` unchanged
- shape: `--container-max:1280px`; `--spacing-unit:4px`; `--gap-element:12px`; `--gap-section:64px`; breakpoints `<=640px`, `641-1024px`, `>1024px`; radius: `--radius-sm:4px`, `--radius-md:8px`, `--radius-lg:12px`, `--radius-xl:24px`, `--radius-pill:9999px`; shadows: `--shadow-card:none` on product cards; `--shadow-subtle:0 0 0 1px oklab(0 0 0 / 0.05), 0 1px 3px 0 rgba(0,0,0,0.1), 0 1px 2px -1px rgba(0,0,0,0.1)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; wrap transitions in `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Poppins` (500, 600) for headings/display; `Inter` (400, 500, 600, 700; `--font-base`) for nav/body/utility
- scale: `--text-nav` Inter 500 13px/1.5; `--text-utility-nav` Inter 500 14px/1; `--text-body` Inter 400 16px/1.5 (hero subcopy 20px/28px); `--text-body-strong` Inter 600 16px/1.5; `--text-heading-small` Poppins 600 24px/1.25 ls -0.6px; `--text-heading` Poppins 600 30px/1.25 ls -0.75px; `--text-heading-centered` Poppins 600 36px/1.25; `--text-display-section` Poppins 600 48px/1.13 ls -1.2px; `--text-display-hero` Poppins 600 60px/1.25 ls -1.5px
- icons: Google `Material Symbols Outlined` (`opsz,wght,FILL,GRAD@24,400,0,0`), icons: `arrow_forward`, `search`, `close`, `check`, `star`, `chevron_right`, `chevron_down`, `menu`

## COMPONENT OVERRIDES
- btn: `.btn` `9px 14px` padding, 8px radius, min 44x44px, 8px gap, `--text-utility-nav`; `.btn--primary` Electric Signal fill + 2px border, `#ffffff` text, hover `#1648d0`, focus `0 0 0 3px rgba(27,85,245,0.3)`; `.btn--ghost` transparent, `1px solid var(--border-default)`, 0px radius, `8px 32px` padding, hover `--bg-tertiary`; `.btn--utility` transparent, `--text-muted`, 4px radius, `0 16px` padding; `.btn--pill` 40x40px 9999px radius, `1px solid var(--text-primary)`
- card: `.card` 24px radius, `1px solid var(--border-default)`, `--bg-secondary`; `.card--showcase` 1px border (`--card-edge`), `--card-bg`, 0px padding, hover `translateY(-2px)`, modifiers `.card--lilac`, `.card--blue`, `.card--peach`, `.card--apricot` containing simulated `--color-charcoal-panel` dashboard divs (`8px` radius, placeholder text in `--text-muted`); `.card--feature` transparent, borderless, 64px padding; `.card--pricing` 64px padding, `--bg-secondary`, hover `--shadow-subtle`; `.card--testimonial` 64px padding, `--bg-tertiary`
- other: `.search-field` (Ask AI bar): `--bg-secondary`, `1px solid var(--border-input)`, 8px radius, `0 16px` padding, `--shadow-subtle`, 24px Poppins label + flex input (`16px 0` padding) + 9999px Electric Signal submit button (hover `--color-blue-mist`); inputs `13px 16px` padding, 8px radius

## SECTIONS
- header: Announcement strip (`--bg-secondary`, `1px` bottom border, `--text-muted` utility text + `--accent` link with `chevron_right`) + sticky two-tier navbar (`--bg-secondary`, `1px` bottom border): primary `.font-nav` links + utility row (search, language, `.btn--primary` "Get Started", theme toggle) + mobile `.btn--pill` `menu` opening modal drawer
- hero: Full-width `--color-horizon-wash` band (`padding: 192px 0`), centered container with `h1.font-display`, 20px/28px `--text-secondary` subcopy, `.btn--primary` "Start Free Trial" + `.btn--ghost` "Watch Demo", plus monochrome trust logo placeholder divs in `--text-muted`
- features: 3-col grid (`gap: 64px`, 1-col mobile) of `.card--feature` (48px `--color-blue-mist` rounded-12px icon tile with `--accent` icon, Poppins 30px heading, body, `--accent` link with `chevron_right`) + pastel `.card--showcase` dashboard cards
- how_it_works: Alternating `--bg-secondary` band, 3 horizontal flex steps with 48px pill `--accent` numbered badges, Poppins 24px titles
- testimonials: Scroll-snap horizontal track (`360px` `.card--testimonial` cards), `#fbbf24` 5-star `star` ratings, quotes, author/role
- pricing: Alternating `--bg-secondary` band, 3-col grid of `.card--pricing`, Poppins 48px price, `--accent` `check` feature list, `.btn--primary` on middle tier and `.btn--ghost` on others
- faq: `<details class="faq-item">` accordion with `1px` bottom border and rotating `chevron_down`
- cta: Full-width `--color-horizon-wash` band, centered Poppins 48px headline, `.btn--primary` "Get Started" + `.btn--ghost` "Contact Sales"
- footer: `--bg-secondary` with `1px` top border, 4-col top grid (Brand, Product, Resources, Company), bottom copyright + Material Symbol social icons
- extra: Ask AI `.search-field` pattern and pastel `.card--showcase` simulated dashboard frames

## DO / DONT
- do: Restrict `--color-horizon-wash` to Hero and Final CTA backgrounds; restrict `--color-electric-signal` (`#1b55f5`) to primary buttons, links, arrows, and focus rings; simulate dashboards with `--color-charcoal-panel` inside pastel `.card--showcase` cards and trust logos as monochrome divs; keep product cards shadowless
- dont: Never use real Grafana Labs brand/logo/trademarks; never use `#1b55f5` as large background fills; never add drop shadows to product showcase cards; never require real external dashboard images
