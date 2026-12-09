# Olympus reference

Moved out of `CLAUDE.md` on 2026-12-08 so it is not loaded into every session. The shell diagram,
directory map and plain route list are in `INDEX.md`; the design system is in
`OLYMPUS_CONSTITUTION.md`. This file holds only what neither of those has. Corrections made during
the move are marked "Corrected".

## Key Shell Files

```
components/shell/
  WorkspaceShell.tsx      # CSS Grid container + responsive
  TopBar.tsx              # Breadcrumb + search + controls
  Sidebar.tsx             # Collapsible nav, layoutId active pill
  CenterStage.tsx         # Content viewport with route transitions
  RightDrawer.tsx         # 2-tab drawer (Schedule/Medals)
  Mobile*.tsx             # Mobile overlay, bottom sheet
lib/stores/shell-store.ts # Zustand (sidebar, drawer, search state)
```

## Keyboard Shortcuts

- `⌘K` / `Ctrl+K`: Command palette
- `⌘B` / `Ctrl+B`: Toggle sidebar
- `⌘\` / `Ctrl+\`: Toggle drawer

Corrected: `⌘.` / `Ctrl+.` also toggles the drawer (`lib/hooks/useShellShortcuts.ts`).

## Routes

| Route | Purpose | Priority |
|-------|---------|----------|
| `/` | Dashboard home: live events, today's schedule, medal snapshot | **High** |
| `/sports` | Sport card grid: 16 sports, live/next/complete status | **High** |
| `/schedule` | Day-by-day schedule with filters | **High** |
| `/medals` | Medal tracker leaderboard + data viz | **High** |
| `/countries` | Country profiles | Medium |
| `/venues` | Venue explorer | Medium |
| `/theme` | Design system showcase (portfolio piece) | Low |

Corrected: the old text said the `/stories` route was removed. Editorial storytelling is cut from
scope, but `app/stories/page.tsx` and `components/story/` are still in the repo, and `/stories` is
still listed in `lib/search/searchIndex.ts` and `components/shell/MobileTopBar.tsx`.

Corrected: `/` now renders the video showcase (`components/showcase/`), not the dashboard panels
described in the table. See `docs/STATE.md`.

## Planned environment variables

Named in the old `CLAUDE.md` as required. Only `NEXT_PUBLIC_APP_URL` is read by the code today;
the other three belong to the data and AI plan in constitution section VII.D, which lists the full
set.

- `FIRECRAWL_API_KEY`
- `PERPLEXITY_API_KEY`
- `ANTHROPIC_API_KEY`
- `NEXT_PUBLIC_APP_URL`
