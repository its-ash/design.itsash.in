# THEME: August Health EHR
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm cream editorial healthcare; soft botanical-pastel portrait halos, warm brown shadows, deep indigo pills
- brand: invent fictional brand name, product, and English copy; never use "August Health", its logo, trademarks, or product names

## TOKENS
- light: `--color-cream: #f8f3eb` (page canvas, never pure white; `#fefefe` where near-white needed); `--color-pure-white: #ffffff` (cards); `--color-primary-indigo: #4865ff` (primary action); `--color-lavender-mist: #a2baff` (secondary border); `--color-deep-ink: #080331` (primary text); `--color-stone: #333333` (secondary text); `--color-blossom: #f098d7` (tinted card); `--color-petal: #ffaefe` (accent); `--color-ember: #ff6d39` (vibrant); also define `--color-midnight-violet`, `--color-forest`, `--color-meadow`, `--color-true-black`, `--color-info-blue` plus contrast-paired generic tokens
- dark: dark mode tokens under `@media (prefers-color-scheme: dark)` and `.dark` with enforced contrast pairing
- shape: radii: nav `100px`, cards `16px`, links `24px`, badges/buttons/images `1600px`, special `100px`; shadows (`--shadow-sm`/`md`/`lg`/`xl`): warm brown `rgba(75,68,57,0.1)` / `rgba(99,91,79,0.08)` (never cool gray); base unit `8px`; scale `8, 16, 24, 32, 40, 64, 80, 128px`; max-width `1200px`; section gap `64px`; card padding `32px`; element gap `16px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `DM Serif Display` or `Source Serif 4` (Reckless Neue substitute) at weight `400` only for headings; `Inter` or `DM Sans` (Saans substitute) at `400, 500` for body/UI
- scale: caption `12px`, body-sm `14px`, body `16px`, subheading `20px`, heading-sm `24px`, heading `32px`, heading-lg `48px`, display `64px`; line-heights `1.0-1.6`
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `1600px` pill radius; primary `#4865ff` indigo fill; circular arrow button top-right on feature cards; circular indigo play button on testimonial video
- card: `16px` radius, `32px` padding, warm brown shadow, `#ffffff` or pastel-tinted surface
- other: optional `121deg` gradient accent (`pink -> indigo -> violet`) on final CTA

## SECTIONS
- header: rounded pill nav (`100px` radius) on `#f8f3eb` with theme toggle
- hero: centered headline stack (no sidebar image) flanked by scattered circular portrait frames (`1600px` radius) with pink/green/orange/white halos bleeding to viewport edges; small pill badge, serif display headline, sans subtext, primary indigo pill CTA + ghost secondary button
- features: 2-column card grid on `#f8f3eb` cream; 3 white/tinted cards each with icon, `24px` serif subheading, `16px` body, circular arrow button top-right
- how_it_works: 3 steps with numbered badges, serif heading, body text, `64px+` vertical spacing
- testimonials: centered serif headline above full-width video block (`16px` radius, cream/white surface, centered circular indigo play button) + grayscale partner logo strip on cream
- pricing: 3 white cards (`16px` radius, `32px` padding), middle tier highlighted with `#4865ff` indigo accent border, pill CTA per tier
- faq: accordion with warm brown shadows, serif question, sans answer
- cta: centered serif headline, subtext, primary indigo pill button on cream or `121deg` pink-to-indigo-to-violet gradient hero accent
- footer: logo, secondary links, muted text on `#f8f3eb` cream

## DO / DONT
- do: keep `#f8f3eb` cream canvas; use warm brown `rgba(75,68,57,0.1)`/`rgba(99,91,79,0.08)` shadows; restrict serif headings to weight `400`; bleed flanking portrait halos to viewport edges
- dont: never use pure white page bg or cool gray shadows; never use serif weights other than `400`
