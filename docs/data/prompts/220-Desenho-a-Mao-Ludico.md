# THEME: Playful Hand-Drawn (Desenho a Mao Ludico)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Artisanal Creativity (2026+); playful, organic, artistic children's illustrator blog; hand-drawn illustrations as main elements, handwritten-style typography, paper & chalk textures, irregular wobbly borders, scribble-animation hover micro-interactions, notebook page-turn section transitions, sky blue & grass green accents, warm storybook feel.
- brand: Children's illustrator blog; original English copy in a warm storybook voice; zero lorem ipsum; `#` permitted only for genuinely unspecified social URLs / contact email.

## TOKENS
- light: Sketchbook Paper (default): `--bg-primary: #FDFDFD` (Chalk White, never `#ffffff`); `--bg-secondary: #FFF8E1` (sun-warmed paper); `--primary: #87CEEB` (Sky Blue); `--secondary: #FFB6C1` (Pastel Pink); `--accent-green: #7CFC00` (Grass Green); `--accent-yellow: #FFD700` (Sun Yellow); `--accent-orange: #FFA07A` (Soft Orange); `--accent-brown: #D2B48C` (Light Brown); `--text-primary: #333333` (pencil); `--text-secondary: #5C5C5C` (darkened Pencil Gray; raw `#A9A9A9` fails AA text, borders/deco only); `--text-success: #2E7D32`; `--text-error: #C62828`; `--border-default: #A9A9A9` (`1px dashed`); `--border-success: #2E7D32`; `--border-error: #D32F2F`. Bright crayon accents (`#7CFC00`, `#FFD700`, `#FFA07A`) only as fills with dark text, highlighter strokes, or decorative borders.
- dark: Mandatory Chalkboard variant (source lists dark unsupported): `--bg-primary: #263238`; `--bg-secondary: #2F3D45`; `--text-primary: #FDFDFD` (chalk); `--text-secondary: #BFC9CF`; `--text-success: #7CFC00`; `--text-error: #FF8A80`; borders `#A9A9A9`; pastel accents carry over as bright accessible chalk strokes.
- shape: `--radius-sm: 6px`; `--radius-md: 14px`; `--radius-lg: 26px`; `--radius-doodle: 255px 15px 225px 15px / 15px 225px 15px 255px`; `--shadow-sm: 2px 3px 0 rgba(51,51,51,.08)`; `--shadow-md: 4px 6px 0 rgba(51,51,51,.14)` (flat offset marker shadows); `--spacing-gap: 1.25rem`; `--z-dropdown: 1000`, `--z-modal: 1050`, `--z-toast: 1100`.
- motion: `--transition-fast: 0.2s ease-in-out`; `--transition-normal: 0.5s ease-in-out`; `--ease-standard: ease-in-out`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Permanent Marker` (`--font-display: "Permanent Marker", cursive`, display/headings only, never long-form text), `Patrick Hand` (`--font-base: "Patrick Hand", cursive`, body copy, base size >= 18px for legibility).
- scale: Base body >= 18px; fluid sizing across breakpoints.
- icons: Material Symbols Rounded only for functional UI icons (`light_mode`/`dark_mode`, `expand_more`, `star`, `face`); exception: decorative hand-drawn illustration artwork (hero scene, doodles, treasure-map path, scribbles) may use inline SVG stroke paths.

## COMPONENT OVERRIDES
- btn: `--radius-doodle` corners, dashed or solid border, flat offset shadow; primary CTA uses Sun Yellow (`#FFD700`) or Sky Blue (`#87CEEB`) fill with `#333333` text; hover grows shadow + `rotate(-1deg)`; focus 3px dashed `--primary` outline with 3px offset; active `scale(0.97)`.
- card: `--bg-secondary`, `1px dashed var(--border-default)`, `--radius-doodle`, slight per-card rotation (+-1deg); hover `translateY(-2px)` + shadow shift + scribble underline on title; focus-within border shifts to `--primary`.
- other: Utility classes `.hand-drawn-illustration`, `.scribble-animation`, `.paper-texture`; `.paper-texture` uses pure-CSS layered repeating gradients + soft vignette (chalkboard grain in dark mode, zero external images); `.scribble-animation` uses `text-decoration: underline wavy` + `text-underline-offset` on links/titles and `stroke-dashoffset` draw-in transitions on SVG doodles; notebook `.page` sections with CSS repeating radial-gradient spiral-binding strip on left edge, torn-paper top edge, and IntersectionObserver subtle `rotateY(-3deg) -> 0` turn on entry; doodle-circle theme toggle; optional newsletter success modal (`--z-modal`).

## SECTIONS
- header: Sticky, `.paper-texture` bg, Permanent Marker logo wordmark, anchor links with scribble hover underlines, doodle-circle theme toggle, mobile burger menu (`--z-dropdown`).
- hero: `h1` + playful storybook subhead, primary CTA + secondary text link + trust line; large inline-SVG hand-drawn storybook scene drawing in on load via `stroke-dashoffset`; gently animated floating palette doodles (sun, cloud, stars); flex row on desktop -> column on mobile.
- features: 3 staggered-rotation cards; each with Material Symbol inside a doodle-circle badge (Sky Blue, Grass Green, Sun Yellow per card), title, one-sentence description, hover lift + scribble underline.
- how_it_works: 3 steps with oversized hand-drawn numerals inside doodle circles connected by a dashed treasure-map SVG dotted line on desktop (hidden or vertical on mobile); icon, short title, description.
- testimonials: 3 quote cards with oversized hand-drawn quotation marks, doodle SVG face or Material `face` avatars inside doodle circles (no photos), name + role (e.g., "Mum of two", "Year 2 teacher", "Children's librarian"), 5 `star` icons + visually-hidden "Rated 5 out of 5 stars" text.
- pricing: 3 tiers; middle `.pricing-card--featured` with thicker doodle border, slight scale/rotation, text ribbon "Most loved"; plan name, price, success check icons + text feature list, CTA button.
- faq: 5-6 questions in accessible accordion with `--bg-secondary` doodle-bordered panels and rotating `expand_more`.
- cta: Doodle-framed panel with sun-yellow highlighter sweep behind headline; newsletter `.input-group` + submit button -> `aria-live` "You're on the list!" + optional success modal.
- footer: `--bg-secondary` bg; grouped links (Explore / Stories / Help), Material Symbol social icons (`#` hrefs), copyright/small print, scribble hover underlines.

## DO / DONT
- do: Keep `--bg-primary` `#FDFDFD` (or `#263238` in dark); enforce >=18px Patrick Hand body size; use inline SVG solely for decorative hand-drawn illustrations/scribbles/map path; under `prefers-reduced-motion`, disable page turns/draw-ins/floats/spins and keep opacity fades only.
- dont: Never use `#A9A9A9` for body text or bright crayon accents (`#7CFC00`, `#FFD700`, `#FFA07A`) as light text on light backgrounds; never use `Permanent Marker` for long body text; never use photos for testimonial avatars; never use inline SVGs for functional UI icons.
