# Olympus

Hub for following the 2026 Milan Cortina Winter Olympics. Data-first, scannable. Think Linear/Arc
workspace, not a magazine or blog. **It is NOT** an editorial site, a news feed or a scroll
storytelling experience: every screen exists to help users track what is happening in the Games.
Keep this file at 60 lines or fewer.

- **Start every session with `docs/STATE.md`.** It says what is built and what is only planned.
- **Design system and product spec:** `OLYMPUS_CONSTITUTION.md` (1,500 lines, read the section
  you need). I: Rauno's enforced quality bar. II.3: three-tier country theming. II.4: sport
  cards. II.5: data viz. II.6: schedule. III: code standards. IV: build order. VII: data and AI.
- **Shell layout, directories, routes:** `INDEX.md`. Shell files, keyboard shortcuts and route
  priorities: `docs/architecture.md`.
- **Shared permissions** are in `.claude/settings.json`. Personal ones go in
  `.claude/settings.local.json`, which is not committed.

## Rules

- **All colors go through semantic tokens.** No hardcoded hex in components. Three tiers: Olympus
  base palette, semantic tokens, country accents, all in `app/globals.css`.
- **Theme switching is instant.** No transitions on theme change (Rauno's rule,
  `disableTransitionOnChange`).
- **`tabular-nums` on all numbers.** Focus rings via `box-shadow`, not outline. Hover states behind
  `@media (hover: hover)`. Touch targets at least 44px. `prefers-reduced-motion` respected
  everywhere.
- **No story or editorial components.** Scroll storytelling is cut from scope. Do not extend
  `app/stories/` or `components/story/`.
- **Home is functional and data-dense, not a cinematic hero.** `components/hero/` is legacy.

## Traps

- **Port 3011.** `pnpm dev` uses it; `pnpm start` and the README's `localhost:3000` do not.
- **Tailwind v4** uses the `@theme inline` block in `app/globals.css`, not `theme.extend` in a
  config file.
- **next-themes uses `attribute="data-theme"`**, not a class, to match the CSS.
- **Country accents are CSS only:** `data-country` on `:root`, no React re-renders. Codes are ISO
  3166-1 alpha-3 lowercase (`usa`, `nor`, `jpn`).
- **Inter loads through `next/font`.** Use the `--font-inter` CSS variable.
- **The shell never unmounts.** Routes swap inside CenterStage only, and CenterStage owns the
  route transition (`app/template.tsx` passes children straight through).
- **CenterStage steals scroll.** An inner container needs an explicit `height` (not only `max-h`)
  plus `overflow-y-auto` to scroll by itself.
- **`useRolodex` curves are inverted.** `scrollYProgress` with `['start end', 'end start']` maps
  edges to 0 and 1 and center to 0.5. Output arrays give edges the max values (1.0) and center the
  min values (0.88 / 0.15). Counterintuitive but correct.
- **All data is static** (`lib/data/`). The Firecrawl, Perplexity and Claude layers in
  constitution section VII are a plan: no API routes, SDKs or keys exist yet. The only env var the
  code reads is `NEXT_PUBLIC_APP_URL`.
- **Docs lag the code.** `INDEX.md` and the constitution describe the home page as
  FeaturedHighlight plus EventFeed; `app/page.tsx` renders `VideoShowcase`. The README pitches an
  editorial experience, which this file overrules. Trust the code, then this file.
