# THEME: AgentQL
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-first developer platform; layered void/abyss/deep-sea/cobalt surfaces for shadowless elevation, 1px sapphire hairlines, corner aurora purple/pink glows on dark backgrounds only, crisp white pill primary CTAs
- brand: invent fictional developer-tool brand name, product, and English copy; never use "AgentQL", its logo, trademarks, or product names

## TOKENS
- light: not required as a light canvas (dark-first theme; keep `.dark` and `@media (prefers-color-scheme: dark)` definitions complete)
- dark: elevation surface stack `--color-void:#0b0c0e` (base) -> `--color-abyss:#0e111b` (canvas) -> `--color-deep-sea:#0d172b` (elevated cards) -> `--color-cobalt-panel:#12244f` (highlighted cards); accents `--color-frosted-lilac:#85a6e9`, `--color-signal-blue:#2862d7` (links/syntax), `--color-pulse-violet:#305fbd` (links/syntax); glows `--color-aurora-purple:radial-gradient(79.43% 95.88% at 38.94% -53.46%, rgba(98, 95, 255, 0.38) 0px, rgba(0, 0, 0, 0))`, `--color-plasma-pink:radial-gradient(27.99% 22.08% at 72.13% 103.46%, rgba(255, 125, 218, 0.33) 0px, rgba(0, 0, 0, 0))`; neutrals `--color-quartz:#ffffff`, `--color-ash:#abaebb`, `--color-mist:#c7c9d1`, `--color-slate:#3c3f44`, `#8798c1` (comments/icons); borders `--color-obsidian-edge:#172540`, `--color-inkline:#151e32`, `--color-sapphire-hairline:#24375a`, `#1e2b48` (highlighted card), `#777a88` (ghost btn), `#161618` (optional primary hairline); status `--text-success:#28b6ff`, `--text-error:#ff7dda`
- shape: max-width 1200px centered on full-bleed dark canvas, 80px section gap, 24px card pad (32px highlighted), 8px element gap; `--spacing-4`..`--spacing-192` (4,8,12,16,20,24,28,32,36,40,64,76,80,104,160,192 px); `--radius-sm:2px` (code), `--radius-md:8px` (nav, inputs), `--radius-lg:12px` (cards, code blocks, tiles), `--radius-pill:9999px` (buttons, badges, tags); `--shadow-md:rgba(0,0,0,0.2) 0px 3px 16px 0px`, `--shadow-xl:rgba(0,0,0,0.5) 0px 4px 30px 0px`, `--shadow-xl-2:rgba(0,0,0,0.34) 0px 20px 35px 0px, rgba(0,0,0,0.25) 0px 4px 13px 0px`, `--shadow-md-2:rgba(255,255,255,0.35) 0px 2px 14px 0px`, `--shadow-xl-3:rgba(0,0,0,0.35) 0px 20px 34px 0px`, `--shadow-subtle:rgba(0,0,0,0.15) 0px 0px 0px 1px`
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-figtree:'Figtree', sans-serif` (500,600; owns display/headings 32px+); `--font-inter:'Inter', sans-serif` (300,400,500,600; body 300-400, buttons/labels 500); `--font-ibm-plex-mono:'IBM Plex Mono', monospace` (400; code blocks/inline code only at 13px)
- scale: body 16px/1.5; subheading 20px/1.38; heading-sm 28px/1.25; heading 36px/1.13; heading-lg 48px/1.13; display 64px/1.00; Figtree 32px+ weight 500, -0.02em tracking; section eyebrow Inter 12-13px 500 uppercase, 0.02em tracking, `#abaebb`
- icons: Google Material Symbols/Icons; feature list/stat icons 16px `#8798c1`

