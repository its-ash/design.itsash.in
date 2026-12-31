# THEME: LINE 7 - TRANSIT
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s metro transit wayfinding; route maps, station dots, departure-board typography, ticket-gate geometry, continuous journey motif; light-first default with mandatory dark mode.
- brand: fictional contemporary metro service "LINE 7 - TRANSIT"; transit copy tone ("Now boarding", "Next stop: a better commute", station microcopy); original English copy only, no real transit trademarks.

## TOKENS
- light: `--bg-primary: #efe9dc` (theme cream; use `#fefefe` only if near-white is required, never `#ffffff`); `--bg-secondary: #e4dcc9`; `--text-primary: #26221c`; `--text-secondary: rgba(38, 34, 28, 0.72)`; `--primary: #d94f3d` (transit red); `--secondary: #1e9e6a` (line green); `--accent: #e0a526` (amber); `--text-success / --border-success: #1e9e6a`; `--text-error / --border-error: #d94f3d`; `--border-default: rgba(38, 34, 28, 0.15)`; `--gradient-brand` (red to amber); `--gradient-route` (red to amber to green); `--gradient-hero` (`#efe9dc` to `#e4dcc9` with subtle radial red/amber glows).
- dark: `--bg-primary: #1b1813`; `--bg-secondary: #26221c`; `--text-primary: #efe9dc`; `--text-secondary: rgba(239, 233, 220, 0.72)`; `--border-default: rgba(239, 233, 220, 0.16)`; `--primary: #ef6a52`; `--secondary: #2fbd85`; `--accent: #eab54a` (WCAG AA contrast preserved).
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--shadow-sm: 0 2px 8px rgba(38,34,28,0.08)`; `--shadow-md: 0 10px 28px rgba(38,34,28,0.14)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1050`; `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; keyframes for traveling dashes/energy pulse on route line, traveling train dot on hero route, sequential pulsing station dots in How It Works, slow hero `background-position` gradient shift, and staggered scroll-reveal (`fade + translateY`) via IntersectionObserver; `prefers-reduced-motion: reduce` degrades to opacity fades or stops movement.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Space Grotesk', sans-serif` (500, 700; headings, prices, step numerals, signage labels); `--font-base: 'Inter', sans-serif` (400, 500, 600; body); Google Fonts `<link>` with `preconnect`.
- scale: fluid `clamp()` headings and section padding; departure-board/signage styling on eyebrows and numbered step markers.
- icons: Google Material Symbols Rounded via ligatures only (`train`, `route`, `schedule`, `eco`, `payments`, `support_agent`, `arrow_forward`, `dark_mode`, `light_mode`, `menu`, `close`, `check_circle`, `error`, `star`, `expand_more`, `mail`).

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--gradient-brand` and display font labels; `.btn--ghost` for non-featured pricing tiers; `.btn--danger` uses distinct fill + border in both themes; active `scale(0.97)`; loading state shows spinner/animated icon without changing button dimensions.
- card: `.card` uses `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; hover lifts `translateY(-2px)` to `--shadow-md`.
- other: signature CSS-only route line (gradients, pseudo-elements, keyframes); "Fares at a glance" modal triggered by Hero's "View fares" button.

## SECTIONS
- header: sticky nav with "LINE 7 - TRANSIT" wordmark + `train` icon; links (Features, How It Works, Pricing, FAQ); `light_mode`/`dark_mode` theme toggle; mobile `menu` slide-down panel (`--z-dropdown`); JS scrolled class adds `--shadow-sm`.
- hero: 2-col grid (1-col mobile); left: signage eyebrow ("LINE 7 - NOW BOARDING"), red-to-amber gradient headline, copy, primary CTA "Plan your journey" (anchors to Final CTA), secondary CTA "View fares" (opens fares modal), stat chips (stations served, on-time rate, rider rating); right: CSS-only animated route line with traveling train dot and pulsing station dots; bouncing `expand_more` scroll indicator; slow gradient shift + scroll-reveal.
- features: 3 cards in `repeat(auto-fit, minmax(260px, 1fr))` grid; gradient icon tiles + title + copy (e.g. real-time departures `schedule`, one-tap transfers `route`, green energy `eco`); staggered scroll-reveal.
- how_it_works: 3 steps (horizontal desktop, vertical mobile): 01 Plan, 02 Tap in, 03 Arrive; numbered station cards linked by animated `--gradient-route` line; sequentially pulsing station dots; staggered scroll-reveal.
- testimonials: 3 quote cards in responsive grid; pure-CSS gradient initials circle avatars (no images), 5 `star` icons, quote, name, role; empty fallback state (large Material icon + guidance text) if data is absent.
- pricing: 3 `.card` tiers in responsive grid: "Single Ride" (`.btn--ghost`), "Monthly Pass" (featured: amber "Most popular" badge, stronger border/`--shadow-md`, desktop emphasis, `.btn--primary`), "Annual Pass" (`.btn--ghost`); display-face prices, `check_circle` feature lists; CTA clicks show loading to success feedback.
- faq: 5-6 transit-themed questions (schedules, fares, accessibility, refunds, bikes); CSS `grid-template-rows` expand/collapse transition; rotating `expand_more` icon; visible focus ring on trigger.
- cta: full-bleed `--gradient-brand` band with contrast-paired text, headline, one-line copy, and email `.input-group`; submit validates (`error` icon + message in `aria-live="polite"`), triggers loading button state, then renders "You're on board - check your inbox".
- footer: deep-ink `#26221c` background in light mode (properly flipped in dark mode) with cream `#efe9dc` text; brand + one-liner, link columns (Company, Support, Legal), Material-icon social links (`aria-label`), dynamic copyright year, back-to-top control.

## DO / DONT
- do: build all route lines, station dots, and testimonial avatars in pure CSS; use CSS Grid for macro layouts and Flexbox for component internals; apply saved `localStorage` theme before render to avoid flash; output strictly `index.html`, `style.css`, `script.js` with BEM classes.
- dont: never use inline SVGs, local icon files, `<img>` avatars, pure `#ffffff`, inline `style="..."`, inline `<script>`, lorem ipsum, or color-only state indicators.
