# THEME: Y2K Aesthetic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2000s retro-futurism; nostalgic, shiny, futuristic, playful, bubblegum, iridescent, glossy, tech-optimistic
- brand: original English tech-optimistic copy (e.g. "Plug into tomorrow", "The future, remixed"); CSS gradients and Material Symbols only

## TOKENS
- light: `--primary: #FF69B4` (Hot Pink); `--secondary: #00FFFF` (Cyan); `--accent-purple: #9400D3`; `--chrome-silver: #C0C0C0`; `--bg-primary`/`--bg-secondary`: soft bubblegum or icy tint (pale pink or icy lavender, never pure `#ffffff`; `#fefefe` only where near-white required); text: deep purple / near-black; `--gradient-bubblegum: linear-gradient(135deg, #FF69B4, #00FFFF)`; `--gradient-chrome`: multi-stop metallic silver (bright -> mid -> dark -> bright); `--glow-pink`, `--glow-cyan`, `--text-glow`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: deep space purple / near-black `--bg-primary`/`--bg-secondary` with light text; intensified `--glow-pink`, `--glow-cyan`, `--text-glow`; dual support via `@media (prefers-color-scheme: dark)` and `html.dark` (`localStorage` key `y2k-theme`)
- shape: bubble circles `border-radius: 50%` with glossy radial-gradient highlights; `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS-only glow-pulse, floating-bubble, `.card--skeleton` shimmer, and iridescent sheen sweep animations (all disabled under `prefers-reduced-motion: reduce`)

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `Orbitron` or `Audiowide`; `--font-base`: `Inter` or `Roboto` (Google Fonts)
- scale: oversized chrome-metallic hero headline with neon `text-shadow` glow; fluid responsive sizing
- icons: Google Material Symbols (Rounded) exclusively (`auto_awesome`, `star`, sun/moon toggle, check, plus/minus, social icons); sparkle decorations via Material Symbols + CSS `::before`/`::after`

## COMPONENT OVERRIDES
- btn: `.btn--primary` glossy pink/bubblegum gradient with `::before` top highlight overlay; `.btn--secondary` chrome outline / metallic; `.btn--danger` distinct in both themes; hover shifts brightness/shadow + intensified neon glow; cyan focus ring; active `scale(0.97)`; `.is-loading` CSS spinner or animated Material icon
- card: `--bg-secondary`, chrome/silver border, `--shadow-sm`; hover `--shadow-md`, `translateY(-2px)`, iridescent sheen sweep via gradient overlay transition; `.card--skeleton` CSS shimmer
- other: Tailwind Play CDN for layout/spacing/breakpoints only (no inline Tailwind config script) + custom BEM classes in `style.css`; `.faq__item` native `<details>`/`<summary>` chrome-bordered rows with rotating plus/minus icon and CSS-only open/close transition; `.input-group` cyan focus ring, valid check icon + success border, invalid error icon + red text + error border (`aria-live="polite"`); optional flex modal with Material close icon

## SECTIONS
- header: sticky; neon-glow logo; anchor nav to all sections; theme toggle (`aria-pressed`, `aria-label="Toggle dark mode"`)
- hero: full-viewport bubblegum gradient bg; oversized chrome-metallic headline with neon `text-shadow` + `filter: drop-shadow()` pink/cyan glows; subheadline; dual glossy CTAs (primary + secondary anchor); floating CSS bubbles (`.hero__bubble`); sparkle Material icons + pseudo-elements
- features: 3 chrome-bordered cards with iridescent hover sheen; Material Symbol inside gradient bubble badge + title + description
- how_it_works: 3 steps with numbered chrome bubble badges (`01`, `02`, `03`), icon, title, description; connected by gradient line on desktop, stacked on mobile
- testimonials: 3 cards; quote, CSS gradient circle avatar with initials (no images), 5-star Material Symbol rating, name, role
- pricing: 3 tiers; middle tier featured (`.card--featured`) with chrome frame, "Most Popular" badge, elevated shadow; name, price, feature list with check icons, glossy CTA
- faq: 5-6 native `<details>`/`<summary>` chrome-bordered rows; rotating plus/minus icon; smooth CSS animation
- cta: full-width bubblegum gradient band; glowing headline; email capture form (label + input + glossy submit) with validation and `aria-live` feedback
- footer: deep-toned chrome band; secondary link columns (`Product`, `Company`, `Support`); Material Symbol social icons; copyright line

## DO / DONT
- do: build all Y2K effects (bubblegum/chrome gradients, `::before` gloss, neon glows, gradient avatars) in pure CSS; pair soft pastel light backgrounds with deep purple/near-black text and dark space purple with light text
- dont: use pure `#ffffff` as light background, inline SVGs (stars, sparkles, social icons, toggle), external images, inline Tailwind config `<script>`, or Tailwind color utilities mixed with BEM
