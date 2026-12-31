# THEME: Stripe Fintech Elegance
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Premium fintech infrastructure aesthetic; ultra-light weight-300 authority headlines, blue-tinted multi-layered shadows, Stripe-purple accent, conservative 4-8px radii, constant deep-indigo brand bands.
- brand: Fictional modern payments/fintech infrastructure brand; realistic specific English copy; zero lorem ipsum; strict BEM (`block__element--modifier`) across HTML, CSS, and JS (Tailwind CDN permitted for layout utilities only).

## TOKENS
- light: `--primary:#533afd` (Stripe Purple); `--secondary:#ea2261` (Ruby); `--accent-magenta:#f96bee`; `--gradient-accent:linear-gradient(135deg, #ea2261, #f96bee)` (decorative only, never body text); `--brand-dark:#1c1e54` (dark brand sections, constant in both themes); `--navy-deep:#0d253d`; `--bg-primary:#fefefe` (substituted for `#ffffff`); `--bg-secondary:#f6f9fc`; `--text-primary:#061b31` (Deep Navy headings, never black); `--text-secondary:#64748d` (Body); `--border-default:#e5edf5`; `--text-success:#0e9f6e`; `--text-error:#dc3556`; derived `--border-success`/`--border-error`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` (`localStorage` key `"theme"`); `--bg-primary:#061b31`; `--bg-secondary:#0d253d`; `--text-primary:#fefefe`; `--text-secondary:#9fb3c8` (WCAG AA on `#061b31`); `--border-default:rgba(229,237,245,0.14)`; `--primary:#533afd` (white-text filled CTAs) / brightened `#7a5cff` (link text on dark surfaces); deepened shadows (`rgba(0,0,0,0.5)`); `--brand-dark:#1c1e54` stays constant.
- shape: conservative radii ONLY (`4-8px`, never larger): `--radius-sm:4px`, `--radius-md:6px`, `--radius-lg:8px`; `--shadow-md:rgba(50,50,93,0.25) 0px 30px 45px -30px, rgba(0,0,0,0.1) 0px 18px 36px -18px`; `--shadow-sm:rgba(50,50,93,0.12) 0px 8px 16px -8px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`.
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; CSS-only FAQ transition; `prefers-reduced-motion` disables transforms, shimmer, and drawer slides while retaining simple opacity fades.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"Inter", system-ui` (Google Fonts weights 300, 400, 500, 600; Söhne substituted with Inter, `system-ui` fallback).
- scale: weight `300` headlines, `400` body, `500` buttons/labels/eyebrows; display tracking `-1.4px` at `56px` (`~-0.025em` for `>=48px`, never negative below `~18px`); OpenType `font-feature-settings:"ss01" 1` on all text; `font-variant-numeric:tabular-nums` on stats, prices, step numerals, footer year.
- icons: Google Material Symbols Outlined (`progress_activity`, `close`, `expand_more`, `menu`, `format_quote`, `check`, sun/moon toggle, feature/social icons); zero inline SVGs, zero local icon files.

## COMPONENT OVERRIDES
- btn: `--radius-md` (6px), weight 500, `--transition-fast`; `.btn-primary` (`--primary` + white text), `.btn-secondary` (transparent + 1px `--border-default` + `--text-primary`, inverted on dark sections), `.btn-danger` (`--secondary` + white text, distinct in both themes), `.btn-light` (white + `--primary` text for dark brand sections); focus 2px `--primary` outline offset 2px; `.is-loading` swaps label for rotating `progress_activity`.
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg` (8px), `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; focus-within `--primary` border; `.card--skeleton`, `.card--empty`.
- other: Tailwind CSS CDN (`https://cdn.tailwindcss.com`) for layout + `style.css` BEM components; `.input-group` (min-height 44px, `--radius-md`, `--bg-primary`, `--border-default`, focus 2px `--primary` ring); demo modal (`--z-modal:1000`, backdrop `rgba(6,27,49,0.55)`, `close` button, focus trap + return, scroll lock, `.card--empty` placeholder); CSS-only FAQ accordion (`expand_more` rotates 180deg).

## SECTIONS
- header: sticky, backdrop blur + `--border-default` bottom on scroll (`--z-dropdown:100`); weight-300 brand wordmark, 4 anchor links (Features, How It Works, Pricing, FAQ), sun/moon toggle, `.btn-primary` CTA; mobile `menu` drawer.
- hero: `#fefefe` canvas + subtle blurred Ruby->Magenta gradient decoration (`aria-hidden`); weight-300 `--text-primary` headline (`~56px`, `-1.4px` tracking, optional `--primary` or gradient accent word); `--text-secondary` subcopy; `.btn-primary` "Start now" + `.btn-secondary` "Watch the demo" (opens modal); trust row (fictional text wordmarks + `tabular-nums` stat); right/stacked product mock panel (`--radius-lg`, exact `--shadow-md`).
- features: `#fefefe` section; purple weight-500 eyebrow, weight-300 H2, `--text-secondary` subcopy; 3 cards (3->1) with Material icon in purple-tinted tile, weight-300 title, body, underlined-on-hover "Learn more" link (`--primary`).
- how_it_works: constant `--brand-dark:#1c1e54` in BOTH themes; `#fefefe` weight-300 headings + light secondary copy; 3 steps with oversized `tabular-nums` `01`/`02`/`03` in `--gradient-accent` or `--primary`, Material icon, weight-300 title, copy, desktop connecting line.
- testimonials: `#fefefe` section, 3 quote cards (3->1); `--gradient-accent` initials avatar circles, weight-500 name, `--text-secondary` role/company, `--primary` `format_quote` icon.
- pricing: `--bg-secondary` band; Monthly/Annual segmented control (`aria-pressed`, `aria-live="polite"` price updates, `tabular-nums`, Annual savings badge); 3 tiers (weight-300 price, `--text-success` `check` list, CTA); middle "Recommended" tier with 2px `--primary` border or gradient ring, subtle scale/elevation, badge chip.
- faq: `#fefefe` section, max-width `~720px` centered, 4-6 Q&As in CSS-only accordion.
- cta: constant `--brand-dark:#1c1e54` with Ruby->Magenta/purple gradient decoration; weight-300 light display headline (negative tracking), short copy, `.btn-light` or `.btn-primary`.
- footer: `--navy-deep:#0d253d` (token-adjusted dark mode), light text; brand blurb + validated newsletter `.input-group`; 4 link columns (Product, Company, Resources, Legal); Material Symbol social icons; bottom bar with `tabular-nums` copyright year + legal links.

## DO / DONT
- do: enforce 4-8px conservative radii, weight-300 headlines, `"ss01"` OpenType + `tabular-nums`, and constant `#1c1e54` dark brand sections across themes.
- dont: use pure `#ffffff` (use `#fefefe`), pure black `#000000` headings (use `#061b31`), radii >8px, negative tracking below `~18px`, gradient body text, or inline SVGs.
