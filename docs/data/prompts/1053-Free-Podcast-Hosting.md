# THEME: Botanical Broadcast Studio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Botanical broadcast studio; documentary, comfortable whitespace (~90% white page with 1 full-bleed dark band inversion), crisp `#e4e5e6` hairline borders, Forest Canopy accents, warm Citrus Note tip card.
- brand: Invent fictional podcast-hosting brand, product, and English copy; never use "Buzzsprout", its logo, trademarks, or product names.

## TOKENS
- light: primary (~90% white); `--color-forest-canopy`: `#214538` (primary filled CTA, active tab, 5-star ratings, stat/step numbers only; never wide bg/wash); `--color-studio-ink`: `#151e1b` (primary body/headings; never `#000` for body); `--color-graphite-body`: `#4d4d4f` (secondary/helper text); `--color-ash-border`: `#e4e5e6` (primary hairline border); `--color-fog-surface`: `#f4f4f4` (subtle alt bg / inactive pill hover); `--color-moss-wash`: `#e5ede9` (brand-tinted card/stat surface); `--color-paper-white`: `#fefefe` (canvas, never `#ffffff` where near-white needed); `--color-cast-iron`: `#000000` (icon fills sparingly); `--color-citrus-note`: `#faefc3` (highlight tip card surface only, never CTA/badge/status); `--color-link-green`: `#208619` (link/tag/`Listed` badge accent); plus `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: mandatory dark tokens under `@media (prefers-color-scheme: dark)` and `.dark`; preserve contrast pairing and editorial feel.
- shape: strict radius triad: `4px` buttons (never `>4px`), `8px` cards/inputs/images/tab-pills (`12px` feature cards where card chrome used), `9999px` avatars; shadows `--shadow-xl` (`0px 20px 25px -5px rgba(0,0,0,0.1), 0px 8px 10px -6px rgba(0,0,0,0.1)`) for product mockup cards only, `--shadow-xl-2` (`0px 10px 36px 0px rgba(0,0,0,0.16)`) for rare spotlight cards, plus `--shadow-sm`/`--shadow-md`; spacing `4px` base (`4, 8, 12, 16, 20, 24, 28, 32, 40, 48, 80, 96, 100, 128, 132, 156` px), max-width `1200px`, section gap `80px`, card padding `24px`, element gap `16px`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `Inter` (Graphik substitute; max UI/button/body weight `500`, reserve `700` for section headings/stats); `--font-display`: `Bebas Neue` or `Oswald` (Girott substitute; `168px` uppercase single hero headline only, never below `100px`, never section headings).
- scale: `--text-caption` `12px` `1.5` lh `0`; `--text-body-sm` `14px` `1.5` lh `-0.042px`; `--text-body` `16px` `1.5` lh `-0.08px` (negative tracking scales to `-0.96px` at `60px`); `--text-subheading` `18px` `1.43` lh `-0.108px`; `--text-heading-sm` `24px` `1.33` lh `-0.192px`; `--text-heading` `30px` `1.2` lh `-0.3px`; `--text-heading-lg` `48px` `1.1` lh `-0.576px`; `--text-display` `168px` `1.0` lh `13.9px` tracking uppercase.
- icons: Google Material Symbols/Icons exclusively (no raw inline SVGs or local files); green leaf logo icon, `24px` outlined `1.5px`-stroke feature icons in `#214538` (never filled), `16px` filled 5-star icons in `#214538`, checkmark, chevron.

