# THEME: Terminal Green
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber; GitHub Dark CLI aesthetic with CRT scanlines, blinking cursors, and syntax-highlighted code blocks.
- brand: One coherent fictional developer product (e.g., zero-config CLI deployment tool); confident English developer/CLI voice (`$` prompts, `//` comments, command examples); no lorem ipsum.

## TOKENS
- light: None; dark-only by spec (no light palette, no theme toggle, no `localStorage` persistence).
- dark: Default and only theme in `:root`: `--primary: #39d353` (Terminal Green); `--secondary: #238636` (Muted Green); `--bg-primary: #0d1117` (GitHub Dark); `--bg-secondary: #161b22` (Code BG); `--text-primary: #e6edf3`; `--text-secondary: #8b949e`; `--text-success: #39d353`; `--text-error: #f85149`; `--border-default: #30363d`; `--border-error: #f85149`; `--border-success: #238636`. Syntax palette: `--syntax-keyword: #ff7b72`; `--syntax-string: #a5d6ff`; `--syntax-function: #d2a8ff`; `--syntax-comment: #8b949e`; `--syntax-variable: #79c0ff`. Near-white surface if ever needed: `#fefefe`, never `#ffffff`. Pair `.btn--primary` with `background: var(--primary)` + `color: var(--bg-primary)`.
- shape: `--radius-sm: 4px`, `--radius-md: 6px`, `--radius-lg: 12px`; dark-appropriate `--shadow-sm`, `--shadow-md`; `--spacing-gap: 1rem`; ordered stacking `--z-header`, `--z-dropdown`, `--z-modal`, `--z-toast`, `--z-scanlines`.
- motion: `--transition-fast: 150ms` (standard for ALL state changes); `--transition-normal: 250ms` (large reveals only); `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion: reduce` disables blink, typing, transforms, and smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: 'JetBrains Mono'` (400, 500, 700) as the ONLY font everywhere (headings, body, buttons, inputs, code, footer).
- scale: Monospace everywhere via `clamp()`; code blocks `pre code { background: var(--bg-secondary); padding: 16px; border-radius: var(--radius-md); }` colored with `--syntax-*`.
- icons: Google Material Symbols (Rounded or Outlined) via official stylesheet (`content_copy`, `check`, `close`, `menu`, `progress`, social); no inline SVGs, emojis as icons, or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (green bg, `--bg-primary` text), `.btn--secondary` (transparent, `--border-default`, green text on hover), `.btn--danger` (distinct dark-mode red); focus `outline: 2px solid var(--primary); outline-offset: 2px`; active `scale(0.97)`; copy button swaps `content_copy` -> `check` + "Copied" (`aria-live="polite"`).
- card: `.card` (`--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + shadow elevation; `:focus-within` border `var(--primary)`; no skeleton/empty states required since content is static).
- other: Hand-written custom CSS in `style.css` (optional `@layer` reset/tokens/components/utilities, no framework); exact non-BEM primitives allowed alongside BEM: `.btn`, `.card`, `.input-group`, `.terminal-border` (`1px solid var(--border-default)`), `.scan-lines` (`position: fixed`, full-viewport, `repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.1) 2px, rgba(0,0,0,0.1) 4px)`, `pointer-events: none`, `aria-hidden="true"`, `z-index: var(--z-scanlines)`), `.green-accent`, `.cursor-blink` (`animation: blink 1s step-end infinite`, `@keyframes blink { 50% { opacity: 0 } }`).

## SECTIONS
- header: Sticky header (`--z-header`), text-based logo, anchor links to every section (`scroll-margin-top`), primary CTA; mobile `menu` hamburger toggles dropdown at `--z-dropdown` (Esc closes).
- hero: Headline ending in `.cursor-blink`, subheadline, primary + secondary CTA, terminal window (`.terminal-border`, title bar with 3 CSS-drawn dots, `pre code` session showing prompt, command, `--syntax-*` output, optional typing animation with full DOM text for screen readers), copy-install-command button with success feedback.
- features: 3 `.card`s with Material Symbol icon, title, description.
- how_it_works: 3 numbered terminal-style steps (`$ step 01` or `01.`), icon + copy, visually connected sequence.
- testimonials: 3 cards with quote (`//` terminal-comment styling encouraged), name, role/company, CSS-drawn initials avatar (no external images).
- pricing: 3 tiers; middle tier featured (green border, `[RECOMMENDED]` badge, elevated), per-tier checklist with Material `check`/`close` icons, one CTA per tier.
- faq: 5-6 items, Material chevron rotating 180deg, CSS height transition.
- cta: Bold statement + `.input-group` email capture (green focus ring, `--border-success` + check / `--border-error` + error icon) + primary submit button.
- footer: 3-4 secondary link columns, Material Symbol social icons, copyright, terminal sign-off line (e.g., `$ connection closed`).

## DO / DONT
- do: Use JetBrains Mono as the sole font across the entire page; keep `.btn`, `.card`, `.input-group`, `.terminal-border`, `.scan-lines`, `.green-accent`, `.cursor-blink` as exact primitive names and BEM for all other classes; keep `.scan-lines` non-blocking (`pointer-events: none`, no scrollbars).
- dont: Never add a light palette, theme toggle, or `localStorage` persistence; never hardcode hex values outside `:root`; never use `#ffffff` (use `#fefefe` only if near-white is needed); never omit full DOM text when animating hero command typing.
