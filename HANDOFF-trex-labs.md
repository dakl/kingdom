# Handoff: T-Rex Labs theme for Kingdom

_Written by Claude Code (an AI agent) at the end of a session on 2026-11-27, for the next agent._

This file is a summary to start from. It is not a design doc. Delete it before the work is merged.

## Goal

Daniel wanted the look of [t-rexlabs.com](https://t-rexlabs.com/) (Kingdom's own marketing site) in the Kingdom app, with whimsy and easter eggs. In order, he asked for:

1. The site's theme in the app, with whimsy, fun and easter eggs.
2. The watercolor splashes behind headings ("I love them").
3. The site's crew art, scenes and sounds.
4. A fix for "the whole feel is a little off": the map art matched the site, but the rest of the UI did not. He approved a new `storybook` chrome style that makes the app look like the site.
5. Now: park the work in his fork. It **needs cleanup** before it is ready.

## Where everything is

| What | Where |
|---|---|
| Upstream repo | `T-RexLabs/kingdom` (owner Simon Bethdavid, not Daniel) |
| Daniel's fork | `dakl/kingdom` |
| Work branch | `trex-labs-theme` in the fork, 4 commits on top of `origin/main` at `4479e39` |
| Upstream PR | [T-RexLabs/kingdom#66](https://github.com/T-RexLabs/kingdom/pull/66) (open, from `dakl:trex-labs-theme`) |
| This file | branch `trex-labs-handoff` in the fork, one commit on top of `trex-labs-theme`, so the PR stays clean |
| Local checkout | worktree `~/code/kingdom-trex` (main checkout `~/code/kingdom`) |
| Local test server | `~/code/kingdom-trex/kd-sandbox/trex`, `bin/kd summon` on port **8797**, may still be running |

Commits on `trex-labs-theme`:

1. `70559d3` feat(theme): add the T-Rex Labs built-in theme
2. `7ffe277` feat(web): add watercolor, paper and Rexie easter eggs to Ludicrous Mode
3. `cfdfc58` feat: add the T-Rex Labs crew art, scenes and ship sounds
4. `4bef1f4` feat(theme): add storybook chrome and optional action tokens

## What was built

### 1. T-Rex Labs built-in theme

- File: `contracts/theme/builtin/t-rex-labs.json`, version `1.0.0`.
- Colors: Nautilus's cream and teal ink, plus a deep brass accent `#7a5c1e`. The accent passes 4.5:1 as link text. All tokens come from the Go resolver's `derivePalette`.
- Fonts: Instrument Serif and DM Sans.
- `ornamentation: "ludicrous"`, `chrome: "storybook"`.
- Optional `action.*` tokens give gold buttons (`#e3ac42`, ink label and border `#0b1c20`).
- Nautical crew names and playful lore, and joke copy, e.g. "A captain with very short arms".
- Role portraits for 12 roles (the dinosaur crew from the site). Captain, Bridge and Resilience have no art.
- Artwork slots: `overview` is the day sky, `planningEmpty` the chart scroll. `agentBackdrop` was dropped, because it repeated on all 14 agent cards.
- Assets: `contracts/theme/builtin/assets/t-rex-labs/*.avif`.
- Registered in `theme.schema.json` (base enum), `web/src/theme/contract.ts` and `docs/themes.md`.
- Built-in revision tests now read one pinned map, `builtinRevisions` in `internal/theme/workstation_test.go`, holding version and digest per theme. The T-Rex Labs digest there must be updated whenever the manifest or its assets change.

### 2. Ludicrous Mode whimsy (app code, any `ludicrous` theme)

- **Watercolor washes** behind `.ui-page-content h1` and `.theme-preview-heading`. They are SVG masks in `web/public/wash-stroke.svg` and `wash-splash.svg`, tinted from tokens with relative oklch color. CSS is in `web/src/theme/ornamentation.css`.
- **Paper grain:** `web/public/paper-grain.svg`. Storybook replaces it with the site's paper.
- **Time-of-day sky** in the Rexie band (sun, dawn, dusk, moon and stars): `web/src/components/ludicrous-regalia.tsx`.
- **Easter eggs:**
  - Poke Rexie in the band for a rotating quip.
  - Five quick pokes, or typing `rawr`, makes Rexie roar.
  - The Konami code sends a parade: the ship sails across, followed by marching Rexies.
  - The console shows an ASCII greeting.
  - Logic: `web/src/components/rexie.ts` (tested in `rexie.test.ts`) and `rexie-mischief.tsx`, mounted in `main.tsx`.
  - Keys typed into fields are ignored.
- **Ship sounds,** opt-in: a speaker toggle in the band, off by default, stored in `localStorage` (`kingdom.rexie.sound`). Clips: `creak-short` (poke), `foghorn` (roar, cut at 2.6 s), `bell` and `gulls-flyby` (parade, and turning sound on). Files: `web/public/sounds/*.m4a`. Code: `web/src/components/rexie-sound.ts`, tested.
- Interaction CSS: `web/src/theme/ludicrous-interactions.css`. Reduced motion keeps static states, and forced colors hides the decoration.

### 3. Storybook chrome and action tokens (contract change)

- **Schema:** `surfaces.chrome` gains `"storybook"`, next to `flat` and `classic`. Optional tokens `action.base`, `action.hover`, `action.foreground` and `action.border` are added but not required. Contracts were regenerated with `make contracts-generate` (OpenAPI, `internal/apigen/types.gen.go`, `web/src/api/schema.ts`).
- **Resolver:** never adds the action tokens, so the five existing built-ins keep their digests; `internal/theme/action_tokens_test.go` enforces this. `colors.go` contrast warnings check them only when they are set.
- **Browser:** `web/src/theme/presentation.ts` sets `--theme-action-*` on every presentation boundary. When a theme has no action tokens, the fallbacks are the accent tokens (and `text.primary` for the border), so a preview never inherits the surrounding theme's color. The default button variant (`web/src/components/ui/button-variants.ts`) uses `bg-action`, mapped in `web/src/index.css`.
- **Styles:** `web/src/theme/storybook-theme.css`, imported last in `index.css` on purpose, because its selectors must win ties with the Ludicrous rules:
  - pill buttons with ink outlines
  - `.ui-card`, `.ui-inset-panel` and `.ui-form-panel` drawn as a brass top rule, with no box or shadow
  - the site's paper, blended with `soft-light` at 372px. It is greyscale and looks like grey stone without the blend.
  - sage washes
  - with `ludicrous`: a painted seascape replaces the mountain band, built from CSS background images in `web/public/storybook/`. Rexie gets an island, and the flat sun is hidden.
- **Ornamentation:** the Ludicrous frames, heading shadow and header diamond skip `[data-chrome="storybook"]`, in `ornamentation.css`.
- **Hook class:** the planning start form got `ui-form-panel`, in `planning-session-index-page.tsx`.
- **Preview cards:** sample buttons let storybook set their shape, in `theme-preview-card.tsx`.
- **Docs:** `contracts/theme/README.md` and `docs/themes.md`.

## Art and sound provenance

All raster art and sounds were downloaded from the **built** site at t-rexlabs.com, because its source repo is not public. Daniel approved the download. The site and Kingdom belong to the same org, and the PR says where the files came from. The maintainers may want to swap in their originals.

- Theme assets (AVIF): 12 crew portraits, `day`, `chart-scroll`.
- `web/public/ship/`: ship layers.
- `web/public/storybook/`: sea pieces and paper.
- `web/public/sounds/`: 4 clips.

The site also has 43 more sound clips, a kraken, sea props, sky backdrops and a mini-game at `/off-the-map/` ("Rexie Ahoy"). None of these are used yet.

## How to verify locally

- **Upstream `main` does not build.** `web/src/features/runs/run-execution-presentation.test.ts:22` passes an invalid `status: "paused"`, so `tsc -b` fails. Daniel's main checkout `~/code/kingdom` has an uncommitted one-line fix that drops it. To build, apply it temporarily, then revert:

  ```sh
  git -C ~/code/kingdom diff web/src/features/runs/run-execution-presentation.test.ts | git apply
  make build
  git checkout -- web/src/features/runs/run-execution-presentation.test.ts
  ```

- Use `make build` (output `bin/kd`), **not** `make install`, which would overwrite Daniel's `~/go/bin/kd`.
- Run the server from `kd-sandbox/trex` (already `kd init`-ed):

  ```sh
  ../../bin/kd summon stop
  ../../bin/kd summon -d --port 8797
  ```

  Never use port 8080 (repo rule).
- The theme choice is per browser and pinned to the exact revision digest. Every manifest or asset change makes the saved choice "unavailable", so choose T-Rex Labs again under Appearance after each change.
- Tests:

  ```sh
  go test ./internal/theme ./internal/api
  cd web && corepack pnpm exec vitest run && corepack pnpm exec eslint --max-warnings 0 .
  ```

  Last run: web 1266 tests pass. Go passes except `TestCanonicalRoleDescriptionsMatchReadme` in `internal/state`, which **also fails on clean `origin/main`**: the README no longer has the role descriptions it parses.

## Cleanup and open items

Daniel said it needs cleanup but did not list specifics. Known candidates:

1. **Squash or reorder commits.** Commit 2 adds Ludicrous whimsy, commit 4 then re-styles much of it under storybook. The digest pin changed in three commits.
2. **PR description** (#66) has grown by appending sections. Rewrite it to describe the final state.
3. **Planning page** has its own layout without `.ui-page-content`, so it gets no paper texture.
4. **Storybook only restyles `.ui-card`, `.ui-inset-panel` and `.ui-form-panel`.** Other raw bordered panels (about 12 files use `rounded-xl border … bg-surface`) still look like boxes. Decide whether to add hook classes or accept it.
5. **Agent cards** keep their inner padding under storybook, so text is indented from the brass rule. The site's text sits flush with the rule.
6. **Sea markup** is in `LudicrousRegalia` for every theme and hidden unless storybook plus ludicrous. It is cheap (CSS backgrounds), but someone may prefer rendering it conditionally.
7. **Speech bubble and sound toggle positions** are tuned for desktop. At about 375px the quip bubble can overlap Rexie.
8. **Wash animation** sometimes isn't visible in a screenshot right after load (mask images still loading). It looks fine after a second.
9. **The Rexie in the logo is not clickable.** Only the Rexie in the band reacts. Daniel tried the logo first on the default theme, where the easter eggs are off by design (gated on `ludicrous`). The open option was to also make the logo Rexie poke-able in ludicrous themes.
10. **Unused site assets** (kraken, sea props, more sounds, sky variants) could become more easter eggs.
11. **The two failures on upstream `main`** (web build and README test) belong in a separate PR. Daniel was asked and has not answered.
12. **Version:** T-Rex Labs is `1.0.0` and unreleased, so changing it in place is fine until merged. After merge, a content change needs a version bump.

## Conventions to keep

- Repo rules are in `AGENTS.md`: semantic commits, Title Case for labels and buttons, plan before large changes, verify in the browser through `kd summon`.
- Themes carry no CSS or code. Whimsy is app-owned and gated on `data-ornamentation` and `data-chrome`.
- Decoration must never cover a control or take its pointer. Rexie and the sound toggle are the band's only targets.
- Run the theme and API tests after changing a manifest. The digest pin in `internal/theme/workstation_test.go` must be updated deliberately.
