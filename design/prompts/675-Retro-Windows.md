# THEME: Retro Windows
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: knowing, high-craft Windows 95 nostalgia (grey chrome, 3D inset bevels, navy title bars, pixelated flair, 4px grid)
- brand: `PixelDesk` ("the productivity suite that makes work feel like 1995", `PixelDesk Corp.`, `PixelDesk 95`, `PixelDesk v95.0`); witty English helpdesk humor & 90s references

## TOKENS
- light ("Day", default `:root`): `--primary: #000080` (navy: title bars, primary CTA, link text); `--secondary: #1084D0` (light blue: title-bar gradient, accents, badges; large/UI only, never small text on grey); `--bg-primary: #C0C0C0` (page chrome); `--bg-secondary: #D4D0C8` (raised panels, hover chrome); `--bg-desktop: #008080` (teal desktop behind hero window); `--bg-inset: #FEFEFE` (sunken fields, never `#FFFFFF`); `--text-primary: #000000`; `--text-secondary: #3F3F3F`; `--text-success: #006400`; `--text-error: #A00000`; `--border-default: #808080`; `--border-success: #008000`; `--border-error: #A00000`; `--bevel-hi: #FFFFFF`; `--bevel-light: #DFDFDF`; `--bevel-shadow: #808080`; `--bevel-dark: #0A0A0A`
- dark ("Midnight", `html.dark` & `@media (prefers-color-scheme: dark)` `:root:not(.light)`): `--primary: #1084D0`; `--secondary: #79C7F5`; `--bg-primary: #1F1F1F`; `--bg-secondary: #2E2E2E`; `--bg-desktop: #003D3D`; `--bg-inset: #0E0E0E`; `--text-primary: #EDEDED`; `--text-secondary: #B8B8B8`; `--text-success: #6FCF97`; `--text-error: #FF7B72`; `--border-success: #3FA35B`; `--border-error: #FF7B72`; `--bevel-hi: #5A5A5A`; `--bevel-light: #3D3D3D`; `--bevel-shadow: #181818`; `--bevel-dark: #000000`
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--shadow-sm: 2px 2px 0 rgba(10,10,10,.45)`; `--shadow-md: 4px 4px 0 rgba(10,10,10,.55)` (hard, zero blur); `--spacing-gap: 1rem` (4px grid: 4/8/12/16/24/32/48/64); `--z-taskbar: 40`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `.bevel-out` (4-layer inset bevel), `.bevel-in` (inverted 4-layer inset), `.bevel-groove` (`2px groove var(--bevel-hi)` + 2-layer inset)
- motion: `--transition-fast: 120ms`; `--transition-normal: 200ms`; `--ease-standard: cubic-bezier(.4,0,.2,1)`; `--ease-bounce: cubic-bezier(.34,1.56,.64,1)`; hover `scale(1.03)` in 200ms; active bevel flips sunken + `scale(0.97)` with `--ease-bounce`; marquee infinite `translateX` loop (pauses on hover, disabled under reduced motion)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Press Start 2P` -> `--font-display` (`'Press Start 2P', monospace`); `'MS Sans Serif', 'Microsoft Sans Serif', 'Pixelify Sans', system-ui, sans-serif` -> `--font-base` (Google Fonts `Pixelify Sans` loaded as always-available web fallback)
- scale: `Press Start 2P` reserved for hero H1 (fits 320px, `line-height >= 1.6`), section headings, and wizard numerals; body copy 13px (never <12px; 11px only for status-bar chrome)
- icons: Google Material Symbols Outlined exclusively; glyphs: `light_mode`, `dark_mode`, `hourglass_top`, `check`, `cancel`, `close`, `window`, `pin`, `save`, `star`, `person`, `add`

## COMPONENT OVERRIDES
- btn: `.bevel-out`, min 44x44px, 13px+; `.btn--primary` (navy bg, white text), `.btn--secondary` (grey chrome), `.btn--danger` (red text/border, distinct on grey & dark chrome); `:focus-visible { outline: 1px dotted var(--text-primary); outline-offset: -4px; }`; active sunken bevel + `scale(0.97)` bounce; `.is-loading` rotates `hourglass_top`
- card: `.window` (`.title-bar` + client area, `.bevel-out`, `--shadow-sm`) and `.card` (flat panel); hover (interactive cards only) `translateY(-2px) scale(1.03)` in 200ms + `--shadow-md`; `.card--skeleton` animated diagonal dither stripes over Win95 grey; `.card--empty` `.bevel-in` well + large symbol
- other: Tailwind Play CDN (`https://cdn.tailwindcss.com`) strictly for flex/spacing/responsive utilities only (no Tailwind color classes); native `<dialog>` Win95 modal (title bar, OK/Cancel row, CSS 50%-dither or `rgba(0,0,0,.5)` backdrop, segmented `repeating-linear-gradient` progress bar on loading); bottom-right `.toast` above taskbar; `.input` sunken `.bevel-in` on `--bg-inset`; theme persistence key `pixeldesk-theme`

