# THEME: Ukiyo-e Woodblock Revival
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage (Edo Period); Historical, Dramatic, Bold; aged washi paper grounds, 3px solid sumi-ink outlines, hard offset zero-blur shadows, sharp comic-strip paneling, high-contrast pigment color blocking, pure-CSS paper grain & seigaiha/Great Wave motifs
- brand: "The Floating World Atelier" (museum-grade ukiyo-e reproductions, interactive woodblock print archive, live masterclasses w/ practicing Japanese printmakers); all English copy, plausible attributions (curator, collector, student)

## TOKENS
- light: "Daylight Washi" (default); pigments: `--pigment-vermilion:#E85D35`, `--pigment-indigo:#2A4056`, `--pigment-prussian:#003153`, `--pigment-ochre:#CC7722`; theme: `--primary:#E85D35`, `--secondary:#2A4056` (lines/hard shadows), `--bg-primary:#F0E3CE` (aged washi), `--bg-secondary:#fefefe` (never `#ffffff`), `--text-primary:#0D0D15` (sumi ink), `--text-secondary:#2A4056`, `--text-success:#2F6B4F` (pine green), `--text-error:#A61B1B` (crimson lake), `--border-default:#0D0D15`, `--border-success:#2F6B4F`, `--border-error:#A61B1B`, `--text-on-light:#0D0D15` (washi/ochre/vermilion), `--text-on-dark:#F0E3CE` (prussian/indigo/night)
- dark: mandatory "Night Print" (`.dark` + `prefers-color-scheme: dark`, key `ukiyo-theme`); `--bg-primary:#0D1B26`; `--bg-secondary:#003153`; `--text-primary:#F0E3CE`; `--text-secondary:#C9B99A`; `--text-success:#9CC5A9`; `--text-error:#FF9C8B`; `--border-default:#F0E3CE`; `--border-success:#9CC5A9`; `--border-error:#FF9C8B`; `--secondary:#CC7722` (ochre replaces indigo for lines/shadows)
- shape: `--border-width:3px`; `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:4px`; `--shadow-sm:3px 3px 0 var(--secondary)`; `--shadow-md:5px 5px 0 var(--secondary)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; hover `translate(-2px,-2px)` w/ `7px 7px 0` shadow; stamp-press active `scale(0.97)` + `2px 2px 0` shadow

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Cinzel', serif` (400, 700, 900: `h1`-`h4`, uppercase buttons); `--font-base:'Shippori Mincho', serif` (400, 500, 700: body)
- scale: Hero `h1` Cinzel 900 `clamp(2.5rem, 6vw, 4.5rem)`; Cinzel uppercase button labels w/ letter-spacing
- icons: Google Material Symbols (`material-symbols-rounded`): `brush`, `auto_stories`, `school`, `format_quote`, `star`, `check`, `expand_more`, `dark_mode`, `light_mode`, `menu`, `close`

## COMPONENT OVERRIDES
- btn: 3px solid `--border-default`, `--radius-md`, `--shadow-sm`, Cinzel uppercase; `.btn-primary` vermilion ground w/ sumi-ink label in BOTH themes; `.btn-secondary` paper ground + ink label; `.btn-ghost` transparent + ink border; `.btn-danger` crimson lake; hover `translate(-2px,-2px)` + `7px 7px 0` shadow; active `scale(0.97)` + `2px 2px 0` shadow
- card: `--bg-secondary`, 3px border, `--radius-lg`, `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md`, `:focus-within` border `var(--primary)`
- other: pure-CSS aged washi grain (`repeating-linear-gradient` mottling on `::before`), seigaiha wave bands & Great Wave flourishes (`repeating-radial-gradient` / borders); edition details modal styled as woodblock frame (3px border, hard shadow, `--bg-secondary`); Tailwind CDN `<script src>` allowed for layout utilities only (no inline `tailwind.config`)

## SECTIONS
- header: sticky; Cinzel wordmark ("The Floating World Atelier"), nav links (Features, Process, Testimonials, Pricing, FAQ), theme toggle, `.btn-primary` "Start Your Journey", mobile `menu` panel
- hero: washi ground w/ CSS seigaiha wave bottom band, radial-gradient Great Wave flourish, paper-grain overlay; eyebrow ("Edo Period · Revived for the Modern Eye"), Cinzel 900 `h1`, high-contrast Prussian color block w/ cream text framing part of headline, dual CTAs (`.btn-primary` "Explore the Archive", `.btn-secondary` "Watch the Craft" -> How It Works)
- features: heading w/ vermilion rule; 3 `.card` panels: Museum-Grade Reproductions (`brush`), An Interactive Archive (`auto_stories`), Masterclasses with Living Masters (`school`)
- how_it_works: Indigo color-blocked section (`--text-on-dark`), 3 comic-strip panels (`01`/`02`/`03`) joined by dashed sumi connector (hidden mobile): "Choose Your Print", "Carved by Master Hands", "Inked, Pressed & Delivered"
- testimonials: 3 `.card` quote panels on washi ground w/ `format_quote`, `star` ratings, name/role/city attributions
- pricing: Monthly/Yearly segmented toggle (`aria-pressed`, `aria-live` price update); Apprentice, Artisan ("Most Popular": vermilion badge, `--shadow-md`, slight scale-up), Master Atelier; `check` lists, CTA + "See everything included" modal trigger
- faq: 5-6 Q&As (paper/ink authenticity, shipping, licensing, cancellations, gifting), single-item-open accordion w/ rotating `expand_more`
- cta: full-bleed Prussian block, cream Cinzel headline, newsletter `.input-group` + `.btn-primary`
- footer: Sumi-ink ground (light) / Prussian ground (dark) w/ cream text; 4 columns (Explore, Learn, Support, Legal), Material Symbol social links, back-to-top, JS-injected copyright year

## DO / DONT
- do: enforce zero-blur hard shadows & sharp woodblock corners; pair `--text-on-light` w/ washi/ochre/vermilion and `--text-on-dark` w/ prussian/indigo/night; build all waves, grain, and seals in pure CSS
- dont: never use soft/blurred drop shadows; never put cream text on ochre or ink text on prussian; never use external image assets, inline SVGs, local icon files, or inline `tailwind.config`; never use `#ffffff` (use `#fefefe`)
