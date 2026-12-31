# THEME: Vernacular Acolhedor Brasileiro
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; "2026+ - Roots & Tradition"; authentic, rustic, inspiring, cozy, community-driven; Brazilian clay, ceramics, natural fibers, artisans; pure-CSS material textures, worn/aged patina hover, fabric-unfolding scroll reveals
- brand: vernacular Brazilian interior design blog & community; Portuguese proper noun permitted (e.g. "Raízes"), all user-facing copy strictly English

## TOKENS
- light: (default first-visit, `:root`) `--primary:#8B4513` (Earth Brown); `--secondary:#D2B48C` (Clay Beige); `--accent-cta:#CC5500` (Burnt Orange, darken to `#B44A00` for normal-size button text AA or use Earth Brown bg); `--accent-ochre:#CC7722`; `--accent-moss:#6B8E23`; `--accent-deep:#001F3F`; `--bg-primary:#FAF4E8` (warm cream, never `#FFFFFF`; `#FEFEFE` reserved for `--bg-elevated`); `--bg-secondary:#F2E7D3`; `--text-primary:#8B4513`; `--text-secondary:#6E4B26`; `--text-success:#4A7A16`; `--text-error:#B3261E`; `--border-default:#CC7722`; `--border-error`, `--border-success`; subtle dividers `#E0E0E0`
- dark: (`.dark` on `<html>` + `@media (prefers-color-scheme: dark)`) `--bg-primary:#1C120A`; `--bg-secondary:#2A1C10`; `--text-primary:#F2E3C9`; `--text-secondary:#C9AE8A`; `--primary:#D2B48C` (buttons invert to light bg + `#241505` text); `--accent-cta:#E8702E`; `--border-default:#6B4E2F`
- shape: `--radius-sm:6px`; `--radius-md:10px`; `--radius-lg:18px`; `--shadow-sm`, `--shadow-md` warm-tinted (e.g. `0 2px 8px rgba(59,35,20,0.12)`); `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:0.25s ease` (interactive controls); `--transition-normal:all 0.7s ease-in-out` (section/decoration reveals); `--ease-standard:ease-in-out`; `.fabric-unfold-transition` + `.is-visible` via IntersectionObserver (`transform-origin:top`, subtle `rotateX`/`scaleY` or `clip-path`, degrades to simple fade under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Dancing Script", cursive` (headings, section titles, badges, short accent labels only; never body text); `--font-base:"Lora", serif` (body)
- scale: fluid `clamp()` typography
- icons: Google Material Symbols (Rounded) for cards, steps, FAQ chevrons, quotes/stars, pricing checks, footer socials, theme toggle, hamburger, close

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--cta`, `.btn--secondary`, `.btn--danger` (`.btn-danger` defined/distinct in both themes), `.btn--loading`, `.is-disabled`, `.is-success`, `.is-error`; focus `box-shadow` ring via `--accent-ochre` + offset; hover on `.handmade-element` applies aged desaturation
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + worn/aged patina (`filter:saturate(0.85) brightness(1.03)`, border softens toward Clay Beige `#D2B48C`, optional `0.3deg` tilt); featured middle pricing tier Earth Brown bg + cream text (light) / inverted (dark) + Dancing Script "Most Loved" badge
- other: framework-free custom CSS (no Tailwind/Bootstrap) + BEM (`block__element--modifier`) + mandatory standalone classes `.clay-texture-bg` (pure-CSS layered radial/repeating gradients, woven border patterns), `.handmade-element`, `.fabric-unfold-transition`; photos use `https://picsum.photos/seed/<seed>/<w>/<h>.jpg` (e.g. `clay-kitchen`, `woven-livingroom`)

## SECTIONS
- header: sticky (compacts on scroll, `scroll-margin-top` on targets), Dancing Script wordmark ("Raízes"), anchor links, theme toggle, hamburger `<768px`
- hero: script headline ("Interiors Rooted in Brazilian Earth"), clay/fiber/artisan subhead, primary + secondary CTA, artisanal interior picsum photo, `.clay-texture-bg` panel, small trust row (reader/community stats)
- features: 3 cards ("Clay & Ceramics", "Natural Fibers & Wood", "Artisans & Community"); Material icon, Dancing Script title, 2-3 sentence body, text link
- how_it_works: 3 steps ("Read the Stories", "Learn the Techniques", "Share with the Community"); numbered markers, icons, connecting line (collapses mobile)
- testimonials: 3 quotes; reader name/role, picsum avatar, Material star ratings, quote icon
- pricing: 3 tiers: "Reader" (free), "Member" (monthly, featured middle tier), "Atelier Circle" (annual patron); check-icon lists; real anchor links if no modal is used
- faq: 5-6 items (content, membership, workshops, cancellation)
- cta: full-width `.clay-texture-bg` band, script headline, newsletter email form -> loading -> success
- footer: brand blurb, secondary link columns (Journal, House Tours, Workshops, About, Contact, Privacy, Terms), Material social icons, copyright

## DO / DONT
- do: craft clay/ceramic/fiber textures in pure CSS (zero external texture assets); keep `.clay-texture-bg`, `.handmade-element`, `.fabric-unfold-transition`
- dont: use `#FFFFFF` for backgrounds, apply `Dancing Script` to body text, write non-English copy (beyond proper noun brand name), or use Tailwind/Bootstrap