## COMPONENT OVERRIDES
- btn: Primary CTA `#ffffff` pill, `#050606` text, Inter 500 15-16px, 9999px radius, 10px 20px pad, no shadow, optional 1px `#161618`; Ghost transparent, 1px `#777a88` border, `#ffffff` Inter 500 15px, 9999px radius, 10px 20px pad, no elevation shadow; Accent Gradient `linear-gradient(90deg, #305fbd, #625fff)`, `#ffffff` Inter 500 14-15px pill (use max once per page)
- card: Feature `#0e111b`/`#0d172b`, 1px `#151e32`/`#172540` border, 12px radius, 24px pad, `--shadow-xl` on lift; Highlighted `#12244f`, 1px `#1e2b48` border, 12px radius, 32px pad
- other: Code Snippet Block (`#0d172b` bg, 1px `#151e32` border, 12px radius, 16px pad, `--shadow-xl-2` floating shadow, `#abaebb` 13px filename + copy icon header, IBM Plex Mono 13px/1.5 body: keywords `#ff7dda`, strings `#28b6ff`, comments `#8798c1`, text `#c7c9d1`, line numbers `#3c3f44`); Badge/Tag (`#12244f`/`#0d172b` bg, `#85a6e9`/`#ffffff` text, Inter 12px 500, 9999px radius, 4px 12px pad); Integration Tile (80-96px square, `#0d172b` + gradient overlay, 12px radius, 4xN grid, 8-12px gap); Feature List Item (16px `#8798c1` check/info icon + Inter 14-15px `#c7c9d1`, 6-8px gap, info icon triggers tooltip); Stat Highlight Row (2-col grid in signup cards, 16px `#8798c1` icon + `#c7c9d1` 14-15px label, 16-24px gap)

## SECTIONS
- header: sticky transparent or `#0b0c0e` at 90% opacity, 56-64px height, no border/shadow; Figtree 500 logo left, Inter 14-15px 400 links (`#ffffff` active, `#abaebb` inactive), social + CTA buttons right
- hero: 2-col split; left 2-line Figtree 64px headline + subtext + Primary white pill & Ghost CTAs; right edge-bleeding layered code-editor mockup (floating `#0d172b` panels, `#ff7dda`/`#28b6ff`/`#8798c1` syntax, slight rotation, `--shadow-xl-2` shadows); aurora purple + pink radial glows bleeding from hero corners
- features: 3-col Feature Cards (16px gap), Material Symbol + Inter 20px 500 `#ffffff` heading + Inter 16px/1.5 `#c7c9d1` body
- how_it_works: 3 steps (number badge, heading, description, optional icon)
- testimonials: 2-3 `#0d172b` cards (1px `#172540`, 12px radius, 24px pad) with quote, author, role, Material Symbol/initials avatar
- pricing: 3-col (Starter, Professional, Enterprise); Professional elevated `#12244f`, 1px `#1e2b48`, "Most Popular" pill top-right; price Figtree 48-64px 500; checkmark list (Inter 14-15px, 4-6px gap); white pill CTA
- faq: Inter 16px 500 `#ffffff` question, Inter 14px `#c7c9d1` answer accordion
- cta: centered Figtree heading, supporting copy, white Primary CTA over aurora glow
- footer: `#0b0c0e` bg, secondary links, Material Symbol social icons, copyright
- extra: optional Integration Tile 4xN grid (`#0d172b` violet-tinted square tiles); edit-mode rule: when modifying existing markup, add no new HTML/DOM nodes or JS validation/modals without asking

## DO / DONT
- do: use 9999px radius for all interactive pills/buttons/badges/tags; use Figtree 500 (-0.02em) for >=32px headings and Inter 300-400 for body; restrict aurora radial glows to hero/section backgrounds; layer `#0b0c0e -> #0e111b -> #0d172b -> #12244f` for elevation; use `#2862d7`/`#305fbd` for links/code only; define cards with 1px `#172540`/`#151e32` borders
- dont: never use bright fills on primary CTAs (white owns primary CTA); never place radial glows inside cards/feature sections; never use Inter for 32px+ headlines; never use `#12244f` as page bg; never tint `#abaebb`/`#c7c9d1` secondary text; never use 0px corners on interactive elements or elevation shadows on ghost buttons; no photography, illustration, or 3D
