# THEME: Cordel Digital
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; translates Brazilian cordel literature (woodcut/xylography folk booklets "folheto" of the northeastern sertão) into digital form; narrative, illustrated, cultural, poetic, handcrafted, traditional; CSS-only aged paper textures, cordel string frames, woodcut illustrations
- brand: "Cordel Digital", cultural storytelling & cordel booklet platform; all copy in English with warm poetic storyteller voice (natural Brazilian terms allowed: "cordel", "sertão", "folheto", "repente", "xylography"); short rhymed taglines encouraged

## TOKENS
- light: "Pergaminho"; `--primary: #8B4513` (rustic brown; structure, buttons, borders); `--secondary: #8B0000` (blood red; emphasis, danger); `--bg-primary: #F5DEB3` (parchment yellow); `--bg-secondary: #FEFEFE` (near-white booklet page, never `#ffffff`); `--text-primary: #000000`; `--text-secondary: #5C4024` (deep sepia); `--text-success: #556B2F` (caatinga green); `--text-error: #8B0000`; `--border-default: #8B4513`; `--border-error: #8B0000`; `--border-success: #556B2F`; restrained accent inks (illustrations, badges, step numerals only): `--accent-sertao: #4682B4`, `--accent-caatinga: #556B2F`, `--accent-crepusculo: #CD853F`
- dark: "Noite no Sertão" (Sertão Night) via `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-primary: #1A120B` (deep ink-brown night); `--bg-secondary: #2B1F13` (aged leather); `--text-primary: #F5DEB3` (parchment); `--text-secondary: #D8B98C` (faded parchment); `--primary: #CD853F` (twilight orange paired with `#1A120B` text); `--border-default: #A0714A`; `--text-error: #E0796B`; `--text-success: #A8BC7A`; brighten accent inks for AA contrast
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px` (angular handcrafted corners); `--shadow-sm: 0 1px 3px rgba(59,35,16,0.2)`, `--shadow-md: 0 4px 12px rgba(59,35,16,0.25)`, `--shadow-paper: inset 0 0 20px rgba(139,69,19,0.2)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; container ~72rem, `overflow-x: clip` on `body`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; reduced motion disables shimmer, transforms, parallax (opacity-only fades)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Playfair Display', serif` (400/700/900 + italic, display headings); `--font-base: 'Merriweather', serif` (300/400/700 + italic, body); `--font-accent: 'Special Elite', monospace` (kickers, labels, badges, accents)
- scale: narrative body paragraphs `text-align: justify` with `line-height: 1.8` (headings, buttons, labels exempt)
- icons: Google Material Symbols (Rounded) rendered in `--primary` ink with subtle double `text-shadow` for woodcut-printed look; divider glyphs (`auto_stories`, `wb_sunny`, `local_florist`), `expand_more`, `check`

## COMPONENT OVERRIDES
- btn: 2px solid `var(--border-default)`, Special Elite or bold Merriweather label; `.btn--primary`, `.btn--secondary`, `.btn--danger` (blood red, distinct in both themes); hover brightness/shadow shift
- card: `.card` & `.pricing-card`; `--bg-secondary` surface, `border: 2-3px solid var(--border-default)`, `--shadow-paper` inset depth, decorative corner accents via pseudo-elements; hover `translateY(-2px)` + `--shadow-md`; `.card--skeleton` & empty state defined
- other: Tailwind CSS Play CDN permitted for structural layout utilities only (`flex`, `gap`, `padding`, responsive prefixes) while all tokens/components/theming live in `style.css`; CSS-only aged paper backgrounds (layered `radial-gradient` mottling, subtle `repeating-linear-gradient` paper fiber, `--shadow-paper`); cordel-pattern borders (`border-image` or pseudo-element `repeating-linear-gradient` string/dash motifs + 2-3px `#8B4513` double-line frames); xylographic section dividers (repeating-gradient horizontal rule + centered rotated diamond frame w/ Material Symbol); no modal

## SECTIONS
- header: sticky; Playfair Display wordmark "Cordel Digital", anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, accessible wrapping or collapsible mobile nav
- hero: "The Booklet Cover" inside decorative double frame; Special Elite kicker ("Vol. 1 - Digital Edition"), large Playfair Display headline, italic Merriweather verse tagline, `.btn--primary` "Start Your Story" + `.btn--secondary` "Read the Tale", CSS woodcut sertão illustration (hatched sun w/ rays, layered hill silhouettes, cactus/bird shapes via layered gradients, `clip-path`, `repeating-linear-gradient` hatching; `aria-hidden="true"`), cover-details row (edition note + traditional cordel price nod)
- features: 3 `.card`s in flex row (col mobile); engraved Material Symbol, Playfair Display title, justified Merriweather body (digital folheto publisher, woodcut illustration studio, living cordel archive)
- how_it_works: 3 narrative "chapters" styled like poem stanzas (numerals in framed diamonds using accent inks) connected by xylographic dividers: write verses, cut woodblocks, hang booklet on the digital string (market-stall cordel metaphor)
- testimonials: 3 verse-style quote cards; oversized decorative quotation pseudo-elements, italic Merriweather short-verse quotes, Brazilian names & roles (poet, illustrator, teacher)
- pricing: 3 `.pricing-card`s: "Wanderer" (free archive), "Poet" (featured middle tier w/ ribbon badge "Most Sung", visually elevated), "Master of Cordel" (workshops, print-ready exports); Material Symbol `check` feature lists
- faq: 5-6 item accordion (`expand_more` rotates 180deg) covering cordel definition, Portuguese requirement, licensing, printing/export, cancellation
- cta: full-width framed parchment panel; verse headline "Hang your story on the string", supporting line, email `.input-group` + `.btn` loading/success/error w/ `aria-live`
- footer: secondary links (About, Cordel Archive, Workshops, Cultural Notes, Contact, Privacy, Terms) in flex cols, small xylographic motif divider, copyright line

## DO / DONT
- do: craft all aged paper textures, frames, dividers, and woodcut sertão scenes purely in CSS; ensure `scroll-margin-top` compensates for sticky header
- dont: never use image files, local icons, or SVGs; never use `#ffffff` (map Branco to `#fefefe`); never use accent inks (`#4682B4`, `#556B2F`, `#CD853F`) as large fills; never add a modal; never use `overflow-x: hidden` on `body` (use `clip`)
