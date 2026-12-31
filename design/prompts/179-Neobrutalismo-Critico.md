# THEME: Critical Neobrutalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: independent social & political critique blog (2026+ alternative journalism); bold, direct, raw, impactful, honest, unfiltered, strong; abrupt stepped motion
- brand: RAW DISPATCH (consistent in logo, hero, footer); unfiltered English copy

## TOKENS
- light: `--primary:#000000`; `--secondary:#CC0000` (Alert Red); `--bg-primary:#FEFEFE` (canvas, never `#FFFFFF`); `--bg-secondary:#FFFFFF` (permitted ONLY as fill of bordered content blocks); `--text-primary:#000000`; `--text-secondary:#36454F` (Lead Gray); `--text-success:#4B5320` (Military Green); `--text-error:#CC0000`; `--border-default:#000000`; `--border-error:#CC0000`; `--border-success:#4B5320`; `--accent-yellow:#FFD700` (Caution Yellow, always pairs with black text in both modes); `--accent-blue:#000080` (Dark Blue); `--accent-orange:#CC5500` (Burnt Orange)
- dark: (mandatory override of light-only source spec) `.dark` on `<html>`: `--primary:#FEFEFE`; `--secondary:#FF3333`; `--bg-primary:#0A0A0A`; `--bg-secondary:#000000`; `--text-primary:#FEFEFE`; `--text-secondary:#AEBAC2`; `--text-success:#9CB340`; `--text-error:#FF4D4D`; `--border-default:#FEFEFE`; `--border-error:#FF4D4D`; `--border-success:#9CB340`; `--shadow-sm:3px 3px 0 #CC0000`; `--shadow-md:5px 5px 0 #CC0000`; Caution Yellow fills keep black text; accent text on dark brightened for WCAG AA
- shape: `--radius-sm:0`; `--radius-md:0`; `--radius-lg:0`; `--shadow-sm:3px 3px 0 #36454F`; `--shadow-md:5px 5px 0 #000000`; 2px solid borders (`2px solid #CC0000` on emphasis blocks); `.container` max-width 1200px; `--spacing-gap:1.5rem`
- motion: `--transition-fast:80ms`; `--transition-normal:150ms`; `--ease-standard:linear` (`steps()` permitted, e.g. `steps(3)` stamp-in reveals <=150ms); `scroll-behavior:auto`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Roboto Condensed` (400, 700, `--font-base`)
- scale: uppercase headlines, nav, buttons, labels, badges; `.headline-bold` hero `clamp(2.75rem, 7vw, 5.5rem)`, subhead `1.125-1.25rem`; body sentence-case >=16px, line-height 1.5
- icons: Google Material Symbols (Outlined) inside bordered square chips (`light_mode`/`dark_mode`, `menu`, `campaign`, `fact_check`, `forum`, `arrow_forward`, `format_quote`, `check`, `close`, `add`/`remove` or `expand_more`, `feed`, `progress`)

## COMPONENT OVERRIDES
- btn: `.btn` (`.btn-primary`, `.btn-secondary`, `.btn-accent`, `.btn-danger`); 2px border, hard shadow, 0 radius, uppercase 700; hover `translate(-2px,-2px)` + shadow 3px->5px (`var(--transition-fast) linear`); focus `outline:3px solid var(--secondary); outline-offset:2px`; active `scale(0.97) translate(2px,2px)` + shadow 0; `.btn-accent` Caution Yellow + black text; `.btn-danger` Alert Red + white text (brightened dark)
- card: `.card.article-block-border` (`2px solid var(--border-default)`, `--bg-secondary`, `--shadow-sm`, 0 radius); hover `translateY(-2px)` + shadow growth; focus-within border `var(--secondary)`; `.card--skeleton` uses hard-edged stepped opacity blink; `.card--empty` uses `feed` icon
- other: mandatory verbatim classes `.headline-bold`, `.article-block-border`, `.bw-image-accent`; `.highlight-mark` hard-edged accent snap-in (at least 1 static highlight on load); `.bw-image-accent` applies `filter:grayscale(1) contrast(1.05)` + solid accent offset frame/corner tag, snaps to full color on hover/focus; `::selection` Caution Yellow bg + black text; skip-to-content link Caution Yellow bg + black text; state classes `.is-loading`, `.is-success`, `.is-error`, `.is-open`, `.in-view`; 2px solid input border

## SECTIONS
- header: sticky, `--bg-primary`, 3px solid bottom border; "RAW DISPATCH" wordmark (1 letter/block in Alert Red), anchor nav (HOW IT WORKS, PRICING, FAQ, MANIFESTO), "SUBSCRIBE" `.btn`, square hard-bordered theme toggle (instant icon swap), mobile `menu` panel (`--z-dropdown`, `flex-direction: column`)
- hero: kicker ("NO SPONSORS. NO FILTERS."), `.headline-bold` with `.highlight-mark` keyword, subhead, CTAs ("READ THE LATEST", "OUR MANIFESTO"), `.bw-image-accent` picsum image (Alert Red frame + caption), 3-block stats strip ("0 SPONSORS" / "100% READER-FUNDED" / "UNFILTERED SINCE 2026"), black marquee ticker with Alert Red "ALERT" lead-in
- features: 3 rigid equal-width flex columns (`flex:1 1 0`); `.card.article-block-border` with Material icon chips (`campaign`, `fact_check`, `forum`), uppercase title, 2-3 sentence copy (unfiltered takes, verified claims, reader debate)
- how_it_works: 3 rigid columns ("01 SUBSCRIBE", "02 READ UNFILTERED", "03 JOIN THE DEBATE"); oversized numerals in Alert Red / Caution Yellow / Burnt Orange; desktop-only `arrow_forward` icons between steps
- testimonials: 3 `.article-block-border` cards with oversized `format_quote`, quote, name + role, `.bw-image-accent` picsum avatar + accent frame; alternating red, yellow, orange borders
- pricing: 3 rigid columns: "THE READER" (free), "THE MEMBER" (highlighted: 2px Alert Red border, Caution Yellow "MOST CRITICAL" badge, `--shadow-md`, `.btn-primary`), "THE AGITATOR" (premium); `check` icon lists; CTAs anchor to newsletter
- faq: 5-6 items, custom `<button aria-expanded>` + `role="region"` panel (`grid-template-rows: 0fr->1fr`, `var(--transition-fast)`), `add`/`remove` or 90deg `expand_more`
- cta: inverted block (`bg: var(--primary)`, `color: var(--bg-primary)`), huge `.headline-bold` (e.g. "MAKE THEM UNCOMFORTABLE."), supporting copy, newsletter `.input-group` + `.btn` state machine (`setTimeout`), secondary link "Read the manifesto"
- footer: inverted, 4 flex columns (brand blurb, SECTIONS, ABOUT, LEGAL), Material Symbol social links (44px), smaller secondary links with Caution Yellow underline snap on hover, copyright

## DO / DONT
- do: custom CSS in `style.css` (Tailwind optional only via `@layer`/`@apply`); flat lowercase kebab-case matching `.headline-bold`, `.article-block-border`, `.bw-image-accent`; IntersectionObserver `.in-view` applied by JS only (visible without JS); seeded picsum URLs `https://picsum.photos/seed/<seed>/<w>/<h>.jpg`; collapse animations under `prefers-reduced-motion`
- dont: soft cubic-bezier fades; `#FFFFFF` as page canvas; rounded corners or blurred shadows; mixing BEM with kebab-case; `overflow-x: hidden` as a mobile band-aid (use `clamp()`, `flex-wrap`, `min-width:0`); emoji-as-icons or inline SVGs
