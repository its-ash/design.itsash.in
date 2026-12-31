# THEME: Zapier Warm Automation
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS workflow automation; professional, warm, trustworthy; unbleached-paper cream canvas, border-forward structure (1px sand borders over shadows), charcoal inverted bands, orange accent.
- brand: Workflow-automation SaaS; English copy with specific SaaS automation headlines, feature titles, step descriptions, quotes, tier prices, FAQ Q&As, and footer links.

## TOKENS
- light: primary experience; `--primary`: `#ff4f00` (Zapier Orange: CTAs, active tab underline, indicators, icon accents); `--primary-hover`: `#e64700`; `--secondary`: `#201515` (Warm Black); `--bg-primary`: `#fffefb` (Warm Cream, never `#ffffff`; near-white `#fefefe`); `--bg-secondary`: `#eceae3` (Light Sand); `--bg-tertiary`: `#36342e` (Charcoal inverted bands); `--text-primary`: `#201515`; `--text-secondary`: `#36342e`; `--text-muted`: `#939084` (Warm Gray); `--text-on-dark`: `#fffefb`; `--border-default`: `#c5c0b1` (Sand); `--border-strong`: `#939084`; `--text-success`/`--border-success`: `#1a7f37`; `--text-error`/`--border-error`: `#b3261e`.
- dark: mandatory warm-dark variant (never cold blue-black); backgrounds `#201515` (Warm Black) / `#36342e` (Charcoal); text `#fffefb`; muted text `#b5b2aa` (Mid Warm); borders warm umber `#4a443c`; orange `#ff4f00` preserved (brighten to `#ff5c14` if contrast requires).
- shape: `--radius-sm`: `4px` (orange primary CTA); `--radius-md`: `8px` (dark/outline buttons, cards, panels); `--radius-lg`: `12px` (large panels); `--radius-pill`: `20px` (pills, tags, badges); primary divider `1px solid #c5c0b1`; `--shadow-sm`: `0 1px 2px rgba(32, 21, 21, 0.06)`; `--shadow-md`: `0 4px 12px rgba(32, 21, 21, 0.10)` (sparingly; elevation via border shift + `#eceae3` fill); `--spacing-gap`: `1.5rem`; `--z-dropdown`: `100`; `--z-modal`: `1000`; `--z-toast`: `1100`.
- motion: `--transition-fast`: `150ms`; `--transition-normal`: `250ms`; `--ease-standard`: `cubic-bezier(0.4, 0, 0.2, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `'Inter', sans-serif` (400/500/600); `--font-display`: `'Archivo', sans-serif` (500, substitutes Degular Display; note in CSS comment); `--font-serif`: `'Newsreader', serif` (300 + italic, substitutes GT Alpina; note in CSS comment).
- scale: hero headline `--font-display` `clamp(40px, 7vw, 80px)` / w500 / `0.90` lh / `-0.02em` tracking / `#201515`; section headings display font `32-48px` / `1.05` lh; eyebrows Inter 600 `12-13px` uppercase `0.08em` tracking (`--text-muted` or `--primary`); body Inter 400/500 `16-18px` / `1.6` lh / `#36342e`; Newsreader 300 italic for testimonial pull-quotes + 1 FAQ intro line.
- icons: Google Material Symbols exclusively (no raw SVGs or local files); `menu`, `check_circle`, `expand_more`, `progress_activity`, `error`, `close`, social icons.

## COMPONENT OVERRIDES
- btn: padding `20px 24px` on all buttons; `.btn--primary` `#ff4f00` bg, `4px` radius, `#fffefb` text, Inter 600 `18px` (AA large-text contrast); `.btn--dark` `#201515` bg, `8px` radius, `#fffefb` text; `.btn--outline` transparent, `1px` sand border, `8px` radius, `#36342e` text; `.btn--danger` distinct in both themes; focus `outline: 2px solid var(--primary); outline-offset: 2px`; active `scale(0.97)`; loading `progress_activity` spinner.
- card: `1px` sand border (`#c5c0b1`), `8px` radius, cream or `#eceae3` fill; hover border darkens to `--border-strong` (`#939084`) + `translateY(-2px)` (no shadow change); `:focus-within` highlights border.
- other: pills `#eceae3` bg, `1px` sand border, `20px` radius, Inter 500 `13px`; active tab/nav underline `box-shadow: rgb(255, 79, 0) 0px -4px 0px 0px inset`; newsletter `.input-group` with `check_circle`/`error` icons + `aria-live="polite"`; optional hero demo modal.

## SECTIONS
- header: sticky, cream bg, `1px` sand bottom border; wordmark logo; anchor links (Features, How It Works, Pricing, FAQ) with inset orange underline hover/active; theme toggle (repeated in footer); orange `Start free` CTA; mobile `menu` disclosure panel.
- hero: eyebrow pill (`Workflow automation`), display headline `56-80px` w500 lh `0.90`, Inter subcopy, primary orange `Start free` + dark `8px`-radius `See how it works` CTAs; pure-CSS border-forward workflow mock panel (trigger app -> action app via Material Symbols, pills, sand-bordered connectors, no images); muted trust line beneath.
- features: 3-column grid (1 col mobile); cream/`#eceae3` cards, `1px` sand border, `8px` radius, orange Material Symbol icon, display title, Inter body; border-darkening + `translateY(-2px)` hover, `:focus-within` border highlight.
- how_it_works: accessible tablist (`role="tablist"`/`tab`/`tabpanel`, arrow keys, `aria-selected`, `aria-controls`, `tabindex`); 3 tabs (`Pick a trigger`, `Choose an action`, `Automate it`), active tab uses `box-shadow: rgb(255, 79, 0) 0px -4px 0px 0px inset`; panel shows step number, display title, Inter description, bordered visual mock.
- testimonials: 3 bordered quote cards (or 1 featured + 2 supporting); Newsreader 300 italic pull-quotes; author Inter 600, role Warm Gray; CSS circle initials avatar (no external images).
- pricing: Monthly/Annual `20px`-radius segmented pill toggle (`aria-pressed`, JS price update + `aria-live="polite"`); 3 tiers: Starter, Pro (featured: `2px` orange border, `Most popular` pill, orange primary CTA), Team (dark/outline `8px` CTAs); display-font prices; orange `check_circle` feature lists.
- faq: 1 Newsreader 300 italic intro line; 5-6 question accordion; `1px` sand border per item, Inter 600 question, `expand_more` rotating `180deg` open, CSS grid-rows/max-height animation; state shown by icon rotation + border emphasis (never color alone).
- cta: full-width inverted band (`#36342e` or `#201515` bg, `#fffefb` text), top/bottom sand borders; display headline, Inter subcopy, orange `4px`-radius CTA (`#fffefb` text), subtle secondary link.
- footer: top sand border; brand wordmark + tagline; columns (Product, Company, Resources, Legal); newsletter `.input-group`; Material Symbol social icons; theme toggle repeat; legal bar; Warm Gray links hovering to orange with inset underline.

## DO / DONT
- do: keep Light mode primary with full Warm Dark mode; express elevation via sand borders + `#eceae3` fills; note Degular Display -> Archivo and GT Alpina -> Newsreader in CSS comments; place theme toggle in nav and footer.
- dont: use `#ffffff` (use `#fffefb` or `#fefefe`); use cold blue-black in dark mode; use `#ff4f00` for body text on cream; change card shadows on hover; use external images for workflow mock or testimonial avatars.
