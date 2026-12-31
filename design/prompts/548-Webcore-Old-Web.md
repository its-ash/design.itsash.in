# THEME: Webcore / Old Web
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1997-2005 GeoCities/Angelfire/Neocities personal-homepage revival; Win95 raised/inset bevel borders (`--bevel-outset`/`--bevel-inset`) over tiled magenta bg, Comic Sans, marquee, hit counter, guestbook, "under construction", blinking badges, pure-CSS GIF-style animations
- brand: nostalgic English old-web homepage ("Welcome to my homepage!!!", "Sign the guestbook", "You are visitor #", "Best viewed at 800x600", "This site is under construction"); no lorem ipsum

## TOKENS
- light: `--color-bg: #ff00ff` (`--bg-primary`); `--tile-bg: repeating-conic-gradient(#ff00ff 0% 25%, #cc00cc 0% 50%) 0 0/24px 24px`; `--color-surface: #c0c0c0` (`--bg-secondary`); `--color-surface-strong: #e0e0e0` (`--bg-secondary-strong`); `--color-border: #000080` (`--border-default`); `--color-text: #000000` (`--text-primary`); `--color-text-muted: #333366` (`--text-secondary`); `--color-primary: #0000ff` (`--primary`); `--color-accent: #00ff00` (`--accent`, bg/badge fill with black text only); `--color-link-visited: #800080` (`--secondary`); `--text-success: #006400`; `--text-error: #cc0000`; `--border-success: #006400`; `--border-error: #cc0000`; `.input` bg `#fefefe` (never `#ffffff`); `--shadow-sm: inset -1px -1px 0 #808080, inset 1px 1px 0 #ffffff`; `--shadow-md: inset -2px -2px 0 #808080, inset 2px 2px 0 #ffffff`; `--shadow-lg: 4px 4px 0 #000000`; `--bevel-outset: 2px outset #c0c0c0`; `--bevel-inset: 2px inset #c0c0c0`
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` + `localStorage` (`theme`); `--tile-bg: repeating-conic-gradient(#1a0a1f 0% 25%, #120616 0% 50%) 0 0/24px 24px`; `--color-surface: #2b2b3d`; `--color-surface-strong: #3a3a52`; `--color-border: #7a7ab8`; `--color-text: #f0f0f8`; `--color-text-muted: #b8b8d8`; `--color-primary: #8080ff`; `--color-link-visited: #d080e8`; `--text-success: #66ff66`; `--text-error: #ff6666`; `--border-success: #66ff66`; `--border-error: #ff6666`; `--shadow-sm: inset -1px -1px 0 #11111c, inset 1px 1px 0 #55556e` (and `--shadow-md` flipped); dark `.input` bg `#11111c` with light text
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px`, `--radius-pill: 0px` (all square; chunky rectangular badges); `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`; `--spacing-gap: var(--space-4)`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200`; centered ~960px content wrapper over tiled bg
- motion: `--ease-standard: linear`; `--transition-fast: 50ms var(--ease-standard)`; `--transition-normal: 150ms var(--ease-standard)`; `prefers-reduced-motion` freezes marquee, `.blink` (`steps()` opacity), spin, and shimmer to static

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Comic Neue` (400, 700) + `Courier Prime` (400, 700); `--font-sans` / `--font-base`: `'Comic Neue', 'Comic Sans MS', cursive`; `--font-display`: `'Comic Neue', 'Comic Sans MS', 'Impact', cursive`; `--font-mono`: `'Courier Prime', 'Courier New', monospace`
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`
- icons: Google Material Symbols Outlined (`construction`, `expand_more`, `light_mode`, `dark_mode`, `star`, `check`, `progress`); all GIF-era animations (spinning construction sign, blinking "NEW!", twinkling star dividers) MUST be pure CSS keyframes on Material Symbols or CSS shapes (no external GIFs/images, no inline SVGs)

## COMPONENT OVERRIDES
- btn: `--bevel-outset`, square 0px corners; hover `--color-surface-strong`; focus-visible `outline: 2px dotted var(--color-primary); outline-offset: 2px`; active `--bevel-inset` + `translate(1px,1px)`; `.btn--danger` red bevel + `--text-error`
- card: `--color-surface`, `--bevel-outset`, `box-shadow: var(--shadow-lg)`, `--space-6` padding; hover `translateY(-2px)`; focus-within border `--color-primary`; `.card--skeleton` linear-sweep shimmer + empty-state demo in guestbook
- other: clean custom CSS only (no Tailwind/frameworks, BEM); FAQ uses native `<details>`/`<summary>` (`.faq__summary` `--bevel-outset`, `[open]` flips to `--bevel-inset`, rotating `expand_more`); no modals/popups

## SECTIONS
- extra (Marquee bar): top full-width CSS scrolling announcement ("* WELCOME TO MY HOMEPAGE * UNDER CONSTRUCTION SINCE 1997 * SIGN THE GUESTBOOK *"), bevel-bottom divider, duplicated `.marquee__track` (`translateX(0 -> -50%)`, 2nd `aria-hidden="true"`, sr-only full text)
- header: `.nav` bevel bar; chunky `--font-display` wordmark; bevel-button nav links (Home, Features, How It Works, Guestbook, Pricing, FAQ); `.btn` theme toggle (`light_mode`/`dark_mode` + "Light"/"Dark"); chunky rectangle `.badge` "Best viewed at 800x600"
- hero: centered `.card` over tile; giant Comic headline ("Welcome to the Future of the Old Web!!!"); `.blink` "NEW!" badge; CSS-spinning `construction` icon + "Under Construction" caption; `.btn--primary` ("Enter the Site") + secondary `.btn` ("Sign the Guestbook"); nostalgic paragraph; optional hit counter
- features: 3 `.card`s ("100% Hand-Coded HTML", "Zero Popups (We Promise)", "Dial-Up Friendly") with large hover-animated Material Symbols
- how_it_works: 3 `.steps` bevel cards ("1. Land on our homepage", "2. Sign the guestbook", "3. Add us to your bookmarks") with `--font-mono` numbers and CSS-animated star dividers
- testimonials: guestbook-style `.guestbook__entry` cards (fake name, date e.g. "12/25/1998", Material Symbol stars, message e.g. "COOL SITE!!! ~*~ xX_dialup_queen_Xx") + 1 `.card--skeleton` example + 1 empty-state example ("No guestbook entries yet - be the first to sign!")
- pricing: 3 `.pricing__tier` cards ("Free (56k)", "Pro (DSL)", "Premium (T1 Line)"); middle featured with `#00ff00` header strip, `.badge` "BEST VALUE!!!", `.btn--primary`; 3-4 `check` features + `--font-mono` price
- faq: 4-5 `<details>` items in old-web voice ("Is this site Y2K compliant? Yes. We checked twice.")
- cta: full-width `.card` + email capture form (loading -> success "You're on the list!" + `aria-live`)
- footer: bevel-top divider; 2 secondary link columns (About, Guestbook, Webring, Cool Links, Contact, Awards); odometer hit counter (`--bevel-inset`, `--font-mono`, black field, `#00ff00` 6+ zero-padded digits via `localStorage` + `aria-live` "You are visitor number ...", wrapped with `--text-primary` label); pure-CSS "Netscape Now!" / "Made with Notepad" web badges; animated "Under Construction" banner; copyright ("© 1997-2025. Best viewed in your mind's eye.")

## DO / DONT
- do: use pure CSS keyframes for marquee, `.blink` (`steps()`), spinning construction, and twinkling stars; keep all radii `0px`; use `#fefefe` for light `.input` bg
- dont: use `<marquee>`, `<blink>`, `<font>`, `<center>`, table layouts, external GIFs/images, inline SVGs, `#ffffff`, or unrequested modals
