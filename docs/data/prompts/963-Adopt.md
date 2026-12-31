# THEME: Adopt
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Flat monochromatic editorial broadsheet on warm Bone paper; zero accent hues, zero shadows or gradients, `0px` corners everywhere; invisible UI chrome relying strictly on typography, `1px` hairline rules, and whitespace.
- brand: Invent fictional brand name, product, and English copy; never use "Adopt", its logo, trademarks, or product names.

## TOKENS
- light: `--color-bone:#f4f1ec` (`--bg-primary`, flat canvas, never pure white); `--color-carbon:#1e1e1e` (`--text-primary`, `--border-default`, all text and rules); `--color-ash:#8c8c8c` (`--text-secondary`, timestamps, metadata, copyright only; never body/headings); `--color-lampblack:#000000` (hard hover borders on outlined controls); use `#fefefe` instead of `#ffffff` where near-white needed.
- dark: Warm dark canvas `#1a1815` with light Bone ink `#f4f1ec` and monochrome rules, preserving contrast pairings.
- shape: max-width `~1200px`; `50px` horizontal padding; section gaps `80-140px`; 3-col content grid w/ `~40px` gutters; spacing scale `--spacing-7:7px`, `--spacing-12:12px`, `--spacing-23:23px`, `--spacing-50:50px`, `--spacing-70:70px`, `--spacing-80:80px`, `--spacing-140:140px`; `--radius-sm/md/lg:0px` on every element; `--shadow-sm/md:none`.
- motion: Optional subtle `translateY(-2px)` on type-only blocks; `transition: var(--transition-normal)` respecting `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `Cormorant Garamond` Light condensed (sub for ITC Garamond; alt `EB Garamond`), weight `300`, lh `0.90-0.92`, tracking `-0.02em`. `--font-base`: `Inter` (sub for PPNeueMontreal; alt `Neue Haas Grotesk`/`General Sans`), weight `500` body max (`600` short column labels only), lh `1.33`, tracking `0.01em`.
- scale: `--text-body-sm:14px` (section headers `01-04+` weight 500); `--text-heading-sm:18px` (body 500 / column labels 600); `--text-display:80px`; `--text-display-lg:130px` (display range `80-130px`).
- icons: Google Material Symbols/Icons only; type-only by default (no icons, illustrations, or imagery unless replacing a partner name with a logo).

## COMPONENT OVERRIDES
- btn: Outlined Ghost only: transparent bg, `1px solid #1e1e1e`, Inter `18px/500`, tracking `0.01em`, pad `12px 24px`, radius `0px`, no fill/shadow; hover border darkens to `#000000`.
- card: Type-only editorial blocks: no background, no border, no shadow; bold label + body copy only.
- other: Section Headers: two-digit index (`01`-`04+`) + title in `14px/500` `#1e1e1e` (`0.01em` tracking) with full-content-width `1px solid #1e1e1e` hairline rule directly below (rules only under section labels, never decorative/mid-section). Inputs/modals/tags: `0px` radius. Edit-mode constraint: if modifying existing markup, do not add new HTML tags/DOM nodes or JS helpers; stop and ask if structural changes are needed.

## SECTIONS
- header: Minimal monochrome top row on `#f4f1ec` with brand name, links, theme toggle.
- hero: Left-aligned dense serif display block (`80-130px`, weight `300`, lh `0.90-0.92`) + grotesque `18px/500` subline + outlined ghost CTA (`1px #1e1e1e`, `0px` radius).
- features: Numbered section header (`01` + `1px` rule) + 3 type-only columns (`~40px` gutter, `18px/600` label + 1-2 lines body, zero card borders).
- how_it_works: Numbered section header (`02` + `1px` rule) + 3 numbered editorial steps.
- testimonials: Numbered section header (`03` + `1px` rule) + editorial quotes in serif.
- pricing: Numbered section header (`04` + `1px` rule) + 3 tiers as outlined `1px` ghost blocks (no fills, `0px` radius).
- faq: Accordion with `1px` hairline rules.
- cta: Serif display headline + outlined ghost button.
- footer: Three-cell row (brand, link, copyright in `#8c8c8c` Ash).

## DO / DONT
- do: Enforce strict monochrome (`#f4f1ec`, `#1e1e1e`, `#8c8c8c`, `#000000`); keep `0px` radius and zero elevation everywhere; place `1px` rules solely beneath numbered section labels; cap body weight at `500` (`600` short labels only).
- dont: Never add chromatic colors, gradients, box shadows, filled buttons, or bordered feature cards; never use `#8c8c8c` for body or headings; never add icons/illustrations/photos by default; never insert decorative mid-section rules.
