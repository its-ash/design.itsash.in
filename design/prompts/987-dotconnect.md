# THEME: (dot)connect Swiss Engineering Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Swiss-engineering canvas; warm off-white stage, near-black ink, single ember-orange accent, extreme display typography, soft radii, hairline border-driven elevation where text is the hero
- brand: fictional brand, product, and copy; NEVER use "(dot)connect", its logo, trademarks, or product names

## TOKENS
- light: `--color-bone-canvas: #fcfbf8` (page bg, avoid pure white; `#fefefe` only where near-white needed); `--color-charcoal-ink: #001011` (primary text/action); `--color-smoke-veil: #0f1e1f` (secondary text); `--color-ash-layer: #ededea` (elevated surfaces); `--color-mist-border: #c1c4c2` (1px hairlines); `--color-ember: #fd5321` (single accent CTA per viewport); `--color-signal-blue: #007aff` (ghost/outlined only); semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; seamless bg/text switching with paired light/dark contrast
- shape: base `8px`, scale `8/16/24/32/48/64/72/80/96/160`; max-width `1200px`; section gap `96px`; card padding `24px` (`32px` offer cards); element gap `24px`; radii: cards `20px`, images `20px`, buttons `24px`, links `44px`, pills `48px` (`44-48px`), badges `8px` (never mix); `--radius-sm/md/lg`, `--shadow-sm/md` (focus/elevation only, no card shadows/glows), `--spacing-gap`, `--z-dropdown/modal/toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card hover `translateY(-2px)`; btn active `scale(0.97)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Google Fonts `Inter` (substituting `AeonikPro`), weights `400`, `500`; enable OpenType `"dlig" on, "ss02" on, "ss08" on` on all text
- scale: `--text-caption` (`16px` / `1.5` / `+0.16px`), `--text-body` (`18px` / `1.4` / `+0.18px`), `--text-subheading` (`24px` / `1.4` / `-0.29px`), `--text-heading-sm` (`32px` / `1.1` / `-0.38px`), `--text-heading` (`36px` / `1.1` / `-0.72px`), `--text-heading-lg` (`72px` / `0.9` / `-1.8px`), `--text-display` (`101px` / `0.8` / `-2.53px`); size stops `16/18/21/24/32/36/72/101px`; tracking `-0.025em` (`72-101px`), `-0.012em` (`32-36px`), `+0.010em` (`16-18px`)
- icons: Google Material Symbols (`1.5-2px` monoline stroke); `24px` circular arrow icon in offer cards; zero inline SVGs or local files

## COMPONENT OVERRIDES
- btn: `24px` radius (`44-48px` pill links); Ember (`#fd5321`) reserved for header + key conversion (max 1 CTA per viewport); dark `#001011` Arrow Pill Button for inline "more" actions; Signal Blue (`#007aff`) ghost/outlined only
- card: `20px` radius, `1px` `#c1c4c2` hairline border, `--bg-secondary` (`#ededea`) surface, no drop shadow; offer card (`32px` padding, `24px` title + `24px` circular arrow icon, `18px` body)
- other: numbered section headers with label + parenthetical count + `1px` hairline divider

## SECTIONS
- header: sticky bar, no bg/border; left `19px` logo; center links (`about`, `offer`, `brainpower`, `stories`, `team`, `philosophy`, `16px`, `24px` gap); right `#fd5321` Ember CTA
- hero: full-width `#fcfbf8` canvas, `120px` vertical padding, centered text max `900px`; headline `72-101px` weight `400-500` (`-0.025em` tracking, `0.8-0.9` leading); subtext `18px` max `60ch`; centered arrow pill CTA; text is the hero
- features: 3 offer cards in 2-col grid (`20px` radius, `1px` border, `32px` padding, `24px` title + `24px` circular arrow icon, `18px` body)
- how_it_works: 3 steps; section header with numbered label + parenthetical count + hairline divider
- testimonials: quote cards with author
- pricing: 3 tiers
- faq: accordion-style questions
- cta: centered headline + single `#fd5321` Ember CTA
- footer: secondary links

## DO / DONT
- do: `#fd5321` Ember for max 1 CTA per viewport; `-0.025em` tracking at `72px+`, `+0.010em` at body; strict radii (`20px` cards, `24px` buttons, `44-48px` pills); `96px` section gaps; dark Arrow Pill Button for inline actions; enable `dlig`, `ss02`, `ss08`; `1px` `#c1c4c2` hairlines instead of shadows; left-align body (only display headlines centered); `1.5-2px` monoline icons
- dont: no shadows, gradients, glows, or blur; no filled blue (`#007aff` ghost/outlined only); no body text `<16px` or `>21px`; never mix radii or naming conventions