## SECTIONS
- header: fixed bottom **taskbar** (`--z-taskbar`, >=48px, `.bevel-out` top edge, `body` matching `padding-bottom`): Start button (`aria-expanded`/`aria-controls`), quick-launch section buttons (Home, Features, Pricing, FAQ with sunken active state; collapse into Start menu on mobile), right system tray with **theme toggle** + live JS clock; **Start menu** (`--z-dropdown`, `role="menu"`) grey panel with navy gradient vertical "PixelDesk 95" sidebar stripe
- hero: `#hero`, "The Desktop": `--bg-desktop` teal with optional CSS dither; centered `.window` ("PixelDesk 95 - Welcome"): decorative minimize/maximize (`aria-hidden="true" tabindex="-1"`), functional close button opening easter-egg `<dialog>` ("System Error - Nostalgia cannot be closed. [OK]"); H1 "Work like it's 1995."; subhead "Windowed workflows, taskbar quick-launch, and floppy-grade reliability, no dial-up required."; `.btn--primary` "Start Free 30-Day Trial" (scrolls to Pricing) + `.btn--secondary` "See How It Works"; joke chips ("640K RAM not required", "Y2K compliant")
- extra: sunken marquee ticker between Hero & Features ("Trusted by 9,000+ sysadmins since 1995")
- features: heading "Features.exe" (`Press Start 2P`); 3 mini `.window` cards with title-bar icon, H3, copy, and CSS sunken demo well: "Windowed Workflows" (`window`), "Taskbar Quick Launch" (`pin`), "Floppy-Grade Reliability" (`save`)
- how_it_works: Win95 wizard style; 3 step cards with oversized `Press Start 2P` numerals `01 / 02 / 03`, dotted connector line on desktop, "Step X of 3" strip: "Run Setup.exe", "Drag & Drop", "Defrag Your Day"
- testimonials: 3 dialog-box cards with navy title bars ("Norm from Accounting", "Kelly R., Sysadmin", "A. Wizard, DOS Enthusiast"), 5 `star` icons + sr-only "Rated 5/5", witty quote (e.g., "I haven't lost a spreadsheet since the Clinton administration."), `.bevel-in` `person` avatar tile
- pricing: 3 tier windows: "Floppy" $4.95/mo (inactive grey title bar), "CD-ROM" $9.95/mo (featured: active navy gradient title bar, "Best Value" badge, slight scale/shadow), "Network Edition" $19.95/mo (inactive grey title bar); `check`/`close` icons; CTAs open confirm `<dialog>` ("Buy CD-ROM Edition?") with segmented progress bar -> success; note "Billed like it's 1995. Cancel anytime."
- faq: native `<details>/<summary>` retro rows, `add` icon rotates 45deg on open, answers inside `.bevel-in` wells; 5-6 items (incl. "Is there a dark mode?" -> "Yes, check the system tray.") + one classic navy underlined link
- cta: big dialog window ("PixelDesk Setup - Almost Done"), `Press Start 2P` line "Ready to boot up?", `.input-group` -> loading `hourglass_top` -> `.is-success` "Installation instructions are on the way." + toast
- footer: top `.bevel-in` status-bar strip "PixelDesk v95.0 - Made with 100% recycled pixels"; link cols (About, Blog, Careers, Contact, Privacy, Terms, System Requirements, Press Kit) with navy/underline hover; Material icon social buttons; bottom line "© 2025 PixelDesk Corp. Best viewed at 800x600."

## DO / DONT
- do: enforce 0px radius and hard zero-blur shadows everywhere; keep Day light mode default and Midnight as dark variant; keep body copy >=13px (11px status bar only)
- dont: add border-radius or blurred shadows; use `--secondary` (`#1084D0`) for small link text on grey chrome (use `--primary` `#000080`); use Tailwind color classes; use `#FFFFFF` for `--bg-inset`
