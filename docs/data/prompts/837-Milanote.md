# THEME: Milanote
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: creative editorial moodboard workspace; deep slate framing crisp white floating board surfaces and studio orange conversion accents
- brand: invent fictional brand, product, and English copy; never use "Milanote", its logo, trademarks, or product names; no lorem-ipsum-only where real copy supplied

## TOKENS
- light: `--color-slate-canvas`: `#303b4b`; `--color-charcoal-ink`: `#28323f`; `--color-paper-white`: `#ffffff` (cards, panels, board frames; use `#fefefe` for near-white light canvas); `--color-gallery-gray`: `#ebedee` (board canvas/divider surface only, never text); `--color-body-slate`: `#5d6673`; `--color-mist-gray`: `#a2a7af`; `--color-silver-gray`: `#bbbec3`; `--color-ash-gray`: `#8d929a`; `--color-steel-gray`: `#767c86`; `--color-studio-orange`: `#f4511c`; `--color-mid-slate`: `#46505f`; outlined input text/outline `#323b4a`
- dark: `common.md` dark tokens under `@media (prefers-color-scheme: dark)` and `.dark` with contrast pairing enforced
- shape: `--spacing-4`..`--spacing-48` (`4,6,8,10,12,14,16,19,20,22,24,29,32,40,48px`), `--spacing-155`: `155px`; section gap `155px`, card padding `32px`, element gap `10px`; radii: cards `10.26px`, links `24px` (muted text link `2.5px`), pills `999px`, inputs `4px`, buttons `6px`, elevated cards `16px`; shadows: `--shadow-md` `rgba(0,0,0,0.1) 0 5px 10px`, `--shadow-subtle` `rgb(187,190,195) 0 0 0 1px inset`, `--shadow-xl` `rgba(0,0,0,0.16) 0 16px 56px 4px, rgba(0,0,0,0.08) 0 2px 10px`, `--shadow-xl-2` `rgba(27,37,54,0.08) 0 12px 28px, rgba(27,37,54,0.03) 0 8px 8px -2px, rgba(27,37,54,0.04) 0 3px 3px -1.5px`, `--shadow-subtle-2` `rgb(118,124,134) 0 0 0 1px inset`
- motion: inherit `common.md` (`--transition-fast`, `--transition-normal`, `--ease-standard`)

## TYPOGRAPHY & ICONS
- fonts: `--font-tiempos` `'Libre Baskerville'` (600,700); `--font-inter` `'Inter'` (400,500,700); `--font-source-sans` `'Source Sans 3'` (400); `--font-system-ui` `Arial`
- scale: `--text-utility` system-ui 400 `12px/1.67`; `--text-provider-button` system-ui 500 `14px/1.43`; `--text-input` Inter 500 `14px/1.43`; `--text-body` Inter 400 `16px/1.5`; `--text-nav-button` Inter 700 `16px/1.33`; `--text-card-heading` Tiempos 700 `20px/1.33`; features lead Inter 400 `24px`; `--text-hero-lead` Inter 400 `28px/1.25`; `--text-section-heading` Tiempos 700 `40px/1.33`; `--text-hero-display` Tiempos 600 `64px/1.33` (`0px` tracking)
- icons: Google Material Symbols; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Orange Sign-up (`#f4511c` fill, `#ffffff` `16px/700` Inter, `6px` radius, `10px 16px` padding); Slate Login (`#46505f` fill, same text/padding); White Provider (`#ffffff`, `#5d6673` `14px/600` system-ui, `4px` radius, `10px 14px` padding, `1px` inset `#bbbec3` outline); Muted text link (transparent, `#a2a7af` text, `2.5px` radius, `0` padding; legal links `#8d929a`)
- card: Creative Discipline Card (`#ffffff`, `10.26px` radius, `0` internal padding, product-board shadow, `#303b4b` Tiempos `20px/700` title, muted slate `#5d6673` copy); Product Board Showcase (`#ffffff`, `10.26px` radius, `--shadow-xl`, unpadded screenshot frame); Elevated Sign-up Panel (`#ffffff`, `16px` radius, `32px 40px` padding, `--shadow-xl-2`)
- other: Outlined Form Field (transparent bg, `#323b4a` text/outline, `4px` radius, `10px 14px` padding, `40px` left padding when icon-leading; darker variant `1px` inset `#767c86` outline)

## SECTIONS
- header: `#303b4b` Slate Top Navigation, `#ffffff` `16px/700` Inter labels, `10px 16px` utility control padding, theme toggle
- hero: `#303b4b` canvas; centered `#ffffff` Tiempos `64px/600` display (`0px` tracking), `#a2a7af` Inter `28px/400` supporting line, one `#f4511c` sign-up button; wide floating Product Board Showcase directly beneath
- features: white editorial band, centered `#303b4b` Tiempos `40px/700` heading + `#5d6673` Inter `24px/400` lead, 3 Creative Discipline Cards
- how_it_works: white band, centered heading stack, 3 numbered steps with Material icons
- testimonials: white band with quote cards
- pricing: 3 tiers, white band, card-based
- faq: accordion on white band
- cta: `#303b4b` band with centered heading + `#f4511c` sign-up button
- footer: `#303b4b` band with muted secondary links (`#a2a7af`) and legal links (`#8d929a`)

## DO / DONT
- do: separate major sections by `155px`; keep `10px` default local control gap; use `#ebedee` as board canvas/divider surface; stop and ask user before silently inserting new HTML for style changes or writing JS for form validation, modals, or utility helpers
- dont: no gradients or neon accents; never use `#ebedee` as text color; never use `#ffffff` as page canvas (`#fefefe` for near-white, `#ffffff` for cards/panels/boards); no "Milanote" brand/logo/trademarks/product names
