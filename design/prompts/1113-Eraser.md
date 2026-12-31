# THEME: Eraser
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-default Obsidian canvas with brutalist 6px solid-offset shadows, ultra-tight condensed display headlines with 4-color pastel word highlights, 1px Bone borders, and bracketed monochrome trust strips
- brand: strictly fictional brand name, product, and English copy; NEVER use "Eraser", its logo, trademarks, or product names

## TOKENS
- dark: default theme via `.dark` and `@media (prefers-color-scheme:dark)`; `--color-obsidian:#181818` (`--bg-primary`); `--color-bone:#e3e3e3` (`--text-primary`, dominant 1px borders); `--color-ink-black:#080808` (offset shadow fill); `--color-slate:#2a2b2b`; `--color-charcoal:#4b4b4b`; `--color-graphite:#878787`; `--color-ash:#666666`; `--color-iris-glow:#9985ff` (AI panel border & accent); `--color-pale-lavender:#ddccff`; `--color-violet-deep:#363054` (brand card offset shadow); `--color-sky-pulse:#94dbff`; `--color-saffron-whisper:#d6ca6f`; `--color-rose-quartz:#ffa3c2`; map `--primary`, `--secondary`, `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- light: toggleable alternative using `#fefefe`-based canvas (`--color-pearl:#f6f6f6`, `--color-pure-white:#ffffff`) paired with dark text (`#181818`/`#080808`)
- shape: 4px base (`--spacing-4` to `--spacing-120`, `--spacing-gap`); radius `4px` buttons, `8px` medium, `16px` cards, `9999px` pills; hard solid-offset shadows ONLY (never blurred): `--shadow-subtle:6px 6px 0px 0px #080808`, `--shadow-subtle-2:6px 6px 0px 0px rgba(153,133,255,0.3)`, brand highlight shadow `6px 6px 0px 0px #363054`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind CSS or `@layer`/`@apply` mapped to tokens

## TYPOGRAPHY & ICONS
- fonts: `--font-national-2-condensed` -> `Bebas Neue` or `Oswald` (700, Google Fonts); `--font-inter` -> `Inter` (400/500/600/700, `-0.019em` tracking); `--font-jetbrains-mono` -> `JetBrains Mono` (400/600)
- scale: `--text-tiny:11px/1.23`; `--text-caption:14px/1.5`; `--text-body-sm:16px/1.5`; `--text-body:18px/1.35`; `--text-heading-sm:20px/1.25`; `--text-subheading:26px/1.15`; `--text-heading:48px/0.85`; `--text-heading-lg:72px/0.85`; `--text-display:90px/0.85` (display tracking `-0.005em` to `-0.007em`)
- icons: Google Material Symbols/Icons only; trailing `→` glyph on Primary CTA labels

## COMPONENT OVERRIDES
- btn: Primary `#ffffff` fill, `#181818` text, `4px` radius, `padding:14px 24px`, Inter 500 `14px` (`-0.019em`), label ends with `→`; Ghost transparent fill, 1px `#e3e3e3` border, `#e3e3e3` text, `4px` radius, `14px` v-pad
- card: Standard `#181818` fill (never lighter card fill; elevation solely via border + offset shadow), `16px` radius, 1px `#e3e3e3` border, `16px` pad, `6px 6px 0px 0px #080808` shadow; Brand Highlight Card uses `6px 6px 0px 0px #363054` shadow; AI panels use `#9985ff` borders
- other: trust logo strip framed by thin `#e3e3e3` border with `[ ]` corner brackets

## SECTIONS
- header: top announcement bar + minimal nav bar
- hero: centered multi-color `90px` display headline (`lh:0.85`, `ls:-0.007em`; word 1 `#9985ff`, word 2 `#94dbff`, word 3 `#d6ca6f`, word 4 `#ffa3c2`, rest `#e3e3e3`) over single CTA `→`; absolutely positioned floating `9999px` pill annotations around headline; near-full-width product screenshot placeholder below
- features: 3 standard cards with hover lift (`translateY(-2px)`)
- how_it_works: 3 numbered steps with Material icons
- testimonials: customer quotes + monochrome `#878787` trust logos (`48px` gap) framed by thin `#e3e3e3` border with `[ ]` corner brackets
- pricing: 3 tiers, 1 highlighted as Brand Card (`6px 6px 0 #363054`)
- faq: keyboard-accessible accordion
- cta: centered headline + Primary `→` button
- footer: multi-column secondary links

## DO / DONT
- do: use condensed grotesque 700 display (`lh:0.85`, `ls:-0.005em` to `-0.007em`) with multi-color word treatment on display sizes only; use hard 6px solid-offset shadows (`#080808` / `#363054`); pair `#e3e3e3` text/borders on `#181818` canvas; use `#9985ff` borders for AI panels; end primary CTA labels with `→`
- dont: never use blurred drop-shadows; never use lighter surface fills for cards; never add hues outside `#9985ff`, `#94dbff`, `#d6ca6f`, `#ffa3c2`; never use "Eraser" or its trademarks
