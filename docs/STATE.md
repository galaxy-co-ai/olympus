# STATE

Verified: 2026-12-08 (read `git log --oneline -25` on `origin/main` at `789b31f`, `gh pr list -R
galaxy-co-ai/olympus --state all`, `package.json`, and the routes, components and `lib/` on
`main`. Nothing was run: no build, no dev server, no request to the deployed site.)

## Next action

Not known from the repo. The owner's plan is the build order in `OLYMPUS_CONSTITUTION.md` section
IV, which marks steps 1 and 2 (foundation, shell) done and nothing after. The code has moved past
that list (see below), and the Games it tracks ran February 6 to 22, 2026, so which remaining
steps still matter is the owner's decision. Ask before starting feature work.

## In flight

| Item | State | Evidence |
| ---- | ----- | -------- |
| Open pull requests | None. The repo has never had a pull request | `gh pr list --state all` returns nothing |
| Feature work | Idle since 2026-02-09 (`ca78bdc`, scrollbar fix in the shell) | `git log` |
| Housekeeping | MIT license and a new README added 2026-12-01 | `c0c3852`, `789b31f` |

## Build order against the code

| Step | In the code today |
| ---- | ----------------- |
| 3. Home dashboard | Replaced by a video showcase with athlete ticker (`7a285c8`, `021af74`). `FeaturedHighlight`, `EventFeed` and the rolodex timeline remain in `components/home/` |
| 4. Sport cards | `/sports` and `/sports/[sport]` exist, on static data |
| 5. Schedule | `/schedule` exists with day selector, filters and timezone |
| 6. Medal tracker | `/medals` exists with `MedalTable`; no charts |
| 7. Data viz | Not started |
| 8. Search to Perplexity | Not started. Command palette runs on local Fuse.js only |
| 9. AI layer | Not started. No API routes, no Anthropic SDK |
| 10. Polish | 15 country themes are in `app/globals.css`; Konami easter egg exists |

`/countries`, `/venues` and `/theme` are short pages of about 30 lines each.

## Known gaps (verified in code, not scheduled)

- The sidebar links to `/highlights`; no such route exists.
- `/stories` is cut from scope but its page, `components/story/` and two nav references remain.
- Hardcoded hex colors remain in `components/ui/button.tsx`, `components/schedule/FilterBar.tsx`
  and the two Olympic rings components, against the semantic-token rule.
- `README.md` describes an editorial experience and `npm` on port 3000; `CLAUDE.md` says the
  opposite on both. `INDEX.md` still describes the old home page.
- No tests, no typecheck script, no formatter. `pnpm lint` and `pnpm build` are the only checks.
