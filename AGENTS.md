# DFNS Solutions

Rules for AI agents and people adding a solution demo to this repository. This repository is **public**: everything committed here can be read by anyone.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md`.

## Scope

These rules apply to **new** solution demos. Existing demos keep their current look. Do not restyle them unless their owner asks.

## Web UI: follow the DFNS design system

When a new demo has a web UI, build it with the DFNS design system (repo `dfns/dfns-design-system`, DFNS staff only), so it looks and moves like dfns.co:

- **Colors, spacing, radii, shadows and type sizes:** take them from the design system's `tokens/` folder (entry: `tokens/index.css`). Copy the token CSS into the demo and use the variables. Never hardcode a value that exists as a token, and prefer semantic tokens such as `--base-primary` over base scales.
- **Logos:** use the SVGs from `assets/logos/`. Do not redraw or recolor them.
- **Icons:** Heroicons v2, solid style only.
- **Components:** if the design system has a component (Button, Badge, CTA, Input), match it instead of designing a new one.
- If two sources disagree on a value, the design-system `tokens/` folder wins.

## Look and feel

- **Light mode is the default.** Page background Steel 100 `#F0F1F4` (`--background-base`), cards white (`--background-bw`). Support dark mode too, with the design-system `.dark` values.
- **Headings:** weight 300 (Light). Big titles use two tones: one part in Ultra Purple 700, the rest in Cold Grey 700 at weight 400.
- **Primary button:** 36px high, 14px text at weight 500, 12px corner radius, Ultra Purple 800 background (`--base-primary`), Ultra Purple 700 on hover, with the arrow-swap hover from the design system's `components/buttons/Button.jsx`.

## Motion

The design system has no motion tokens yet, so use these values:

- Hovers and buttons: `300ms cubic-bezier(.4, .36, 0, 1)`.
- Things that appear or slide in: `cubic-bezier(.16, 1, .3, 1)`.
- Keep durations between 150ms and 450ms.
- Turn animations off under `@media (prefers-reduced-motion: reduce)`.

These values should move into the design system's `tokens/` later. The design-system owner decides when.

## Fonts are licensed: never commit them

Suisse Intl is a licensed font and must not be committed to this repository or bundled in a demo. Use the same font stacks as dfns.co and the design system:

```css
font-family: 'Suisse Intl', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
/* code and addresses */
font-family: 'Roboto Mono', ui-monospace, monospace;
```

Staff who have Suisse Intl installed see the brand font, and everyone else gets the system font.

## Copy

- Write "onchain", not "on-chain".
- The product is "Vault", with a capital V.
- Avoid "platform", except in DFNS's own category name.

## Public repository

- Never name a client in code, comments, sample data, screenshots or commit messages. Use "a client" or a made-up company name.
- Use testnets and placeholder values only. Never commit API keys, private keys, tokens, org IDs from a real customer, or `.env` files. Commit a `.env.example` with variable names and empty values.
- Do not copy internal-only files from the design system (for example confidential specs or anything outside `tokens/`, `assets/logos/` and `assets/icons/`) into this repository.
