# THEME: Ambrook
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm agrarian editorial; parchment canvas (`#fcfaf1`), ink-dark type (`#211b15`), honey-amber accent (`#e8b672`), desaturated olive/wheat/bark palette, restrained wt 500 headlines, candid full-sun documentary photos.
- brand: Invent fictional brand, product, and English copy; never use "Ambrook", its logo, trademarks, or real product names.

## TOKENS
- light: `--color-parchment:#fcfaf1` (`--bg-primary` canvas; never pure white; `#fefefe` only where near-white needed); `--color-bone:#efe9e0` (`--bg-secondary`, `--border-subtle`); `--color-pure-white:#ffffff`; `--color-loam:#c7bcaf` (`--border-default`); `--color-bark:#96897b` (`--text-muted`); `--color-saddle:#50463c` (`--text-secondary`); `--color-ink:#211b15` (`--text-primary`, `--border-strong`); `--color-charcoal-olive:#252a23`; `--color-deep-olive:#434f40`; `--color-sage:#7a9779`; `--color-honey-amber:#e8b672` (`--primary`); `--color-wheat:#f0c891`.
- dark: `.dark` & `@media (prefers-color-scheme: dark)` invert parchment (`#fcfaf1`) <-> charcoal olive (`#252a23`), ink (`#211b15`) <-> parchment text, keeping `#e8b672` honey amber as accent.
- shape: `--radius-sm:3.75px`, `--radius-md:7.5px`, `--radius-pill:9999px` (collage photos 0px); `--spacing-4/8/40/60/68/120`; zero drop shadows anywhere (hierarchy via surface color + hairline borders only).
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts substitutes for Lateral (`Inter`, `--font-lateral`), Lateral Display (`Source Serif Pro` / Tiempos Text, `--font-lateral-display`), Lateral Narrow (`Inter` condensed, `--font-lateral-narrow`).
- scale: `--text-caption:11px`; `--text-eyebrow:13px` (uppercase, ls 0.058em); `--text-body:15px`; `--text-body-lg:17px`; `--text-subheading:19px`; `--text-heading-sm:30px`; `--text-heading:38px`; `--text-heading-lg:53px`; `--text-display:68px`; display headlines wt 500, ls -0.011em, lh 1.0-1.14.
- icons: Google Material Symbols only (thin-stroke monochrome trust icons, check icons, rotating FAQ chevron).

## COMPONENT OVERRIDES
- btn: Primary (`#e8b672` honey amber bg, `#211b15` ink text, 3.75px radius, 15px 30px pad, wt 500, trailing `->` arrow, no shadow, hover darkens amber); Ghost (transparent bg, 1px `#211b15` ink border, ink text, 3.75px radius, 9px 15px pad).
- card: 1px `#efe9e0` bone border, no shadow, hover `translateY(-2px)` + border shift; Feature cards use transparent bg, 1px bone border, 45px 30px pad.
- other: Email Capture Input (ink border, 3.75px radius, bark placeholder "Enter your email", embedded amber `->` submit button; focus keeps ink border with no color shift).

## SECTIONS
- header: Minimal top nav, no shadow; wordmark left, center links, Log In / Sign Up Ghost button right.
- hero: `#fcfaf1` parchment canvas; uppercase eyebrow (`0.058em` ls, "ACCOUNTING SOFTWARE" style) -> 68px wt 500 display headline -> 17px `#50463c` subtext -> email capture input + embedded amber `->` button -> trust signal row (flex, 8px gap, 13px ink, thin monochrome icons: "30-day free trial", "Live onboarding", "US-based support", "4.7 Trustpilot").
- features: 3-col grid; 1px bone border, transparent bg, 45px 30px pad, monochrome line-art illustration (tractor/cow/crane style, ~1.5px ink stroke), 15px wt 500 industry/name label + `->` arrow, no shadow.
- how_it_works: 3 numbered steps (eyebrow + heading + body), flex row desktop -> column mobile.
- testimonials: Centered quote, author name/role, subtle bone underline, no card background.
- pricing: 3-col grid; middle tier highlighted with honey-amber border or bone bg; tier eyebrow, price display, check-icon feature list, primary CTA on recommended tier, ghost on others.
- faq: Accordion with ink borders, rotating chevron icon.
- cta: Centered headline + subtext + amber button.
- footer: `#efe9e0` bone background band, link columns, 13px saddle links with 1px bone underline & 15px row gap, secondary links.
- extra: Documentary Photo Collage (5-6 overlapping candid full-sun photos: welder, rancher, trucker, farmer, mechanic via `https://placehold.co` placeholders; 2-4px `#fcfaf1` border, -3deg to +3deg rotation, 0px radius).

## DO / DONT
- do: Keep headlines restrained at weight 500; use documentary full-sun photos (`https://placehold.co` placeholders) and monochrome line-art strokes; communicate hierarchy via surface tint and hairlines.
- dont: Zero drop shadows anywhere; never use `#ffffff` as light page canvas (`#fcfaf1` only); no color shift on input focus; no card backgrounds behind testimonials; no border radius on collage photos.
