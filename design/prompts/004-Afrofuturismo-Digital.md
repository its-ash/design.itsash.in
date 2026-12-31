# THEME: Afrofuturismo Digital
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Afrofuturism; ancestral-tech, cosmic + tribal, bold, cultural, futuristic; radial symmetry, holographic masks, metallic gold accents, cosmic star fields, Kente-inspired geometric bands
- brand: fictional ancestral-tech/cosmic product (e.g., "Ancestra"); English copy; zero lorem ipsum

## TOKENS
- light: warm `#C2B280`-tinted sand/amber backgrounds (`#fefefe` where near-white needed, never `#ffffff`) paired with obsidian-black text; `--primary: #6A0DAD` (Royal Purple); `--secondary: #014D4E` (Deep Teal); `--border-default: #E6A817` (Sahara Gold); `--accent-gold: #E6A817`; `--accent-amber: #FFBF00`; `--accent-terracotta: #C1440E`; `--accent-violet: #8F00FF`; `--accent-sand: #C2B280`; `--obsidian: #0D0D0D`; semantic `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: hero aesthetic (obsidian + gold glow, both modes fully defined); `--bg-primary: #0D0D0D` (Obsidian); `--bg-secondary`: deep purple-teal tone; `--text-primary: #FFBF00` (Warm Amber); `--text-secondary: #C2B280`
- shape: `--radius-sm/md/lg`; `--shadow-sm/md`; `--glow: 0 0 20px rgba(106,13,173,0.5)`; `--text-glow: 0 0 8px rgba(230,168,23,0.4)`; `border: 2px solid #E6A817`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `@keyframes rhythm-pulse` (`1.5s ease-in-out infinite` scale/opacity pulse on glowing orbs, CTA halo rings, icon badges); slow star-field drift `@keyframes`; slow hue-rotate on holographic card sheen; disable star drift, rhythm-pulse, sheen under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Josefin Sans', sans-serif` via Google Fonts `<link>` (weight 700 display headings, 400 body); Tailwind CSS utilities or custom CSS `@layer`/`@apply` mapped to variables (`.btn`, `.btn-primary`, `.btn-gold`, `.card`, `.section`, `.container`)
- scale: hero headline and key CTAs accented with `--text-glow`
- icons: Google Material Symbols only (`auto_awesome`, `check`, `expand_more`, social icons)

## COMPONENT OVERRIDES
- btn: `.btn-primary`, `.btn-gold`; `--glow` / halo `rhythm-pulse` on primary CTAs; focus rings in `--accent-gold`
- card: `.card` with hover `translateY(-2px)` + shadow shift, `:focus-within` gold border highlight, optional subtle holographic sheen gradient overlay pseudo-element with slow hue-rotate
- other: CSS-only Kente grid via repeating gold/purple/teal gradients + `background-blend-mode: soft-light`; concentric circles, triangles, diamond motifs via CSS borders/`clip-path` pseudo-elements; `script.js` handles ONLY theme toggle + `localStorage` and FAQ accordion enhancement if needed (no form validation JS)

## SECTIONS
- header: Material Symbol `auto_awesome` + wordmark, nav links, dark-mode toggle (`aria-pressed`, `aria-label="Toggle dark mode"`), CTA button
- hero: full-viewport layered CSS radial-gradient cosmic star field with slow drift, `--text-glow` headline, subheadline, `.btn-gold` primary + `.btn` outline secondary, pulsing radial ornament
- features: 3 `.card` grid; Material Symbol icon badge (`rhythm-pulse` on hover), title, description
- how_it_works: 3 numbered vertical/horizontal flex steps with connecting gold line, diamond markers, icons
- testimonials: 3 quote cards with initial-letter avatar in gold-ringed circle, quote, name/role
- pricing: 3 tiers; middle tier highlighted (gold border, `--glow`, "Most Popular" badge), price, `check` icon feature list, CTA button
- faq: native `<details>`/`<summary>` accordion with gold focus rings and rotating `expand_more` indicator
- cta: full-width obsidian/purple band with star-field texture, glowing headline, `.btn-gold` CTA
- footer: brand, secondary link columns, Material Symbols social links, copyright, back-to-top link

## DO / DONT
- do: build all star fields, Kente patterns, and radial symmetry purely with CSS gradients/`clip-path`; stack hero, cards, pricing, steps vertically under 768px
- dont: use `#ffffff` on light surfaces (use `#fefefe` / sand tints); use inline SVGs, external image files, or form validation logic
