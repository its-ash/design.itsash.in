# THEME: Midnight Aurora Console
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Midnight aurora console; deep charcoal-slate canvas (`#232324`), monochrome terminal precision, visible coordinate grid, single pastel aurora gradient strictly for decorative hero bars.
- brand: Invent fictional brand name, product, and English copy; never use "Langbase", its logo, trademarks, or product names.

## TOKENS
- light: optional light mode; use `#fefefe` (never `#ffffff`); enforce dark-on-light contrast pairing.
- dark: mandatory dark-first experience; `--bg-primary`: `#232324` (page canvas, never `#000000`); `--bg-secondary` / nav band: `#0e0e10`; `--bg-recess`: `#181818` (inputs/recessed surfaces); `--text-primary`: `#fafafa`; `--text-secondary`: `#ebeced`; `--text-muted`: `#a1a1aa`; `--text-ash`: `#696970`; smoke: `#454546`; `--border-default`: `#232324` (hairline); `--border-wire`: `#5c5c61`; `--color-aurora`: `linear-gradient(to right, #f6d1ac, #f3b5d2, #c7b8f5, #a7eadc, #afcdf6)` (decoration only, never button fill/text/border); plus `--primary`, `--secondary`, `--border-error`, `--border-success`.
- shape: `--radius-sm`: `4px` (tags, icons, inputs); `--radius-md`: `12px` (cards); `--radius-pill`: `9999px` (buttons; `100px` large buttons); `--shadow-subtle`: `rgba(0,0,0,0.1) 0px 1px 3px 0px, rgba(0,0,0,0.1) 0px 1px 2px -1px` (primary CTA only; cards have no static shadow); spacing `4px` base (`--spacing-4`, `8`, `12`, `16`, `24`, `32`, `40`, `48`, `80`), max-width `1200px`, section gap `64-80px`, card padding `24px`, element gap `12px`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `GeistSans` (substitute `Inter`) 400/500/600/700; `--font-mono`: `GeistMono` (substitute `JetBrains Mono`) 400/500; OpenType `"ss01" on, "cv11" on`.
- scale: GeistSans `12/14/16/18/20/48px`, tracking `-0.025em` (hero headline `48px` w500 `#fafafa`, `-1.2px` tracking, `56px` lh, max 2 lines); GeistMono `12/13/16/60/72px`, tracking `-0.3em` at `60-72px` (optional `60px` terminal hero feel).
- icons: Google Material Symbols exclusively (no raw inline SVGs or local icon files); monochrome only; `16px` `4px`-radius icon in announcement strip.

## COMPONENT OVERRIDES
- btn: Primary Pill `#fafafa` bg, `#000000` text, `9999px` radius (`100px` large), `8px 16px` or `10px 20px` pad, GeistSans `14px` w500, `--shadow-subtle`, no color change on hover; Ghost Pill transparent bg, `1px solid #5c5c61`, `#fafafa` text, `9999px` radius, same pad.
- card: Dark Card Surface `#232324` bg, `1px solid #5c5c61` wire border, `12px` radius, `24px` pad, no static shadow; hover `translateY(-2px)` or shadow shift; `:focus-within` border highlight.
- other: Input `#181818` bg, `1px solid #5c5c61`, `4px` radius, `12px 16px` pad, GeistMono `13px` (code) / GeistSans `14px` (text), `#a1a1aa` placeholder, focus `1px solid #fafafa` border with no glow.

## SECTIONS
- header: Sticky Nav `~56px` height, `#0e0e10` bg, `1px solid #232324` bottom border; logo left; GeistSans `14px` w500 `#a1a1aa` center links; primary pill CTA + theme toggle right.
- hero: two-column split over visible coordinate grid (`1px #232324` lines); left `48px` 2-line headline (or `60px` GeistMono) + dual pill CTAs (primary + ghost); right fragmented aurora bars (`8px` height, varying widths, `--color-aurora` gradient).
- features: 3 Dark Card Surface cards (`#232324`, `1px solid #5c5c61`, `12px` radius, `24px` pad) with icon, title, description.
- how_it_works: 3 steps with numbers/icons and descriptions.
- testimonials: 3 testimonial cards.
- pricing: 3 tiers with feature lists and pill CTAs.
- faq: accordion-style Q&A.
- cta: centered headline + primary pill button.
- footer: secondary links, copyright, theme toggle.
- extra: Announcement Strip above nav (full-width band, `1px solid #232324` border all sides, `8px` vertical pad, `16px` `4px`-radius icon, centered GeistSans `12px` `#a1a1aa`); Logo Trust Strip below hero (`"Trusted by developers at 5000+ companies"` in GeistSans `12px` `#a1a1aa`, 6+5 grid of monochrome wordmarks `#fafafa`/`#a1a1aa`, `24px` col gap, `32px` row gap).

## DO / DONT
- do: enforce dark-first monochrome console aesthetic; enable OpenType `"ss01" on, "cv11" on`; keep `--shadow-subtle` exclusively on primary CTA; reserve `--color-aurora` for decorative hero bars only.
- dont: reference "Langbase" or its trademarks; use `#000000` as page background (use `#232324`) or `#ffffff` in light mode (use `#fefefe`); apply aurora or chromatic colors to buttons, links, text, or icons; add glow to focused inputs.
