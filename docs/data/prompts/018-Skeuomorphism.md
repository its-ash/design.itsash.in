# THEME: Skeuomorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Realistic, tactile, textured, detailed (2007-2012 iOS era); physical material emulation (leather, brushed metal, wood grain, aged paper).
- brand: Realistic English product copy; no lorem ipsum.

## TOKENS
- light: `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--primary`, `--secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; required material tokens `--wood`, `--leather`, `--metal`, `--metal-dark`, `--stitch`, `--bevel-light`, `--bevel-dark`, `--grain-opacity` (4-8%); light surfaces use `#fefefe` or warm material tones (aged paper, brushed metal), never pure `#ffffff`; strict light-bg/dark-text contrast pairing.
- dark: "Dark room" skeuomorphism via `@media (prefers-color-scheme: dark)` and `.dark`: charcoal leather, gunmetal, dimmed `--bevel-light`, contrast-paired dark-bg/light-text tokens via CSS variables.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--shadow-realistic` (multi-layer: top inner highlight, bottom inner shadow, outer drop shadow 30-50% darker than surface); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal` (300-500ms); `--ease-standard` tactile curve (e.g. `cubic-bezier(0.25, 0.1, 0.25, 1)`); press feedback `transform: scale(0.97)` + inverted bevel on `:active`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-display` slab or serif with tactile character; `--font-base` sans (e.g. Inter).
- scale: Display slab/serif headings paired with `--font-base` body copy.
- icons: Google Material Symbols only; no inline SVGs, no local icon files.

## COMPONENT OVERRIDES
- btn: `.btn` styled as physical metal or leather object with 8-12 stop linear gradient (e.g. brushed steel `linear-gradient(180deg, #e8e8e8, #cfcfcf 20%, #f2f2f2 40%, #b8b8b8 60%, #d9d9d9 80%, #a8a8a8)`) or dashed inset stitching; `:active` applies `scale(0.97)` + inverted bevel shadow; `.btn-danger` for downgrade/cancel actions.
- card: `.card` styled as brushed-metal, wood-grain, or stitched-leather (`border: dashed` inset ring) panels with `--shadow-realistic` and CSS grain overlay; hover lifts `translateY(-2px)` with shadow shift.
- other: CSS-only noise/grain texture via repeating gradients or data-URI overlay at `--grain-opacity` (4-8%); paired light/dark inset bevels for 3D depth.

## SECTIONS
- header: Omitted in required section order (theme toggle lives in footer).
- hero: Headline, subcopy, primary metal/leather `.btn` CTA, and 3D-perspective supporting visual element with bevel depth.
- features: Exactly 3 `.card` items styled as brushed-metal or wood panels with `translateY(-2px)` hover lift and shadow shift.
- how_it_works: 3 numbered steps connected by a stitched-leather or engraved-metal divider line; each step uses a Material Symbol.
- testimonials: Quote cards styled as aged paper or leather notes with realistic drop shadows (30-50% darker than surface).
- pricing: 3 tiers; middle tier visually elevated and larger with a metallic "Most Popular" badge; `.btn` actions and `.btn-danger` where downgrade/cancel exists.
- faq: Semantic `<details>`/`<summary>` or ARIA accordion with full keyboard operability.
- cta: Full-width leather or wood panel with headline and skeuomorphic CTA button.
- footer: Secondary links (About, Contact, Privacy, Terms), visible theme toggle (`aria-pressed`, `aria-label`), copyright.

## DO / DONT
- do: Use 8-12 stop gradients for metallic surfaces; pair top light and bottom dark inset shadows for bevels; keep shadows 30-50% darker than surface color; use `#fefefe` or warm material off-whites in light mode.
- dont: Never use pure `#ffffff` light backgrounds; never ship flat, textureless surfaces; never use external grain/texture image files, inline SVGs, or local icon files.
