# THEME: Sober Investigative Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial; 2026+ "Critical Information" era; serious, informative, authoritative, trustworthy, clean, structured, deep; classic newspaper columns, B&W/sepia photography, data infographics, hairline rules, distraction-free transitions; Day Edition (light default) & Night Edition (dark).
- brand: investigative journalism platform in authoritative English editorial voice; zero lorem ipsum (`picsum.photos` allowed for unspecified photo URLs with mandatory grayscale/sepia CSS filter).

## TOKENS
- light: Day Edition (default): `--primary: #2C3E50` (dark grey); `--secondary: #001F3F` (navy); `--accent: #8B0000` (deep red: kickers, emphasis, danger); `--ochre: #CC7722` (infographic & `.text-highlight-subtle` fill, large/graphic only); `--olive: #6B8E23` (success icons/borders; `#5A731C` for small success text AA); `--bg-primary: #FEFEFE` (overrides source `#FFFFFF`); `--bg-secondary: #F5F3EE` (aged-paper grey); `--bg-muted: #E0E0E0` (infographic tracks, dividers); `--text-primary: #2C3E50`; `--text-secondary: #5D6D7E`; `--text-success: #6B8E23`; `--text-error: #8B0000`; `--border-default: #C0C0C0`; `--border-success: #6B8E23`; `--border-error: #8B0000`. `#000000` reserved strictly for hero display headline and masthead wordmark.
- dark: Night Edition (overrides source "not required" -> mandatory via `@media (prefers-color-scheme: dark)` + `.dark`, `localStorage`, toggle labels "Switch to Night Edition" / "Switch to Day Edition"): `--bg-primary: #10161D`; `--bg-secondary: #1A222C`; `--bg-muted: #26303C`; `--text-primary: #E9E6E0`; `--text-secondary: #A8B2BC`; `--border-default: #3A4654`; lightened accents: red -> `#E08579`, olive -> `#A9C16C`, ochre -> `#E39A55`; `.btn-primary` inverts to light paper fill with dark text; navy featured pricing card keeps light text.
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (crisp edges, sparingly); `--shadow-sm: 0 1px 3px rgba(28,37,48,.08)`; `--shadow-md: 0 6px 18px rgba(28,37,48,.14)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`.
- motion: `--transition-fast: .15s ease-in-out`; `--transition-normal: all .3s ease-in-out` (scope `all` to concrete animated properties where possible); `--ease-standard: ease-in-out`; quick subtle fades only (no parallax, no scroll-jacking); `prefers-reduced-motion` disables sweeps, count-ups, and transforms.

## TYPOGRAPHY & ICONS
- fonts: `--font-heading: 'Merriweather', Georgia, serif` (400/700/900 + italic, tight leading 1.1-1.2); `--font-base: 'Source Sans 3', 'Helvetica Neue', sans-serif` (400/600/700, body `line-height: 1.8`).
- scale: fluid `clamp()` headlines; `.report-column` uses `column-count: 2` >=768px, `column-gap: 2.5rem`, `column-rule: 1px solid var(--border-default)` (1 col mobile); BEM + 3 required utilities (`.report-column`, `.infographic-element`, `.text-highlight-subtle`).
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `progress`, editorial/check/chevron glyphs).

## COMPONENT OVERRIDES
- btn: `.btn` Source Sans 3 weight 600; `:focus-visible` `outline: 2px solid var(--secondary); outline-offset: 2px`; active `scale(0.97)`; `.btn-primary` (dark grey fill, light text; inverts in Night Edition); `.btn-secondary` (outlined, transparent); `.btn-accent` / `.btn-danger` (`#8B0000` fill, reserved for Final CTA & destructive actions); `.btn-ghost`.
- card: `.card` on `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border `--secondary`.
- other: `.report-column` (2-col newspaper text >=768px); `.infographic-element` (pure HTML+CSS flex stat bars, hairline rules, counters on `--bg-muted` tracks with visible caption or `aria-label`); `.text-highlight-subtle` (low-opacity `--ochre` sweep or animated underline on hover/focus + `font-weight: 700`); CSS photo filter `filter: grayscale(1) sepia(.15) contrast(1.05)` (hover eases filter slightly); section kickers in small-caps letter-spaced sans `--accent`; section dividers `border-bottom: 1px solid var(--border-default)`.

## SECTIONS
- header: sticky masthead, `--bg-primary`, `border-bottom: 1px solid var(--border-default)`, `--z-dropdown`; Merriweather 900 wordmark + tagline; links (Features, Method, Testimonials, Pricing, FAQ); Night/Day Edition toggle; skip link.
- hero: kicker, `#000000` Merriweather `clamp()` h1, dek, byline rule ("By the Newsroom · date") over hairline border; `.btn-primary` "Read the Latest Investigation" + deep-red underlined link "Our Methodology"; `.report-column` lead excerpt with drop cap + sepia hero photo; 3 `.infographic-element` stat blocks (e.g., "140+ investigations published", "100% reader-funded", "32 documents per report", optional JS count-up).
- features: kicker + title; 3 `.card`s (Deep-Dive Investigations, Data & Infographics, Independent Analysis) with Material Symbol in bordered square, Merriweather title, sans body, thin top rule in `--secondary`.
- how_it_works: steps `01`/`02`/`03` in large Merriweather numerals connected by `.infographic-element` timeline rule (vertical mobile), numeral + icon + title + description.
- testimonials: 3 editorial pull-quotes: Merriweather quote with `.text-highlight-subtle` on key phrases, small-caps attribution (name, role, outlet), thin `--accent` left border, circular sepia avatar.
- pricing: 3 `.card` tiers: Reader (free), Subscriber (featured: `--secondary` navy fill, light text, `--shadow-md`, ochre "Most Read" badge, inverted light `.btn`), Institution (contact); Material check lists, Merriweather prices.
- faq: 5-6 items (`<details>/<summary>` or ARIA accordion), Merriweather questions, sans answers, hairline separators, 180deg rotating chevron.
- cta: full-width `--primary` band with light text (Night Edition: `--bg-secondary` + hairline border), serif headline, supporting line, email `.input-group` + `.btn-accent` "Subscribe", inline olive check + confirmation on submit.
- footer: `--bg-secondary`, `border-top: 1px solid var(--border-default)`, wordmark + 1-line mission, secondary links (About, Ethics & Standards, Methodology, Corrections Policy, Contact, Privacy, Terms), bottom bar "Copyright 2026 {Publication} · Reader-funded · Independently verified."

## DO / DONT
- do: enforce grayscale/sepia CSS filter on all photography; pair `.text-highlight-subtle` with `font-weight: 700` so emphasis is never color-only; use `#5A731C` for small success text in Day Edition; retain `.report-column`, `.infographic-element`, `.text-highlight-subtle` alongside BEM.
- dont: use `#FFFFFF` (`#FEFEFE` only); use `#000000` outside hero h1 and masthead wordmark; use `--ochre` `#CC7722` for small body text; add parallax or scroll-jacking.
