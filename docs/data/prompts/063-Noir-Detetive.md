# THEME: Detective Noir
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1940s-1950s film noir; mysterious, cinematic, moody, high contrast; venetian blinds, shadows, rain, trench coat, crime; dark-first modern-tech landing page (Dark Tech & Cyber)
- brand: English copy throughout in 1940s noir detective voice (rain-slicked streets, case files, shadows, secrets); Tailwind utilities + fixed reusable classes (`.btn`, `.card`, `.input-group`, `.modal`, `.accordion`) + BEM for custom classes

## TOKENS
- light: none (dark-only exception: Light: No / Dark: Full; omit light-mode toggle and `localStorage` theme persistence; define dark tokens identically under `:root`, `.dark`, `@media (prefers-color-scheme: dark)`)
- dark: `--primary: #E8C547` (Streetlamp Yellow: CTAs, focus rings); `--secondary: #3A5F7C` (Rainy Blue); `--bg-primary: #0F0F0F` (Noir Black); `--bg-secondary: #161616` (elevated noir panels); `--text-primary: #D4D4D4` (Fog White); `--text-secondary: #9E9E9E` (fog-grey; never Smoke Grey `#4A4A4A` for text); `--text-success: #E8C547`; `--text-error: #FF2D2D` (Neon Sign Red); `--border-default: #4A4A4A` (Smoke Grey, borders only); `--border-error: #FF2D2D`; `--border-success: #E8C547`; `--accent-blood: #5C0A0A` (Blood Wine); `--accent-orange: #D4762C` (Cigarette Orange); `--accent-red: #FF2D2D`; Streetlamp Yellow surfaces always pair with Noir Black `#0F0F0F` text; near-white if needed `#fefefe` (never `#ffffff`)
- shape: sharp angular radii `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; `--shadow-sm`, `--shadow-md`; `--shadow-vignette: inset 0 0 80px rgba(0,0,0,0.8)`; `--text-shadow-noir: 1px 1px 3px rgba(0,0,0,0.9)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; hero typewriter `animation: typewriter 3s steps(40) forwards` (step count matches headline char count) + blinking caret; CSS-only diagonal rain streaks (layered gradients/pseudo-elements, `pointer-events: none`), film grain flicker, slow-drifting fog layers; `prefers-reduced-motion` disables rain, grain flicker, fog drift, and typewriter reveal (render full headline instantly)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Special Elite` (`--font-display: 'Special Elite', cursive` for headlines, brand, CTAs) and `Courier Prime` (`--font-base: 'Courier Prime', monospace` for body copy)
- scale: headline `text-shadow: 1px 1px 3px rgba(0,0,0,0.9)`; clean legible monospace body
- icons: Google Material Symbols only; noir set: `search`, `fingerprint`, `visibility`, `policy`, `gavel`, `verified`, `check`, `close`, `mail`, `arrow_forward`, `assignment`, `travel_explore`

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`#E8C547` bg, `#0F0F0F` text, hover streetlamp glow `box-shadow: 0 0 18px rgba(232,197,71,0.35)`); `.btn-secondary` (transparent, `#4A4A4A` border, `#D4D4D4` text); `.btn-danger` (`#5C0A0A` bg, `#FF2D2D` border); focus ring in `#E8C547`
- card: `.card` styled as noir "case file" panels (`--bg-secondary`, `#4A4A4A` border, optional evidence-tag accent); hover `translateY(-2px)`
- other: `.input-group` Streetlamp Yellow focus ring, valid `#E8C547`, invalid `#FF2D2D`; `.modal` required for at least one flow (Final CTA "case opened" signup confirmation or pricing-tier "case file" detail view)

## SECTIONS
- header: none in page flow (exact 7-section landmark order starts with Hero; include visually-hidden "Skip to content" link)
- hero: full-viewport noir scene with CSS venetian blind overlay `repeating-linear-gradient(90deg, transparent 0px, transparent 30px, rgba(0,0,0,0.3) 30px, rgba(0,0,0,0.3) 32px)`, sweeping low-opacity `#E8C547` spotlight cones, rain, vignette `inset 0 0 80px rgba(0,0,0,0.8)`; typewriter headline (e.g. "Every case leaves a trail. We follow it."); Fog White subcopy; `.btn-primary` ("Open a Case") + `.btn-secondary` ("See How We Work", smooth-scrolls to How It Works)
- features: 3 `.card` panels (3-up desktop to 1-up mobile); Streetlamp Yellow Material Symbol, title, copy: surveillance (`visibility`), evidence analysis (`fingerprint`), background checks (`search`)
- how_it_works: 3 steps numbered `01`/`02`/`03` in `#E8C547` connected by CSS-only dashed `#4A4A4A` line: "Bring Us the Case" (`assignment`), "We Hit the Streets" (`travel_explore`), "You Get the Truth" (`verified`)
- testimonials: 3 quotes styled as typewritten "Sworn Statement" witness statements; quote, initials monogram avatar (`#4A4A4A` circle, `#D4D4D4` initials) or picsum portrait treated with `filter: grayscale(0.3) contrast(1.3)` + dark overlay, name, role
- pricing: 3 `.card` tiers: "The Informant" (starter), "The Detective" (featured: `#E8C547` border, "Most Popular" tag, elevated, `.btn-primary`), "The Agency" (premium); price, `check`/`close` Material icon list, `.btn-secondary` on non-featured tiers
- faq: 4-6 noir-voiced Q&As in accessible accordion (`aria-expanded`, `aria-controls`, CSS transitions)
- cta: closing scene with spotlight cone, fog, vignette, typewriter-style headline (e.g. "The truth is out there. Let's go get it."); `.input-group` email capture + `.btn-primary` submit with loading state; invalid shows `aria-live` error ("That address doesn't check out."), valid triggers Success + `aria-live` toast ("Case opened. Watch the shadows.")
- footer: grouped columns: The Agency (Features, Pricing, FAQ), The Precinct (About, Careers, Contact), The Fine Print (Privacy, Terms, Cookies); Material Symbol social icons; copyright + fine print in `--text-secondary`

## DO / DONT
- do: define all atmospheric overlays (blinds, rain, grain, cones, fog, vignette) purely in `style.css`; keep full typewriter text accessible without JS/motion; treat any picsum portrait with `filter: grayscale(0.3) contrast(1.3)` + dark overlay
- dont: do not render a light-mode toggle or `localStorage` theme persistence; do not use `#4A4A4A` for text; do not use `#ffffff`; do not add extra sections beyond the 7 specified landmarks
