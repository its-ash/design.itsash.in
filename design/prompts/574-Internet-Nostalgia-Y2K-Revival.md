# THEME: Internet Nostalgia Y2K Revival
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Windows 95/98 desktop metaphor, 1995-2000 dial-up era, 16-bit color, GeoCities homepage; table-era layouts built with CSS Grid/Flex (never `<table>` for page layout)
- brand: Invent one coherent retro website builder/host in authentic '90s English internet voice ("Welcome to my homepage!", "Under construction", "Sign the guestbook", "Best viewed at 800x600"); no lorem ipsum

## TOKENS
- light: `--primary:#000080` (Title Blue); `--secondary:#FF00FF` (Retro Magenta, dark surfaces only); `--bg-primary:#C0C0C0` (System Gray page canvas); `--bg-secondary:#FFFFFF` (Window White interior, explicit white exception); `--text-primary:#000000`; `--text-secondary:#404040` (never `#808080` as text on light bg); `--text-success:#008000`; `--text-error:#CC0000`; `--border-default:#808080` (Border Silver); `--border-error:#FF0000`; `--border-success:#008000`; bevel `--bevel-highlight:#FFFFFF`, `--bevel-light:#DFDFDF`, `--bevel-shadow:#808080`, `--bevel-dark:#0A0A0A`, `--title-bar-bg:#000080`, `--title-bar-text:#FFFFFF`; dark-surface-only neons `--terminal-green:#00FF00`, `--dos-cyan:#00FFFF`, `--alert-yellow:#FFFF00`, `--secondary:#FF00FF` (on light surfaces use `#008000`, `#008080`, `#808000`, `#800080`)
- dark: NONE (light-mode-only exception: omit theme toggle; `prefers-color-scheme: dark` must never alter the fixed Win95 palette)
- shape: `--radius-sm:0`, `--radius-md:0`, `--radius-lg:0`; `--shadow-sm:1px 1px 0 var(--bevel-dark)`; `--shadow-md:2px 2px 0 var(--bevel-dark)` (hard shadows, no blur); `--spacing-gap:8px` (compact 2px/4px/8px padding rhythm); raised bevel `border:2px outset #DFDFDF; box-shadow:inset -1px -1px #0A0A0A, inset 1px 1px #FFFFFF`; sunken bevel `border:2px inset #808080` + inverted shadow; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:60ms`, `--transition-normal:120ms`, `--ease-standard:ease-out` (`steps()` allowed for blink/marquee/progress); blink >=1s period; `prefers-reduced-motion` disables blink, marquee (static), progress, and modal animations

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"Pixelify Sans", "MS Sans Serif", Tahoma, system-ui, sans-serif`; `--font-mono:"VT323", "Courier New", monospace` (for `<pre>` ASCII art)
- scale: `letter-spacing:0` on all UI text; ASCII `<pre>` uses `overflow-x:auto` or `clamp()` font-size; title-bar text truncates with ellipsis on small screens
- icons: Material Symbols only, small, black, sharp-cornered; glyphs `close`, `remove` (minimize), `crop_square` (maximize), `warning`, `error`, `help`, `check`, `check_circle`, `star` (`'FILL' 1`), `add`/`remove`, `hourglass_top`

## COMPONENT OVERRIDES
- btn: `#C0C0C0` bg, raised bevel, 44x44px min touch target; hover brightness/inner highlight or bold label; focus `outline:1px dotted #000; outline-offset:-4px`; `:active` inverts outset to inset + `translate(1px,1px)`; loading uses flipping `hourglass_top` or CSS spinner in fixed slot; `.btn--danger` red label/border via `--text-error`/`--border-error` + icon/text
- card: Win95 window container with 2px beveled frame, `--bg-secondary` `#FFFFFF` interior, `--title-bar-bg` `#000080` bar with bold centered `#FFFFFF` text and right square window controls; hover grows `--shadow-sm` to `--shadow-md` and/or `translateY(-2px)`; focus-within dashed accent outline; skeleton uses animated segmented `#000080` progress bar
- other: inputs sunken (`border:2px inset var(--bevel-shadow)` + inverted shadow, `#FFFFFF` bg, dotted focus ring); modal is literal Win95 "Confirm" dialog with `rgba(0,0,0,.5)` backdrop (optional CSS hatch), exclamation/question icon + OK/Cancel beveled buttons; scrollbars `scrollbar-color:#C0C0C0 #808080` + `::-webkit-scrollbar*` beveled gray thumb; cursors in `style.css` only via 16x16 pixel-art `cursor:url("data:...")` with `auto`/`pointer` fallback; toast is Win95 tooltip/balloon at `--z-toast` with `aria-live`; Tailwind CSS composed inside `style.css` via `@layer`/`@apply`; BEM naming; `image-rendering:pixelated` (`crisp-edges` fallback)

## SECTIONS
- header: integrated menu-bar strip inside Hero window (File / Edit / View / Help with real in-page anchors e.g. Help -> FAQ; decorative items `aria-hidden`)
- hero: large Win95 application window; `#000080` title bar with product name + decorative `remove`/`crop_square`/`close` icons (`aria-hidden`); menu-bar strip; `<pre>` ASCII-art logo (`aria-hidden` + `.sr-only` text), headline, subheadline, primary beveled CTA + secondary link, CSS-animated marquee welcome line (`aria-hidden`, no `<marquee>`), blinking "NEW!" badge, decorative "dial-up connecting..." dialog with animated segmented `#000080` progress bar
- features: 3 mini-window cards with title bars, Material Symbol icon, heading, copy; hover lift
- how_it_works: "Setup Wizard" with 3 numbered step windows (beveled 1/2/3 badges) connected by ASCII arrows (`->`) or dashed connectors, icon + title + copy each
- testimonials: "Guestbook" with CSS yellow/black diagonal-stripe "Under construction" barrier header; 3 guestbook cards with name, '90s date, 5 filled `star` icons, quote
- pricing: 3 dialog-box windows; middle tier featured (bold title, primary raised button, "Best Value" Win95 tooltip label); `check` icon feature lists; each tier button opens "Confirm your plan" modal
- faq: `<details>`/`<summary>` classic group boxes; full-width beveled summary with `add`/`remove` Material icon; sunken answer panel
- cta: large "Confirm" dialog window with exclamation icon, copy, sunken email signup form with inline validation and success `check` state
- footer: Win95 taskbar with "Start" button (scrolls to top), secondary links as taskbar buttons (Guestbook, Webring, Awards, About, Contact, Privacy), live JS clock, animated visitor counter, CSS 88x31 micro-badges, "Best viewed at 800x600", "© 1999" line

## DO / DONT
- do: restrict neon `#00FF00`, `#00FFFF`, `#FFFF00`, `#FF00FF` to `#000000` or `#000080` surfaces; use darkened `#008000`/`#008080`/`#808000`/`#800080` on light surfaces; provide `.sr-only` alternatives for ASCII art and `aria-hidden` on decorative chrome/marquee
- dont: add dark mode or a theme toggle; use `#808080` as text on light bg; use `<table>` for layout or deprecated `<marquee>`; use external images, GIFs, `.cur` files, `alert()`/`confirm()`, or inline SVGs
