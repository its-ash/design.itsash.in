# THEME: Anything
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: High-key monochrome atmospheric editorial with single fern-green accent; dreamy soft-focus photography (skies, clouds, wildflowers, surreal still-life like retro CRT in flowers) where objects float in light; calm continuous flow with generous whitespace.
- brand: Invent fictional brand, product, and English copy; never use "Anything", its logo, trademarks, or product names; wordmark set in Instrument Serif italic; consistent BEM or single fixed utility set.

## TOKENS
- light: `--color-paper`/`--bg-primary`: `#ffffff` (explicit canvas exception per spec; `#fefefe` only for unspecified near-white surfaces); `--color-snow`: `#f9f9f9` (card bg); `--color-cloud`: `#f2f2f2` (elevated surface/btn border/hover); `--color-pebble`: `#dbdbdb` (disabled btn bg); `--color-mist`: `#c4c4c4` (card/structural borders); `--color-fog`: `#bbbbbb` (hairlines); `--color-ash`: `linear-gradient(90deg, rgb(172,173,174) 0%, rgb(172,173,174) 30%, rgb(109,192,120) 35%, rgb(153,183,250) 40%, rgb(172,173,174) 45%, rgb(172,173,174) 100%)` (icon strokes, subtle heading tint, shimmer divider); `--color-ink-black`: `#000000` (headings/body/icon fills on light; not primary CTA alone); `--color-charcoal`: `#18191b` (secondary text, headings, deep UI); `--color-slate-mid`: `#6a6a6c` (body, helper, muted); `--color-steel`: `#7d7f80` (de-emphasized headings, inactive labels); `--color-fern`: `#448f52` (sole chromatic accent text/punctuation/flash); `--color-mint-wash`: `#dbeddf` (rare pale-green tonal break); map to `--primary`, `--secondary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; surfaces L1 `#ffffff`, L2 `#f9f9f9`, L3 `#f2f2f2`, L4 `#dbeddf`, L5 `#dbdbdb`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; monochrome + single-green-accent with contrast pairing; e.g. canvas `#0a0a0a`-`#111111`, light text `#f5f5f5`, accent `#6fc47a`.
- shape: max-width `1200px`; section gap `64px`+; card pad `20-24px`; element gap `12-16px`; spacing scale `4,6,8,12,15,16,18,20,22,24,25,30,32,40,50,64px`; radius cards/inputs/images `20px` (feature imagery occasionally `31px`), small `8px`, buttons `9999px`; `--shadow-sm`/`--shadow-md` only `rgba(0,0,0,0.1) 0px 10px 15px -3px, rgba(0,0,0,0.1) 0px 4px 6px -4px` (no deeper shadows); borders max `1px #c4c4c4`/`#bbbbbb`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; smooth height transition on FAQ accordion.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Instrument Serif` (400/500; italic wordmark signature, fallbacks `Cormorant Garamond Italic`/`Playfair Display Italic`); `Inter` (300/400/500/600/700; `--font-base`, fallbacks `DM Sans`/`IBM Plex Sans`); `Instrument Sans` (400/600; `--font-heading`/`--font-display`, fallbacks `Inter Tight`/`General Sans`).
- scale: caption `12px/1.5`; body `14px/1.56` (also `13px`/`16px`; apply `0.02em` tracking on all Inter <=14px); heading-sm `18px/1.5`; heading `24px/1.4` (Instrument Serif `16/24px`, lh `1.00/1.40/1.50`); heading-lg `29px/1.33`; display `42px/1.2` wt 600 (Instrument Sans `16/24/42px`, lh `1.20/1.40/1.50`).
- icons: Google Material Symbols only; no inline SVGs or local icons; imagery carries mood with icons minimal or absent.

## COMPONENT OVERRIDES
- btn: Dark Pill CTA only action style (`#000000`/`#18191b` fill, `9999px` radius, `10-12px` v / `16-20px` h pad, white Inter `14px` wt 500; no colored filled CTAs); Pebble Disabled (`#dbdbdb` bg, `#acadae` text, `9999px` radius, `10px` v pad, Inter `14px` wt 500); Ghost Nav Link (Inter `14px` wt 400, no bg/border, `#6a6a6c` or white on dark, hover `#18191b` or subtle underline).
- card: Soft Card (`20px` radius, `#f9f9f9` bg, `1px #c4c4c4` border, `20-24px` pad, soft shadow when elevated).
- other: Floating Glass Nav Bar (white frosted-glass pill, `20px` radius, `12px` v pad, centered, max-width `~960px` over hero); Hero Search Input (white, `20px` radius, `16-20px` pad, `~640-720px` wide, Inter `16px` `#6a6a6c` placeholder, right circular submit btn w/ up-arrow Material Symbol); Shimmer Gradient Divider (`1-2px` line using `--color-ash` gradient, decorative separator/progress/text fill only); Mint Wash Block (`#dbeddf` full-bleed or contained tonal break); Rounded Image (`20px` radius, `31px` feature img, no decorative frames/shadows).

## SECTIONS
- header: Floating frosted-glass pill nav over hero photo; Instrument Serif italic wordmark left (`24px`), 4 ghost nav links center, dark Pill CTA right + theme toggle.
- hero: Full-bleed high-key sky+flowers photo; centered Instrument Serif italic display wordmark (`#18191b`); Inter `16px` wt 400 `#6a6a6c` subtext; centered Hero Search Input (`~640-720px`, `20px` radius, up-arrow submit btn) as sole hero CTA.
- features: 3 Soft Cards in flex row (stack mobile), optional `20px`-radius top image, Instrument Sans `24px` wt 600 `#18191b` heading, Inter `14px` wt 400 `#6a6a6c` body, hover elevation + focus-within border highlight.
- how_it_works: 3 flex steps (mobile stack) with Instrument Sans number/label, title, Inter description; Shimmer Gradient Divider between steps or as separator.
- testimonials: 2-3 Soft Cards (quote, author, role) + empty-state fallback + Shimmer divider separator.
- pricing: 3 Soft Card tiers (Instrument Sans `24px` 600 name, display price, Material checkmarks, dark pill CTA on recommended tier, ghost/pebble on others); highlight recommended tier subtly via `#f2f2f2` surface or soft shadow (no colored borders).
- faq: Accordion (button + region pattern, smooth height transition, Inter `16px` 500 `#18191b` Q, Inter `14px` 400 `#6a6a6c` A).
- cta: Centered Instrument Sans `42px` 600 headline, subtext, 1 dark pill CTA; optional Mint Wash Block (`#dbeddf`) bg.
- footer: Columnar secondary ghost nav links, Instrument Serif italic wordmark, copyright, max `1px #bbbbbb` hairlines.

## DO / DONT
- do: Use `20px` radius on all cards/images/inputs and `9999px` exclusively on buttons; set wordmark in Instrument Serif italic; apply `0.02em` tracking on Inter <=14px; ration `#448f52` to at most one chromatic word per paragraph or gradient flash points; use `#ffffff` page canvas per spec exception.
- dont: No colored CTA buttons; no 0px/4px corners on cards/images; no borders >1px or heavy dividers; no extra accent hues; no display weights >600; no replacing Instrument Serif italic; no shadows deeper than Soft Card; no product screenshots, lifestyle people, or UI mockups in hero imagery.