## COMPONENT OVERRIDES
- btn: Primary `#214538` bg, white text, Inter `500` `16px`, `4px` radius (max), `13px 20px` pad (nav CTA `13px 17px`); Ghost text link (`Log In` / hero secondary).
- card: rely on `1px solid #e4e5e6` hairline borders (no heavy drop shadows except mockup `--shadow-xl` and spotlight `--shadow-xl-2`); Listing Status Card (`8px` radius, `1px #e4e5e6`, `24px` v-pad, `"Listed"` `#208619` + checkmark or `"Get Listed"` `#151e1b`); Stat Highlight Card (`#e5ede9` bg, `8px` radius, `24px` pad, `48px` Inter `700` `#214538` `-0.576px` tracking + `14px` label); Highlight Tip Card (`#faefc3` bg, `8px` radius, `20px` pad, Inter `500` `16px` `#151e1b`, sticky-note feel).
- other: Input (`1px solid #e4e5e6`, `8px` radius, `12px 16px` pad, `#ffffff` bg, `#4d4d4f` `16px` placeholder, focus border `#214538`, no focus shadow); Tab Filter Pill (`8px` radius, `10px 20px` pad, Inter `500` `14px`, default `1px solid #e4e5e6` `#151e1b` on `#ffffff`, inactive hover `#f4f4f4`, active `#214538` bg `#ffffff` text borderless).

## SECTIONS
- header: flat non-sticky `64-72px` bar, white bg, no border-bottom or `1px #e4e5e6`; left fictional wordmark in `#214538` + green leaf Material Icon; center links Inter `500` `15px` `#151e1b` (`20-24px` gap); right `Log In` ghost link + `4px`-radius Primary CTA + theme toggle.
- hero: 60/40 split; left `168px` Bebas Neue/Oswald w600 uppercase `#214538` (`13.9px` tracking) single headline, `18px` Inter `400` `#4d4d4f` subtext, Primary CTA + ghost link; right product mockup card (`8px` radius, `--shadow-xl`, white bg, nested `12-20px` rounded device-frame panels).
- features: 3 equal columns floating on white (`80px` gap above, no card chrome; `12px` radius if card chrome used); `24px` outlined `1.5px`-stroke `#214538` icon, `18px` Inter `600` `#151e1b`, `15px` Inter `400` `#4d4d4f` (`~200px` max-width).
- how_it_works: 3 numbered steps (numbers in `#214538`), title, description; separated by hairlines or spacing.
- testimonials: 3-col grid floating on white (no card chrome); five `16px` filled `#214538` stars (`4px` gap), centered Inter `600` `18px` `#151e1b` quote heading, `14px` `#4d4d4f` body, `12px` italic `#4d4d4f` attribution.
- pricing: 3 cards (`8px` radius, `1px #e4e5e6`, `24px` pad); highlighted tier uses `#e5ede9` Moss Wash bg or `#214538` accent border; `48px` Inter `700` `#214538` price, feature list, `4px`-radius CTA.
- faq: accordion with `16-18px` Inter `600` `#151e1b` questions, `15px` Inter `400` `#4d4d4f` answers, Material Icon chevron, hairline dividers.
- cta: centered on white; `30-48px` Inter `700` `#151e1b` headline, subtext, Primary CTA; optional `#faefc3` Citrus Note highlight card.
- footer: white bg, `1px #e4e5e6` top border, `#214538` logo, multi-column Inter `400` `14px` `#4d4d4f` links, copyright.
- extra: Dark Band Section (single full-bleed dark inversion on page; `80px` v-pad, `#151e1b` with `30-40%` opacity photo-scrim gradient placeholder, `35-48px` Inter `700` `#ffffff` `-0.4px` tracking headline, `16px` Inter `400` `rgba(255,255,255,0.8)` subtext); optional Listing Status / Stat Highlight / Highlight Tip cards + platform social-proof text/icons.

## DO / DONT
- do: keep page ~90% white within `1200px` max-width except the single full-bleed Dark Band; apply negative letter-spacing scaling (`-0.08px` at `16px` to `-0.96px` at `60px`); use `#214538` strictly for primary CTA, active tab, 5-star ratings, and stat/step numbers.
- dont: reference "Buzzsprout" or its products/logos; use `700` bold on body/button text (max UI weight `500`); use `#000` for body text; use button radius above `4px`; use display face below `100px` or for section headings; use `#faefc3` for CTAs/badges/status; add extra chromatic colors, decorative illustrations, or 3D renders.
