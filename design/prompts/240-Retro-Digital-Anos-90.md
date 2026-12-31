# THEME: Retro Digital 90s
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: early-1990s Internet / 1996 GeoCities & Windows 95 Desktop (light) vs Midnight BBS (dark); nostalgic, playful, quirky; floating OS windows with gradient title bars, chunky 3D bevels, pixel type, hard-offset shadows, pure-CSS patterns, CRT scanlines, Web Audio API dial-up click sounds
- brand: fictional 90s digital marketing agency "DIAL-UP DIGITAL™: We make brands go viral on the Information Superhighway."; original English copy with 90s slang ("hits", "surf the web", "guestbook", "AS seen on the Info Superhighway!"); all copy/vars/filenames English/ASCII; no lorem ipsum

## TOKENS
- light: Windows 95 Desktop: `--primary: #008080` (Teal; darken to `#005F5F` for text on light); `--secondary: #800080` (Purple; darken to `#5C005C` for text on light); `--accent-yellow: #FFFF00` (pair with black/dark text); `--accent-lime: #32CD32`; `--accent-pink: #FF00CC`; `--accent-orange: #FFA500`; `--bg-primary: #C0C0C0` (OS chrome gray, never pure white); `--bg-secondary: #fefefe` (window content); `--bg-inset: #DFDFDF`; `--text-primary: #000000`; `--text-secondary: #404040`; `--border-default: #808080`; `--text-success: #0B6B0B`; `--text-error: #B3008A`; `--bevel-light: #FFFFFF`; `--bevel-dark: #808080`; `--shadow-color: #000000`
- dark: Midnight BBS (`.dark` + `@media (prefers-color-scheme: dark)`): `--bg-primary: #0A0A14`; `--bg-secondary: #1A1A2E`; `--text-primary: #E8E8E8`; `--text-secondary: #A0A0B0`; lightened teal `#40E0E0`, purple `#B366B3`; `--text-success: #32CD32`; `--text-error: #FF00CC`; `--bevel-light: #4A4A5A`; `--bevel-dark: #000000`; `--shadow-color: #000000`
- shape: `--radius-sm: 0px; --radius-md: 0px; --radius-lg: 0px`; hard-offset zero-blur shadows `--shadow-sm: 3px 3px 0 var(--shadow-color); --shadow-md: 5px 5px 0 var(--shadow-color)`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; BEM + exactly 4 legacy utilities: `.old-ui-element`, `.pixel-pattern-bg`, `.bevel-border`, `.scanlines`
- motion: `--transition-fast: 120ms; --transition-normal: 250ms; --ease-standard: ease-in-out; --ease-pixel: steps(4, end)`; scroll reveals via scanline sweep pseudo-element + `var(--ease-pixel)` flicker; blinking badge, marquee, scanlines, transforms, and Web Audio sounds all disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (substituting Pixelade): `--font-display: 'Press Start 2P'` (display, headings, buttons); `--font-base: 'VT323'` (body, min `1.125rem`); headings `text-shadow: 1px 1px #808080` in light mode, neon `text-shadow: 0 0 8px` accent in dark mode
- scale: readable Press Start 2P sizing; window grids collapse to single column on mobile
- icons: Google Material Symbols only; window chrome `remove`, `crop_square`, `close` (`aria-hidden="true"` and non-tabbable unless wired); sound `volume_up`/`volume_off`; features `travel_explore`, `ads_click`, `language`; ratings `star`; pricing `check`; loading `hourglass_empty`; inputs `check`, `error`; accordion `expand_more`; footer `favorite`

## COMPONENT OVERRIDES
- btn: 3D bevel `border: 2px outset var(--bevel-light)`, active `border-style: inset` + `scale(0.97)`; hover brightness + hard shadow growth; focus `outline: 2px dotted`; loading rotating `hourglass_empty`; `.btn--primary` (teal/light), `.btn--secondary` (purple/light), `.btn--accent` (neon yellow/black), `.btn--danger` (shocking pink, distinct in both themes)
- card: `.window` with `.bevel-border`, `--bg-secondary`, gradient title bar (teal->purple in light, neon gradient in dark), window control icons, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` highlights title bar or border
- other: `.input` inset bevel + `--font-base`, focus dotted ring, valid lime + `check`, invalid pink + `error`; `.pixel-pattern-bg` pure-CSS `repeating-conic-gradient` checkerboards, `repeating-linear-gradient` scanlines, `radial-gradient` dot grids/starfields; Web Audio API square-wave oscillator clicks (user-click only, no autoplay, header mute toggle in `localStorage`, default OFF if `prefers-reduced-motion`); retro-window modal (Pricing) with scanline/pixelation entrance; retro-window toast (`--z-toast`, `aria-live`); Tailwind CDN (mapped to CSS vars) or custom CSS `@layer`/`@apply`

## SECTIONS
- header: sticky OS taskbar, Press Start 2P wordmark, nav links, retro OS theme toggle, sound toggle (`volume_up`/`volume_off`), skip link
- hero: large `.window` browser chrome ("http://www.dialupdigital.com"), blinking "NEW!" starburst badge, pixel H1 ("We Make Websites That Get HITS."), subheadline, CTAs ("Sign Our Guestbook" primary / "View Pricing" secondary), visitor counter ("You are visitor #001,337"), optional subtle CRT scanlines; scrolling marquee strip below window (pauses on hover, static under reduced motion)
- features: 3 `.window` cards: "Search Engine Domination" (`travel_explore`), "Banner Ads That Actually Get Clicked" (`ads_click`), "Killer WWW Design" (`language`)
- how_it_works: retro install wizard, 3 steps ("Insert Disk 1: Discovery Call", "Installing... Your Strategy", "Reboot: Launch & Watch the Hits Roll In") with segmented block progress bar
- testimonials: 3 guestbook/retro chat window quotes, fictional name + company, 5 `star` icons
- pricing: 3 software-box cards: "FLOPPY DISK EDITION" ($499/mo), "CD-ROM PRO" ($999/mo, highlighted "BEST VALUE" neon yellow), "GOLD EDITION" ($1,999/mo); `check` lists; "Buy Now!" opens confirmation modal
- faq: 5-6 items ("Do you really use dial-up?", "Will my site work in Netscape?", "What is a 'hit' and why do I need 9000 of them?"), inset bevel panels
- cta: full-width window ("Don't get left behind on the Information Superhighway!"), email `.input-group` + "Get My Free Quote", loading -> fake segmented download progress bar -> success + toast (`aria-live`)
- footer: secondary links (About, Services, Guestbook, Webrings, Contact, Privacy), joke line ("Best viewed at 800x600 in Netscape Navigator 3.0"), visitor counter, "© 1996-2025 Dial-Up Digital. Made with a Material `favorite` icon and a 56k modem."

## DO / DONT
- do: enforce `0px` radii and hard-offset shadows everywhere; darken `#008080`/`#800080` to `#005F5F`/`#5C005C` for text on light surfaces; synthesize click audio via Web Audio API only
- dont: use rounded corners, blurred shadows, external images, local/external audio files, inline SVGs, or pure `#008080`/`#800080` for small light-bg text
