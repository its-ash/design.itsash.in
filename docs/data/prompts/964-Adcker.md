# THEME: Adcker
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Brutalist editorial poster on warm museum paper; monochromatic, extreme typographic scale contrast (`16/21px` vs `173/185px`), zero chromatic accents, sharp `0px` corners, flat zero elevation; all controls are underlined text links.
- brand: Invent fictional brand name, product, and English copy; never use "Adcker" or any real trademark.

## TOKENS
- light: `--color-ink-black:#191919` (`--text-primary`, `--text-secondary`, `--border-default`, `--border-error`, `--border-success`, all text/borders/links); `--color-bone-canvas:#efedea` (`--bg-primary`, page canvas/surfaces/nav); `--color-stone-veil:#e3e1de` (`--bg-secondary`, secondary surface variation). Inverted sections use `#191919` surface with `#efedea` text. Zero chromatic or semantic state colors.
- dark: Invert to `#191919` bg (`--bg-primary`) with `#efedea` text (`--text-primary`), maintaining `15.1:1` AAA contrast target.
- shape: base `4px`; spacing tokens `--spacing-4:4px`, `--spacing-8:8px`, `--spacing-20:20px`, `--spacing-24:24px`, `--spacing-32:32px`, `--spacing-112:112px`, `--spacing-200:200px`; max-width `1400px` centered; section gap `200px`; card pad `32px`; element gap `8px`; `--radius-sm/md/lg:0px` mandatory; `--shadow-sm/md:none` mandatory; `--z-dropdown:10`, `--z-modal:20`, `--z-toast:30`.
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:ease`; respect `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `Inter` (sub for nhm/psl/psr); weight `400` everywhere unless explicit `700` (hierarchy from scale, not weight).
- scale: `--text-caption:16px` (lh `1.2`, tracking `-0.8px`); `--text-body:21px` (lh `1.0`, tracking `-1.05px`); `--text-subheading:34px` (lh `1.0`, tracking `-0.51px`); `--text-heading:69px` (lh `1.0`, tracking `-1.035px`); `--text-display:173px` (lh `0.78`, tracking `-0.05em`/`-8.65px`); `--text-display-lg:185px` (lh `0.80`, tracking `-0.05em`/`-9.25px`).
- icons: Google Material Symbols/Icons via `<link>`; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: No filled or colored buttons; all CTAs are text links with underline affordance; `.btn-danger` or destructive actions distinguished by weight/scale emphasis only (monochromatic constraint).
- card: Flat case-study cards: `#efedea` bg, `32px` pad, no border or shadow, `69px` title, `16px` caption, flush `0px`-radius imagery.
- other: No colored numbered badges; no borders on testimonials or footer.

## SECTIONS
- header: Fixed borderless/transparent bar: fictional brand logo left (`16px` weight `700`), `"Menu"` right (`16px` weight `400`), `#191919` on `#efedea` + theme toggle.
- hero: Viewport-wide centered `185px` display headline (`400`, lh `0.80`, tracking `-9.25px`) with candid photograph embedded inline within text flow as punctuation, quiet `16px` metadata label nearby, `200px` bottom gap.
- features: 3 flat case-study cards (`#efedea`, `32px` pad, `69px` title, `16px` caption, flush `0px`-radius image), flex row desktop -> column mobile.
- how_it_works: 3 steps via typographic scale (`34px` subheadings, `21px` body, `200px` section gap), no colored badges.
- testimonials: Editorial quotes (`21px` body, `16px` attribution), no card containers or borders, whitespace-separated.
- pricing: 3 flat tiers (`#efedea`, `#e3e1de` for middle tier), `69px` title, `34px` price, `16px` features, underlined text-link CTAs.
- faq: Semantic `<details>`/`<summary>` accordion, `21px` questions, `16px` answers, underline on hover, no color change.
- cta: `173px` display headline + underlined text-link CTA.
- footer: Minimal `#e3e1de` or `#efedea` band, borderless, `16px` secondary links.

## DO / DONT
- do: Enforce strict `#191919`/`#efedea`/`#e3e1de` monochrome; keep `0px` corners and zero shadows/glows; restrict display to `173px`/`185px` and body to `16px`/`21px`; rely on scale for hierarchy (`400` default, `700` explicit only); preserve `200px` section gaps.
- dont: Never use display sizes between `70px` and `170px`; never use body sizes `<16px` or `>21px`; never add chromatic or semantic colors, filled buttons, rounded corners, or box shadows.
