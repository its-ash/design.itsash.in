# THEME: Interactive Product Demo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS; live playable product showcase with guided hotspots and conversion tiers
- brand: English SaaS copy for fictional product (e.g., "Flowboard: interactive product demos for your SaaS"); no real trademarks or lorem ipsum

## TOKENS
- light: `--bg-primary` soft neutral (`#f7f8fa`, never pure white); `--bg-secondary` `#fefefe` near-white; `--primary`, `--secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: mirror all color tokens in `@media (prefers-color-scheme: dark)` and `html.dark`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; IntersectionObserver scroll-in reveals; reduced-motion keeps opacity fades, drops transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-base`), `Poppins` (`--font-heading`)
- scale: `Poppins` headings, `Inter` body/UI; fluid responsive sizing
- icons: Google Material Symbols only (no inline SVGs or local icons); checkmarks, prev/next chevrons, play, close

## COMPONENT OVERRIDES
- btn: `.btn-danger` distinct in both themes if used; demo CTAs open Demo Modal or scroll to walkthrough
- card: `--bg-secondary`, subtle border, `--shadow-sm`; hover `translateY(-2px)` + shadow shift; `:focus-within` border highlight
- other: Demo Modal (`--z-modal`, centered flex, backdrop, Material Symbol close, focus trap, Esc/overlay close; states: opening fade+scale, open, loading CSS spinner, closing; `aria-live`); Video Walkthrough (`<video controls>`, `position: relative` wrapper, custom play overlay fading on play, `src="https://storage.googleapis.com/gtv-videos-bucket/sample/ForBiggerJoyrides.mp4"`, styled poster fallback); Screenshot Carousel (horizontal gradient placeholder cards + captions, Material Symbol chevron prev/next, keyboard operable, smooth scroll); Screenshot Lightbox (on carousel click, `--z-modal`, close btn, Esc/backdrop dismiss); Hotspots (numbered hero mockup markers, tooltip opacity + `translateY` on hover/focus); optional newsletter form

## SECTIONS
- header: logo text, nav (`Features`, `How It Works`, `Pricing`, `FAQ`), theme toggle, `Live Demo` CTA
- hero: headline, subheadline, `Try Live Demo` (opens Demo Modal), `Watch Walkthrough` (scrolls to video); styled-div browser-chrome mockup with play overlay and numbered hover/focus hotspots
- features: 3 cards with Material Symbol, title, description, hover/focus-revealed detail panel (opacity transition)
- how_it_works: 3 steps (`1->2->3`) with connecting progress line, scroll-in progression animation, conceptual demo links
- testimonials: 3 quotes with initials-circle avatars, name, role, company
- pricing: 3 tiers (`Starter`, `Pro` highlighted `Most Popular` & visually elevated, `Enterprise`); price, check-icon list, Demo Modal CTA
- faq: 5-question keyboard-accessible accordion (`aria-expanded`), CSS transitions
- cta: full-width banner with headline, subheadline, primary CTA
- footer: logo, tagline, columns (`Product`, `Company`, `Support`, `Legal`), social icons, copyright, optional newsletter form
- extra: Video Walkthrough & Screenshot Carousel + Lightbox sections; Demo Modal

## DO / DONT
- do: pair hover + focus on hotspots and feature panels; set real sample `<video src>` + styled poster fallback; use `aria-live` for demo loading/errors
- dont: pure `#ffffff` for light `--bg-primary`; inline SVGs or local icons; hover-only tooltips/details; empty `<video src>`
