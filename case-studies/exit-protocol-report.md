# Exit_ProtocoL Engineering Fact Report

## 0. Chrome Brief (paste-ready)

Paste-ready text is below. It has no commit hashes, file paths, or code names on purpose. Proof for every number is in the Metrics bank (section 13).

**Project:** Exit_ProtocoL, team strategy game, i.c.stars Cycle 60, November to December 2026

### Project description, short (limit 300 characters)
Exit_ProtocoL is a 7-level team strategy game. I turned a teammate's 844-line prototype into a tested rules engine with 42 classes (29 written by me) and built its online multiplayer server.

### Project description, medium (limit 1,000 characters)
Exit_ProtocoL is a 7-level browser strategy game built by an i.c.stars team. I started from a teammate's 844-line prototype. Before changing code, I tested the game's balance with 1,286,400 simulated games. I then rebuilt the prototype in 14 steps into separate rule classes, with save and load and exact, repeatable test runs. Later I built the online multiplayer: a cloud game server that holds the one true copy of each game, plus a thin client so the screens did not need a rewrite. I directed AI coding agents one step per session and reviewed every result. All 32 automated checks and 431 browser checks pass.

### Project description, long (limit 2,000 characters)
Exit_ProtocoL is a 7-level browser strategy game built by an i.c.stars Cycle 60 team. Players pick a hidden work style, manage five stats and a shared resource, and try to graduate. A teammate created the concept, the art, and an 844-line prototype that mixed rules and screens in one file.

My work started with the numbers. I built Monte Carlo simulations in Python and ran 1,286,400 games across 1,800 level orders and 96 rule combinations to balance three player types. A later check of 12,000 games showed a 2.3-point gap between types, inside the 1 to 3 point goal.

I then rebuilt the prototype in 14 steps. Rules moved into 25 classes, and the main file dropped from 844 to 568 lines. An automated safety check ran after every step. I added full save and load (8,271 saved game actions verified) and a seeded random number generator, so any test run repeats exactly. A second 14-step cleanup moved all game decisions out of the screen code, and 3 guard tests now block code that breaks that rule.

I built Level 2, rebuilt a teammate's Level 3 design in the new structure, and brought teammates' levels and audio into the game. For online play I built a cloud game server on Base44 that holds each game and sends every player the same state, plus a thin client so the screens did not need a rewrite. When a build tool renamed classes and crashed the live server, I traced the cause, fixed it, and added a test that plays a full game with all 42 class names scrambled.

I wrote 295 of the project's 369 commits by directing AI coding agents (Claude Code and Antigravity) one step per session. I wrote each prompt, reviewed each result, and approved each merge.

### Resume bullets (strongest first)
1. [Solo] Accomplished a balanced three-player-type game economy, measured by 1,286,400 simulated games across 1,800 level orders and 96 rule combinations and a 2.3-point gap between types against a 1 to 3 point goal, by building Monte Carlo simulations in Python before refactoring the code.
2. [Solo] Accomplished a modular rules engine from a teammate's 844-line prototype, measured by 25 classes in 19 files and a main file cut to 568 lines, by running a 14-step refactor with an automated safety check after every step.
3. [Solo] Accomplished online multiplayer without rewriting the game screens, measured by 21 of 21 server checks and 18 of 18 online checks passing, by building a cloud game server on Base44 and a thin client that forwards each player's actions to it.
4. [Solo] Accomplished exact, repeatable game runs, measured by 8,271 saved and restored game actions and zero unseeded random calls in the rules, by adding full save and load and a seeded random number generator.
5. [Solo] Accomplished a safety net for a growing team codebase, measured by 32 of 32 automated checks and 431 of 431 browser checks passing, by building regression tests and 3 guard tests that block code that breaks the design.
6. [Solo] Accomplished a fix for a live server crash, measured by 8 of 8 checks passing on a build with all 42 class names scrambled, by tracing the crash to a build tool that renamed classes and adding a test that plays a full game on the scrambled build.
7. [Solo] Accomplished 295 of a 369-commit team project, measured by every change passing the automated checks before merge, by directing AI coding agents (Claude Code and Antigravity) one step per session, writing each prompt, reviewing each result, and approving each merge.
8. [Team] Accomplished a complete 7-level game with audio, measured by 42 rule classes (29 written by me) and 28 screen files, by building Level 2, rebuilding a teammate's Level 3 design in the new structure, and integrating teammates' levels and audio.

### How this fits each target role
- Management consulting: I took a fast-moving team project, settled the rules in writing before building, broke the work into small checked steps, and used simulation data to choose between options.
- Consultative sales: I explained technical trade-offs to teammates in plain language, wrote rule changes up for team review, and coordinated teammates and AI agents toward one shipped product.
- Business analysis: I turned a prototype into a single written source of truth for the rules, modeled what the game must save, and tested decisions with 1,286,400 simulated games before building them.

### Skills (LinkedIn names)
- Object-Oriented Design: rebuilt the prototype into 25 rule classes.
- Refactoring: two 14-step cleanups with a safety check after each step.
- Software Testing: 32 automated checks and 431 browser checks.
- Regression Testing: fixed-seed baselines catch any change in results.
- JavaScript: the rules engine, server, and client.
- Python: the balance simulations.
- Monte Carlo Simulation: 1,286,400 simulated games.
- Data Analysis: balance gaps measured and tuned across player types.
- Game Design: player types, economy, and level rules.
- WebSockets: real-time link between players and the game server.
- Cloud Deployment: game server and site deployed on Base44.
- Git: 295 commits, branches, and pull requests.
- Technical Documentation: the rules file and step plans agents work from.
- AI-Assisted Development: directed Claude Code and Antigravity one step per session.
- Project Management: step plans, checks, and team merges under deadline.

### Do not claim
- The game concept, art, and original prototype (Myia Mack).
- Level 1 Fallout Shelter, Levels 4 to 7, and the Level 3 design (Hannah Ziegler). Ben rebuilt Level 3's code only.
- The music and sound effects (Kamouyon Vinson).
- Parked or unfinished items: per-player view privacy, shared walking, reconnect handling.
- A live game link. None is kept.
- AI agent use comes from Ben's own account. Git does not record it.

---

## 1. Header

- **Primary repository:** `C:\Users\shcop\projects\exit-protocol` (`origin`: `myiamack/exit-protocol`, `backup`: `bcoppage-IC/Exit_ProtocoL`)
- **Precursor repository:** `C:\Users\shcop\projects\performance_review` (early balance simulations and design proposals, Nov 5 to Nov 8, 2026; 8 commits)
- **Active branch audited:** `origin/base44-setup` (checked out locally on `base44-setup` at the same commit)
- **Main branch tip:** `origin/main` at `83258e76198ceca926cbf247167ff68193f016b3` (2026-12-01 02:14:20 -0600, "Merge pull request #8 from bcoppage-IC/balance-grad-26")
- **Branch distance (`origin/main` vs `origin/base44-setup`):** `origin/base44-setup` is **71 commits ahead** and **0 commits behind** `origin/main` (`git rev-list --count origin/main..origin/base44-setup` = `71`; `git rev-list --count origin/base44-setup..origin/main` = `0`)
- **Report date:** 2026-12-08
- **Snapshots measured:**
  - **BEFORE:** `e77504b79e8bdb816aa1be9a3b336b81daa91385` (2026-11-12 10:48:19 -0600, `main`/`ben-ooad` lineage). Chosen per rule: parent of `ffb6a73afa7d0dc4a3ff30728b4f49add2a154f5` (2026-11-13 08:51:26 -0600), the first commit returned by `git log --all --reverse --diff-filter=A -- rules/`. Main game file at this commit: `game.js` (identical to the initial prototype commit `b3bf137d855e1db134fa5702e6a8ca03caba30bd`, 2026-11-08 21:14:20 -0600; commits `49682d1` and `e77504b` added only `Tests/v2_balance/`).
  - **AFTER REFACTOR:** `862d9fadadbb10bb0eab509adc49b39f3456eebf` (2026-11-17 08:09:19 -0600, final commit on branch `ben-ooad`, "CLAUDE.md: record v1 multiplayer lobby decisions"). Candidate commits that could also fit:
    1. `82c3cc22eaf696d371b8f92226b96115d343f32d` (2026-11-16 22:39:08 -0600, "Refactor step 14: attrs returns a copy, remove unused setters, timer returns a copy", 132 commits).
    2. `bfa22893bfb67806c98a50f77ad113f410cd32f5` (2026-11-16 23:30:49 -0600, "Add OOAD analysis; screen test turns ghosts off before the Breakout Room check", 135 commits).
    3. `862d9fadadbb10bb0eab509adc49b39f3456eebf` (2026-11-17 08:09:19 -0600, tip of `ben-ooad`, 136 commits). **Used here** because it is the final commit on `ben-ooad` on Nov 17, 2026 before PR #1 merged.
    4. `9912e3463e35893e027f7a60f9258a1f66bb4eb1` (2026-11-17 08:39:44 -0600, "Merge pull request #1 from bcoppage-IC/ben-ooad", 137 commits). Its file tree is 100% identical to `862d9fa` (`git diff --stat 862d9fa 9912e34` is empty). Between `82c3cc2` and `862d9fa`, zero files in `rules/` or screen files changed (only docs and 2 lines in `Tests/check_screens.js`).
  - **NOW:** `20b868b158c5eda9fc18437c177212df7eb17368` (2026-12-07 14:03:47 -0600, tip of `origin/base44-setup`, "Graduation total 23").
- **Counting method:** All snapshot metrics were measured without checking out old commits using one Node.js script saved outside both repos at `C:\Users\shcop\projects\metrics-tmp\count.js`, reading trees with `git ls-tree -r --name-only <hash>` and blobs with `git show <hash>:<path>`. Line counts count newline bytes (`0x0a`), plus 1 if the file is non-empty and its last byte is not a newline (`0x0a`); empty files count as 0 lines. Blank lines are included. `Measure-Object -Line` was not used. Class declarations, class line ranges, class methods, top-level functions, and `Math.random(` calls were parsed using a JavaScript tokenizer in `count.js` that skips line comments, block comments, string literals, template literals, and regular expression literals.

---

## 2. Plain Summary

Exit_ProtocoL is a browser-based digital board game built for the i.c.stars Cycle 60 cohort. Players create Pixel Intern characters on Floor 60, choose a hidden work style (Cooperative, Independent, or Contrarian), and play through seven themed review levels while managing five attributes, hearts, gifts, accusations, sabotage, and team switches to reach Graduation Total 23 (`rules/PathTracker.js:4`, `20b868b`) or a secret path. Myia Mack created the game concept, art direction, Pixel Intern sprite engine, Floor 60 map, and original single-file prototype (`b3bf137`, Nov 8, 2026). Ben Coppage designed the rules and points economy, built the Python balance simulations, refactored Myia's prototype into a modular object-oriented rules engine with automated tests and save/load support, rebuilt Levels 2 and 3, led the screen-state cleanup, and built the Base44 multiplayer actor and client proxy. Hannah Ziegler designed Level 3 (The Mirror: Presentation Day) and designed and built Levels 4 to 7, the replacement Level 1 (Fallout Shelter), and the Dec 6-7 Kimi follow-up commits (`8a5d6ae`, `cdff5e2`, `8d67bf6`, `f43a1ba`, `d7a72ff`) `[Team, Hannah Ziegler]` using Kimi (`Kimi <kimi@moonshot.ai>`), while teammate Kamouyon Vinson (K. Vinson) created the music, sound effects, and `sound.js`. Work spanned from Nov 5, 2026 (first simulation commit in `performance_review`) and Nov 8, 2026 (first commit in `exit-protocol`) through Dec 7, 2026 (tip of `origin/base44-setup`, 369 commits total).

---

## 3. Before / After / Now Table

| Measure | BEFORE (`e77504b`, 2026-11-12) | AFTER REFACTOR (`862d9fa`, 2026-11-17) | NOW (`20b868b`, 2026-12-07) |
|---|---|---|---|
| Rule files in `rules/` (excl. `rules.bundle.js`) | 0 files (0 lines) | 21 `.js` files (19 class files + `bots.js` + `index.js`) + `package.json` = 22 files; 2,654 JS lines | 37 `.js` files (27 class files + 8 data files + `bots.js` + `index.js`) + `package.json` = 38 files; 12,025 JS lines |
| Generated bundle `rules/rules.bundle.js` | Not present | 1 file, 2,666 lines | 1 file, 12,039 lines |
| Classes in `rules/` | 0 (0 base, 0 subclasses) | 25 (19 base, 6 subclasses) | 42 (30 base, 12 subclasses) |
| Methods across `rules/` classes | 0 | 385 | 1,119 |
| Main game file (`game.js`) lines | 844 | 568 | 718 |
| Top-level functions in `game.js` | 84 inside outer IIFE (65 `function` decls + 19 function vars) | 85 top-level (54 `function` decls + 31 function vars; no IIFE) | 90 top-level (61 `function` decls + 29 function vars; no IIFE) |
| Screen and view `.js` files (excl. `net-client.js`, `net-config.js`) | 1 file (`game.js`), 844 lines | 7 files, 1,390 lines | 28 files, 6,023 lines |
| Content-as-data `.js` files | 0 | 0 | 8 in `rules/` (995 lines) + `game-content.js` (214 lines) = 9 files (1,209 lines) |
| Authorship of snapshot | Original prototype (`b3bf137`, Nov 8) authored by Myia Mack (`game.js` untouched at `e77504b`); Ben Coppage added only `Tests/v2_balance/` (`49682d1`, `e77504b`, Nov 12) | Refactor commits authored by Ben Coppage (`ffb6a73` to `862d9fa`) | Team codebase: Ben Coppage (295 + 5 PR merges), Kimi (`[Team, Hannah Ziegler]`, 68), Myia Mack (1), plus Kamouyon Vinson audio (2 co-authored ports) |
| Test files (`Tests/check_*.js`) | No JavaScript tests; a Python balance simulation (`Tests/v2_balance`) already existed (22 Python/JSON files by Ben Coppage) | 9 (`Tests/check_*.js`), 7 baseline `.txt` files, 1 `sim_v2.py` | 37 (`Tests/check_*.js`), 25 baseline `.txt` files, 1 `sim_v2.py` |
| Checks in `TESTS` in `tools/baseline.js` | 0 (`tools/baseline.js` absent) | 8 (7 snapshot + `check_bundle`) | 32 (22 snapshot + 10 `NO_SNAPSHOT`, incl. 3 guards) |
| Automated guard checks | 0 | 0 | 3 (`check_screen_rules`, `check_rules_guard`, `check_rules_class_guard`) |
| `npm` scripts in `package.json` | 0 (`package.json` absent) | 4 (`build`, `baseline`, `test`, `test:screens`) | 8 (`build`, `build:actor`, `build:site`, `baseline`, `test`, `test:balance`, `test:bundle`, `test:screens`) |
| Save and load (`Game.toJSON` / `fromJSON`) | None | Yes (12 classes with `toJSON`, 9 with `fromJSON`, `check_save.js` present) | Yes (29 classes with `toJSON`, 27 with `fromJSON`, `check_save.js`: 8,271 saves across 20 games) |
| Seeded `Rng` (`rules/Rng.js`) | None (browser); Python `random.Random` in `sim_v2.py` | Yes (`Rng.seeded`, `getState`/`setState`) | Yes (`Rng.seeded`, `getState`/`setState`) |
| `Math.random()` calls in `rules/` (excl. bundle) | 0 (no `rules/`) | 1 (`Rng.randomSeed()` only; 0 in gameplay) | 1 (`Rng.randomSeed()` only; 0 in gameplay) |
| `Math.random()` calls in screen files | 15 (0 marked `// cosmetic-ok`) | 14 (0 marked `// cosmetic-ok`) | 16 (16 marked `// cosmetic-ok`; 0 unmarked) |
| `Math.random()` calls in network files | 0 (no network files) | 0 | 1 (`net-client.js` fallback client ID when `crypto.randomUUID` absent) |
| Playable levels in browser (and trial classes) | Level 1 only (inline SOP in `game.js`) | Level 1 in browser (`SopTrial`); L2-L4 `AutoTrial`, L5-L6 `JudgedTrial` (on `pages/vote-test.html`), L7 `null` | All 7 levels playable: L1 `FalloutShelterTrial`, L2 `SplitBriefTrial`, L3 `MirrorTrial`, L4 `GeekWeekTrial`, L5 `BlindBuildTrial`, L6 `BugBashTrial`, L7 `GauntletTrial` (`JudgedTrial` and `AutoTrial` retained) |
| Multiplayer (Base44 actor and client proxy) | None | None | Present: `base44/actors/game/entry.ts` (53 lines), `server.js` (1,010 lines), `rules.bundle.js` (12,039 lines), `base44/config.jsonc` (7 lines), `net-client.js` (555 lines), `net-config.js` (6 lines), `tools/build-actor.js` (15 lines), `tools/build-site.js` (107 lines) |
| Total commits up to snapshot | 3 | 136 (`9912e34` merge = 137) | 369 |
| Contributors up to snapshot (unique git author names) | 2 (`Ben Coppage`, `Myia Mack`) | 2 (`Ben Coppage`, `Myia Mack`) | 4 git author identities (`Ben Coppage`, `bcoppage-IC`, `Kimi`, `Myia Mack`; 3 distinct people/agents since `bcoppage-IC` is Ben's GitHub merge account, plus off-branch/co-authored work by Hannah Ziegler and Kamouyon Vinson) |

### Screen and View Files List Across Snapshots

- **BEFORE (1 file, 844 lines):** `game.js` (844).
- **AFTER REFACTOR (7 files, 1,390 lines):** `game.js` (568), `world-map.js` (262), `pages/vote-test.js` (222), `pixel-art.js` (162), `attendance-view.js` (86), `board.js` (52), `fullscreen-view.js` (38).
- **NOW (28 files, 6,023 lines):** `mirror-view.js` (1,177), `game.js` (718), `mirror-dance-view.js` (461), `blindbuild-view.js` (400), `splitbrief-view.js` (301), `shelter-view.js` (272), `gauntlet-view.js` (266), `exit-cutscenes.js` (240), `geekweek-view.js` (225), `world-map.js` (219), `game-content.js` (214), `bugbash-view.js` (192), `pixel-art.js` (184), `trial-registry.js` (151), `pages/vote-test.js` (147), `judged-view.js` (138), `gauntlet-puzzles-view.js` (113), `attendance-view.js` (104), `switch-view.js` (94), `sound.js` (79), `online-state-sig.js` (52), `sabotage-view.js` (50), `board.js` (47), `stats-view.js` (40), `fullscreen-view.js` (38), `hud-view.js` (37), `effects.js` (33), `gift-view.js` (31).

### Data Files at NOW (9 files, 1,209 lines)

- In `rules/` (8 files, 995 lines): `rules/mirrorData.js` (225), `rules/gauntletBanks.js` (198), `rules/bugBashData.js` (174), `rules/level4Data.js` (134), `rules/level1Data.js` (115), `rules/gauntletData.js` (60), `rules/scenarios.js` (58), `rules/blindBuildData.js` (31).
- In screens (1 file, 214 lines): `game-content.js` (214) holds display text tables (`BRIEFINGS`, `LEVEL_HINTS`, `FAC`, `FAC_BY_LEVEL`, `ADMIN_LINES`, `HOST_LINES`, `ROLE_BRIEF`, `TYPE_TEXT`).

---

## 4. Check of Ben's Table

Checked against BEFORE (`e77504b`) and AFTER REFACTOR (`862d9fa`).

### Row-by-Row Verification

| Row | Claim (Before -> After) | Verdict | Evidence (Command and Result) |
|---|---|---|---|
| **Rule code** | `Mixed into one file` -> `19 rule files, about 25 classes` | **Before: CONFIRMED. After: CORRECTED (exact count).** | `node C:\Users\shcop\projects\metrics-tmp\count.js`: At `e77504b`, `rules/` does not exist and all browser rule logic lives inside `game.js` (844 lines). At `862d9fa`, `rules/` has **19 class files** plus `bots.js`, `index.js`, and `package.json` (**21 `.js` source files**, 22 non-bundle files, 2,654 JS lines, plus generated `rules.bundle.js` at 2,666 lines) and **exactly 25 classes** (19 base + 6 subclasses). |
| **Main file** | `844 lines, rules and screens together` -> `568 lines, screens only` | **Line counts: CONFIRMED. "screens only": CORRECTED.** | `node C:\Users\shcop\projects\metrics-tmp\count.js` and `(git show e77504b:game.js \| Measure-Object).Count`: `game.js` is exactly **844 lines** at `e77504b` and **568 lines** at `862d9fa`. However, `docs/screen-state-plan.md` and `docs/screen-state-audit.md` document that `game.js` at `862d9fa` still held some non-pure-screen items (`shuffle()` with `Math.random()`, `S.found` anomalies, `shownScore()`, `S.pay`/`S.acc`/`S.gw` round copies, direct `EP.Bots.answer` call, and `localStorage`), which were later cleaned up in Nov 22-24 screen-state cleanup. |
| **Tests** | `None` -> `8 test suites plus a baseline check` | **Before: CORRECTED. After: CORRECTED.** | `git ls-tree -r --name-only e77504b` and `git log e77504b -- Tests/v2_balance/`: No JavaScript tests (`Tests/check_*.js`), but a Python balance simulation (`Tests/v2_balance`, 22 Python/JSON files) already existed, authored by Ben Coppage on Nov 12, 2026 (`49682d1`, `e77504b`) following his Nov 5, 2026 simulation in `performance_review` (`be0181d`). (At Myia Mack's initial prototype commit `b3bf137` on Nov 8, `Tests/` did not exist.) At `862d9fa`, `Tests/` has **9 JS test files**: `tools/baseline.js` runs **8 checks** (`npm test`: 7 snapshot-compared + `check_bundle`), and `Tests/check_screens.js` is a **9th suite** run via `npm run test:screens`. |
| **Save and load** | `None` -> `Full game state, at any step` | **Before: CONFIRMED. After: CONFIRMED (with one minor caveat).** | `node C:\Users\shcop\projects\metrics-tmp\count.js`: `Game.toJSON`/`fromJSON` absent at `e77504b`; present at `862d9fa` across 12 classes (`Game`, `Player`, `Attributes`, `PlayerStatus`, `PathTracker`, `Wallet`, `Team`, `Round`, `Timer`, `Trial`, `SopTrial`, `JudgedTrial`), verified at every step and passed deadline by `Tests/check_save.js`. Caveat: at `862d9fa`, discovered anomalies (`S.found`) still lived in `game.js` until moved to `Player` on Nov 23 (Step 9). |
| **Repeat a test run** | `Not possible` -> `Exact, using a fixed random seed` | **Before: CONFIRMED (browser). After: CONFIRMED (rules), CORRECTED (1 screen call left).** | `count.js`: At `e77504b`, `game.js` has 15 unseeded `Math.random()` calls including gameplay sabotage catch roll (`Math.random() < .35`) and `shuffle()` (Python `sim_v2.py` already used `random.Random(seed)`). At `862d9fa`, `rules/Rng.js` makes all rule tests and `tools/baseline.js` exact with a fixed seed (0 gameplay `Math.random()` in `rules/`); `game.js` still had 1 gameplay-adjacent `Math.random()` in `shuffle()` (SOP card pile order) until Step 12 on Nov 24. |

### Corrected Before / After Table

| Measure | Before (`e77504b`, Nov 12; `game.js` authored by Myia Mack in `b3bf137`, `Tests/v2_balance/` added by Ben Coppage) | After Refactor (`862d9fa`, Nov 17; authored by Ben Coppage) |
|---|---|---|
| Rule code | Mixed into `game.js` (0 files in `rules/`, 0 classes) | 19 class files (21 `.js` files total in `rules/` excl. bundle, 2,654 lines), exactly 25 classes |
| Main file (`game.js`) | 844 lines (rules, art, map, and screens together; authored by Myia Mack in `b3bf137`, untouched at `e77504b`) | 568 lines (core rules, art, and map moved out; some screen-state leaks remained until Nov 24) |
| Tests | No JavaScript tests; a Python balance simulation (`Tests/v2_balance`) already existed | 9 JS test suites (8 run by `npm test` via `tools/baseline.js` + 1 jsdom suite `check_screens.js`) |
| Save and load | None | `Game.toJSON`/`fromJSON` covers full rules state at every step (UI anomaly flags moved into `Player` Nov 23) |
| Repeat a test run | Not possible in JS (`game.js` used 15 unseeded `Math.random()` calls) | Exact for all rule tests via seeded `Rng`; 1 unseeded `shuffle()` remained in `game.js` until Nov 24 |

### Extended Before / After / Now Table

| Measure | Before (`e77504b`, Nov 12; `game.js` by Myia Mack in `b3bf137`, `Tests/v2_balance` by Ben Coppage) | After Refactor (`862d9fa`, Nov 17) | Now (`20b868b`, Dec 7) |
|---|---|---|---|
| Rule code | Mixed into `game.js` (0 files in `rules/`, 0 classes) | 19 class files (21 `.js` files excl. bundle, 2,654 lines), 25 classes (385 methods) | 27 class files + 8 data files + `bots.js` + `index.js` (37 `.js` files excl. bundle, 12,025 lines), 42 classes (1,119 methods) |
| Main file (`game.js`) | 844 lines (rules, art, map, screens in 1 file; Myia Mack `b3bf137`) | 568 lines (7 screen files, 1,390 lines total) | 718 lines (28 screen/view files, 6,023 lines total; thin screen layer) |
| Tests | No JavaScript tests; a Python balance simulation (`Tests/v2_balance`) already existed | 9 JS test files (8 checks in `npm test` + `check_screens.js`) | 37 JS test files (32 checks in `npm test` incl. 3 automated guards + `check_screens.js` + `check_bundle_scramble.js` + 3 balance suites) |
| Save and load | None | `Game.toJSON`/`fromJSON` (12 classes) + `check_save.js` | Full game and mid-trial state across all 7 levels and Ready Check (29 classes with `toJSON`, 8,271 action saves + 87 deadline saves verified) |
| Repeat a test run | Not possible in JS (15 unseeded `Math.random()`) | Exact for all rules via seeded `Rng`; 14 `Math.random()` in screens | Exact across all rules and screens: 0 gameplay `Math.random()` in `rules/` (1 in `Rng.randomSeed()`), 16/16 screen calls cosmetic and tagged `// cosmetic-ok` |

---

## 5. Architecture

### Hybrid Design

Exit_ProtocoL uses an object-oriented rules engine with a thin screen layer and content kept as data:

- **Rules engine (`rules/*.js`):** 37 ES module `.js` files (12,025 lines, zero DOM or browser calls) compiled by `tools/build-rules.js` into a plain-script bundle (`rules/rules.bundle.js`, global `EP`) so the game runs from `file://`, static web hosting, Node.js tests, and the Base44 actor runtime.
- **Thin screen layer (28 `.js` files, 6,023 lines):** Screen files draw HTML/SVG, capture user input, and call `Game` methods. They hold only local UI state (open panels, typed drafts, scroll, focus, cosmetic animation) and never mutate rule objects directly, enforced by `Tests/check_screen_rules.js`.
- **Content as plain data (9 `.js` files, 1,209 lines):** Scenario cards, puzzle banks, shelter grids, timer constants, and screen copy live in plain data modules (`rules/level1Data.js`, `rules/scenarios.js`, `rules/mirrorData.js`, `rules/level4Data.js`, `rules/blindBuildData.js`, `rules/bugBashData.js`, `rules/gauntletData.js`, `rules/gauntletBanks.js`, and `game-content.js`) separated from class logic.

### Complete Class List at NOW (`20b868b`)

Total: **42 classes** (30 base classes, 12 subclasses), **1,119 methods**.

#### Base Classes (30)

| Class | File | Lines | Methods | One-Line Purpose |
|---|---|---:|---:|---|
| `Accusation` | `rules/Accusation.js` | 34 | 2 | Validates and resolves once-per-round teammate accusations, Focus saves, and Auditor credit. |
| `Attendance` | `rules/Attendance.js` | 86 | 9 | Tracks idle and "Still there?" popup timers per player and computes next check-in deadlines. |
| `Attributes` | `rules/Attributes.js` | 139 | 25 | Owns a player's 5 attributes, stat ability rolls, trial cost payment, heart cover, gift routing, and reboot. |
| `BadgeBarcodePuzzle` | `rules/Level7Puzzles.js` | 47 | 13 | Level 7 Reception puzzle that generates a seeded letter-to-bar keycard and checks decoded words. |
| `CharacterType` | `rules/CharacterType.js` | 41 | 16 | Abstract base defining default work-style caps, gift costs, permissions, and second-path hooks. |
| `DanceCrew` | `rules/MirrorParts.js` | 829 | 46 | Private `#dance` helper for `MirrorTrial` owning rhythm charts, colored note judging, and averaged boosts. |
| `EavesdropPuzzle` | `rules/Level7Puzzles.js` | 65 | 17 | Level 7 Kitchen puzzle that flashes 4 seeded tech words on `Game`'s clock and validates recall. |
| `Economy` | `rules/Economy.js` | 107 | 9 | Handles trial cost collection, Stats Update earnings, draft/lock point placement, Cash Out, and auto-placement. |
| `EscapeLoopPuzzle` | `rules/Level7Puzzles.js` | 52 | 13 | Level 7 High Tea puzzle that navigates a 10-box decision flowchart and awards the keycard. |
| `FinishLinePuzzle` | `rules/Level7Puzzles.js` | 39 | 14 | Level 7 All Skate puzzle that checks a 4-team ordering against paired true/false statements. |
| `Game` | `rules/Game.js` | 2,341 | 215 | Single front desk enforcing step order, timers, Ready Check, attendance, trials, views, and `toJSON`/`fromJSON`. |
| `Gift` | `rules/Gift.js` | 77 | 8 | Validates and resolves teammate gifts, Collaboration discounts, Independent refusals, refunds, and Lifeline credit. |
| `Hearts` | `rules/Hearts.js` | 26 | 11 | Encapsulates a player's heart count (`#n`, start 3, cap 3) with controlled mutation methods. |
| `MirrorLobby` | `rules/MirrorParts.js` | 280 | 26 | Private `#lobby` helper for `MirrorTrial` owning signal-grab connects, misses, bot times, and doors-close lockouts. |
| `PathTracker` | `rules/PathTracker.js` | 69 | 13 | Tracks second-path progress, checks graduation totals/floors, and locks final endings. |
| `PlaceholderPuzzle` | `rules/Level7Parts.js` | 33 | 10 | Simple registered Level 7 puzzle kept so older Gauntlet saves continue to load. |
| `Player` | `rules/Player.js` | 240 | 87 | Facade for one intern owning public `Hearts`, 4 private parts, look, anomalies, round flags, and attendance times. |
| `PlayerStatus` | `rules/PlayerStatus.js` | 51 | 17 | Tracks glitch count, idle state, pending attendance glitch, At risk calculation, and board status labels. |
| `ReadyCheck` | `rules/ReadyCheck.js` | 20 | 7 | Stores the active untimed-step key and the set of player IDs who clicked Ready. |
| `Rng` | `rules/Rng.js` | 18 | 3 | Creates saveable mulberry32 seeded random number functions with `getState()` and `setState()`. |
| `Round` | `rules/Round.js` | 93 | 19 | Holds the 7-level table, step index, round action logs, trial reference, and delegates round actions. |
| `Sabotage` | `rules/Sabotage.js` | 36 | 4 | Validates and applies Contrarian sabotage heart costs and Composure-shielded attribute drain. |
| `SetupCrew` | `rules/MirrorParts.js` | 1,466 | 89 | Private `#setup` helper for `MirrorTrial` running all 5 parallel setup steps, deadlines, penalties, and wrap-up. |
| `SoftenMessagePuzzle` | `rules/Level7Puzzles.js` | 69 | 11 | Level 7 Wellness Room puzzle requiring players to spot harsh phrases and select calm replacements. |
| `Team` | `rules/Team.js` | 77 | 11 | Holds team members, round win state, trial wins, and seeded player/bot team dealing (`Team.deal`). |
| `Timer` | `rules/Timer.js` | 61 | 10 | Tracks step deadlines on an injected clock, closes expired phases in chronological order, and saves state. |
| `Trial` | `rules/Trial.js` | 122 | 14 | Abstract trial base providing top-half winner math, light attribute influence, tie sorting, and subclass registry. |
| `Vote` | `rules/Vote.js` | 71 | 7 | Collects top-3 other-team ballots and computes normalized Initiative-weighted team tallies for judged trials. |
| `Wallet` | `rules/Wallet.js` | 91 | 20 | Manages earned points, placement drafts, Skim count, Cash Out count, and point room checks. |
| `WipedBoardPuzzle` | `rules/Level7Puzzles.js` | 53 | 12 | Level 7 Breakout Room puzzle matching 6 of 8 word labels to faint letter-length hints with a unique solution. |

#### Subclasses (12)

| Class | Parent | File | Lines | Methods | One-Line Purpose |
|---|---|---|---:|---:|---|
| `Cooperative` | `CharacterType` | `rules/CharacterType.js` | 7 | 2 | Configures Cooperative bonuses (Collaboration, Composure), Initiative penalty, Lifeline path, and Empathy. |
| `Independent` | `CharacterType` | `rules/CharacterType.js` | 10 | 5 | Configures Independent bonuses (Focus, Grit), higher gift cost, gift refusal, Cash Out, and Auditor path. |
| `Contrarian` | `CharacterType` | `rules/CharacterType.js` | 8 | 3 | Configures Contrarian bonuses (Initiative, Grit), Composure penalty, sabotage permission, Skim, and Exploit path. |
| `FalloutShelterTrial` | `Trial` | `rules/Level1Parts.js` | 235 | 33 | Runs Level 1 Fallout Shelter (120 s grid bag-packing puzzle, decoy scoring, seeded bot plans). |
| `SplitBriefTrial` | `Trial` | `rules/Trial.js` | 298 | 40 | Runs Level 2 Split Brief (180 s private cards, team notes, 2-slot board, 90 s Ghosted Teammate twist). |
| `MirrorTrial` | `Trial` | `rules/Trial.js` | 727 | 103 | Coordinates Level 3 Presentation Day across private `#lobby`, `#setup`, and `#dance` parts. |
| `GeekWeekTrial` | `Trial` | `rules/Level4Parts.js` | 193 | 27 | Runs Level 4 Geek Week (180 s seeded SQL keyword fill-in puzzle queue with Skip and mistake tie-break). |
| `BlindBuildTrial` | `Trial` | `rules/Level5Parts.js` | 444 | 38 | Runs Level 5 Blind Build (150 s client hints, builder sliders, 90 s change-of-mind twist, distance scoring). |
| `BugBashTrial` | `Trial` | `rules/Level6Parts.js` | 251 | 33 | Runs Level 6 Bug Bash (150 s 5-puzzle find-and-fix series across HTML, CSS, Python, and JavaScript). |
| `GauntletTrial` | `Trial` | `rules/Level7Parts.js` | 510 | 60 | Runs Level 7 Graduation Gauntlet (600 s 6-room puzzle run, settle/skip economy, JV/B wild cards, buzzer, ghosts). |
| `JudgedTrial` | `Trial` | `rules/Trial.js` | 111 | 16 | Retired writing-and-vote trial kept for tests, `pages/vote-test.html`, and old saves. |
| `AutoTrial` | `Trial` | `rules/Trial.js` | 3 | 1 | Fallback trial scoring random 0-7 plus light attribute influence for levels without a mini-game. |

*(Note: `rules/bots.js` exports a plain object `Bots`, not a class; 542 lines at NOW, 184 lines at AFTER REFACTOR.)*

### 5 Largest Classes (AFTER REFACTOR vs NOW)

- **AFTER REFACTOR (`862d9fa`) by method count:** 1. `Player` (82 methods, 214 lines), 2. `Game` (69 methods, 534 lines), 3. `Attributes` (25 methods, 136 lines), 4. `Wallet` (20 methods, 91 lines), 5. `Round` (18 methods, 89 lines).
- **AFTER REFACTOR (`862d9fa`) by lines:** 1. `Game` (534 lines, 69 methods), 2. `Player` (214 lines, 82 methods), 3. `Attributes` (136 lines, 25 methods), 4. `JudgedTrial` (111 lines, 16 methods), 5. `Trial` (104 lines, 13 methods).
- **NOW (`20b868b`) by method count:** 1. `Game` (215 methods, 2,341 lines), 2. `MirrorTrial` (103 methods, 727 lines), 3. `SetupCrew` (89 methods, 1,466 lines), 4. `Player` (87 methods, 240 lines), 5. `GauntletTrial` (60 methods, 510 lines).
- **NOW (`20b868b`) by lines:** 1. `Game` (2,341 lines, 215 methods), 2. `SetupCrew` (1,466 lines, 89 methods), 3. `DanceCrew` (829 lines, 46 methods), 4. `MirrorTrial` (727 lines, 103 methods), 5. `GauntletTrial` (510 lines, 60 methods).

### Design Patterns Present in Code

1. **Facade (single front desk):** `Game` (`rules/Game.js`) hides step enforcement, timers, attendance, economy, round records, and all 7 trials behind one entry point for screens and the Base44 actor.
2. **Composition with private parts:** `Player` (`rules/Player.js`) owns `#attributes`, `#status`, `#pathTracker`, and `#wallet` privately, and `MirrorTrial` (`rules/Trial.js`) owns `#lobby`, `#setup`, and `#dance` (`rules/MirrorParts.js`) privately.
3. **Template Method:** `Trial.run(round, teams)` (`rules/Trial.js`) defines the shared winner-marking and ranking flow while each subclass (`FalloutShelterTrial`, `SplitBriefTrial`, `MirrorTrial`, `GeekWeekTrial`, `BlindBuildTrial`, `BugBashTrial`, `GauntletTrial`, `JudgedTrial`, `AutoTrial`) overrides `rank()`.
4. **Strategy / Polymorphic Flyweight:** `CharacterType` (`rules/CharacterType.js`) replaces string type checks with shared singleton subclasses (`Cooperative`, `Independent`, `Contrarian`) answering polymorphic methods (`canSabotage()`, `giftCost()`, `hasEmpathy()`, `hasCashOut()`, `hasSkim()`).
5. **Plugin Registry / Factory:** `Trial.register(kind, C, name)` and `Trial.forRound()` (`rules/Trial.js`), plus `GauntletTrial.registerPuzzle(kind, Class)` (`rules/Level7Parts.js`), let new level trials and Level 7 room puzzles register without circular imports.
6. **Dependency Injection (clock and RNG):** `Game` (`rules/Game.js`) and `Timer` (`rules/Timer.js`) take an injected `clock` function and seeded `Rng` (`rules/Rng.js`) so tests can jump time instantaneously and replay identical games.
7. **Observer / Lifecycle Hooks:** `Game` exposes `hooks` (`onStart`, `onVoteStart`, `onTick`, `onTickTo`, `beforeClose`, `onGift`, `onFastForward`, `onReadyCheck`) so `Bots` (`rules/bots.js`) plugs in without `Game` importing `Bots`.
8. **Memento / Plain-Data Serialization:** `toJSON()` and `fromJSON()` across 29 rule classes (plus `Rng` `getState`/`setState`) serialize full game state and deadline timestamps as plain JSON so the Base44 actor can sleep and resume cleanly.
9. **Deadlines Stored as Data:** `Timer` (`rules/Timer.js`) and trial deadlines (`SplitBriefTrial.twistDeadline`, `BlindBuildTrial.endsAt`, `SetupCrew`/`DanceCrew` timestamps, `Attendance.nextDeadline`) store target timestamps in ms rather than decrementing counters, so late wake-ups catch up accurately.
10. **Proxy (Client Network Layer):** `net-client.js` wraps the read-only local `Game` mirror in a JavaScript `Proxy` that intercepts state-changing calls, sends `{ t: "act", m, a }` over WebSockets, and rebuilds the mirror from server snapshots.

---

## 6. Testing and Quality

### `npm` Scripts in `package.json` (NOW)

| Command | Script | What It Proves |
|---|---|---|
| `npm run build` | `node tools/build-rules.js` | Joins all ES modules listed in `rules/index.js` into `rules/rules.bundle.js` (global `EP`). |
| `npm run build:actor` | `node tools/build-actor.js` | Rebuilds `rules/rules.bundle.js` and copies it to `base44/actors/game/rules.bundle.js`. |
| `npm run build:site` | `npm run build && node tools/build-site.js` | Rebuilds the bundle and copies static frontend files into `dist/` for Base44 site deploy. |
| `npm test` | `node tools/baseline.js check` | Runs all 32 checks listed in `TESTS` in `tools/baseline.js` (22 snapshot-compared + 10 pass/fail checks including the 3 guards, `check_bundle`, `check_next_wake`, and `check_actor`). |
| `npm run test:bundle` | `node Tests/check_bundle_scramble.js` | Scrambles all 42 class names (`Game` -> `Game_x`) in the actor bundle, plays a full 7-level game (4 human seats + 12 bots) with mid-trial save/load at every level, and proves normal and scrambled states match identically. |
| `npm run test:screens` | `node Tests/check_screens.js` | Runs 41 jsdom browser flows across all 7 levels, replay timers, Floor 60 map, Ready Check, team switch, attendance popups, online client behavior, and `pages/vote-test.html`. |
| `npm run test:balance` | `node Tests/check_balance.js && node Tests/check_cheese.js && node Tests/check_teams.js` | Runs the 3 standing balance and exploit simulation checks (information only; never blocks a step). |
| `npm run baseline` | `node tools/baseline.js save` | Saves new fixed-seed baseline outputs to `Tests/baseline/*.txt` (run only after explaining any diff to Ben). |

### Part 4 Test Results on NOW (`20b868b`)

Tests were run in a clean detached worktree at `C:\Users\shcop\projects\metrics-tmp\now` (because `exit-protocol` contained an untracked `history.txt`), after `npm install` (63 packages, 2 s). The worktree was removed after testing.

| Command | Result | Pass / Fail Counts | Elapsed Time | Notes |
|---|---|---|---:|---|
| `npm test` | **PASS** (exit 0) | **32 passed, 0 failed** | 19.44 s | All 32 checks in `tools/baseline.js` passed against baselines and guards. |
| `npm run test:bundle` | **PASS** (exit 0) | **8 passed, 0 failed** | 2.57 s (1.74 s internal) | Renamed 42 classes; ran all 7 real trials (L1: 20, L2: 11, L3: 112, L4: 62, L5: 200, L6: 41, L7: 188 human actions), 7 mid-trial saves, 16/16 endings, and caught a planted `52c7bcc` regression. |
| `npm run test:screens` (run 1) | **FAIL** (exit 1) | **429 passed, 2 failed** | 212.39 s | Only failures were the known flaky `attendance-view.js 1s mouse-move throttle` check and its cascading `no console errors` check (documented in `CLAUDE.md` line 127). |
| `npm run test:screens` (run 2, rerun per `CLAUDE.md`) | **PASS** (exit 0) | **431 passed, 0 failed** | 202.62 s | Zero console errors across all 41 test runs. |

### How the Baseline Check Proves Fixed-Seed Repeatability

Each snapshot test in `tools/baseline.js` starts its game engine with a fixed integer seed passed to `Rng.seeded(seed)` (for example, `SEED = 1` in `check_balance.js`, fixed seeds in `check_save.js` and `check_steps.js`) and uses a fake clock where needed. When `npm run baseline` ran previously, `tools/baseline.js` saved the exact printed output of each test (every score, graduation rate, save count, and assertion line) to `Tests/baseline/<name>.txt`. On every `npm test`, `tools/baseline.js check` re-runs each test, strips only wall-clock runtime lines (`Full run time: ...` and trailing `(... s)`), and compares the new output line-by-line against the saved `.txt` file. If a single random draw, rule calculation, or tie-break shifts, the diff fails immediately.

### Automated Guard Checks

1. **`Tests/check_screen_rules.js`** (added `86342f7`, Nov 24): Scans all root `.js` and `pages/*.js` files (excluding `net-client.js`) and fails if any screen file has:
   - `R1`: `Math.random()` without `// cosmetic-ok` on the same line.
   - `R2`: `Date.now()` or `new Date`.
   - `R3`: `setTimeout`, `setInterval`, or `requestAnimationFrame` touching `G.`, `EP.`, `trial.`, or mutating game objects (except the 2 named allowlisted page-clock `setInterval` loops in `game.js` and `pages/vote-test.js`).
   - `R4`: Direct writes to `G.*`, `ME.*`, `MYTEAM.*`, `trial.*`, `round.*`, direct `G.round.trial.*()`, `.cast()`, `ME.placePoints()`, or `EP.Bots.*` outside named bootstrap allowlist entries.
   - `R5`: `localStorage` or `sessionStorage` outside the prototype-only `protoNameStore` helper in `game.js`.
   - Includes 8 in-memory self-proof checks confirming bad samples fail and good samples pass.
2. **`Tests/check_rules_guard.js`** (added `4ca564f`, Nov 25): Scans all `rules/*.js` files (excluding `rules.bundle.js`) and fails on:
   - `R1`: `Math.random`, `Date.now`, `new Date`, `document.`, `window.`, `setTimeout`, or `setInterval` outside 8 exact-line pre-existing injector/seed allowlist entries (and fails if any allowlist entry goes stale).
   - `R2`: Any `import` or `export` not matching `tools/build-rules.js`'s single-line format.
   - Includes 8 in-memory self-proof checks.
3. **`Tests/check_rules_class_guard.js`** (added `f08ef18`, Dec 6): Scans all `rules/*.js` files (excluding `rules.bundle.js`) to prevent regressions of the `52c7bcc` Base44 bundler class-rename crash. Blocks any new unguarded `instanceof` (built-ins `Set`/`Map`/`Array`/`Error`/`Date`/`RegExp` and guarded `Trial.X && expr instanceof Trial.X` auto-pass), `.constructor.name`, `.constructor ===/!==`, or `<Capitalized>.name`. Tracks exact counts for 61 pre-existing allowlist entries (64 live lines) and includes 11 in-memory self-proof checks.

### Balance Simulation and `performance_review`

- **`C:\Users\shcop\projects\performance_review` (8 commits, Nov 5 to Nov 8, 2026, all authored by Ben Coppage `[Solo]`):** Precursor design and simulation repo containing `sim/exit_protocol_sim.py` (275 lines, standard-library Python simulation running 24 combinations x 1,000 games = **24,000 games** per default run testing configurable rules in `CFG`: attributes, backup/hearts, sabotage, accusations, gifts, reboot, and bot spending strategies), `sim/tune_sim.py`, `sim/run_package.py`, Ben's Word proposals (`Character_Proposal_Exit_Protocol*.docx`, `Economy_Fix_Proposal_Exit_Protocol.docx`, `Rules_and_Testing_Exit_Protocol*.docx`), an early class diagram (`Class_Diagram_Exit_ProtocoL-2026-11-09-031108.png`), and Myia's `Exit_ProtocoL_Prototype_Package/`.
- **`Tests/v2_balance/sim_v2.py` (265 lines) and study scripts (authored by Ben Coppage `[Solo]` on Nov 12, 2026 in `49682d1` and `e77504b`):** Standalone Python rules v2 Monte Carlo simulation (`random.Random(seed)`, 16 players in 4 teams of 4 across 6 rounds + Round 7). Measures overall graduation rate, per-type graduation and any-win rates (targeting a 1 to 3 percentage point type gap across Cooperative, Independent, and Contrarian), second-path completion, glitch/Stuck rates, Contrarian catch rate, and sabotage-victim graduation. Across its 5 study scripts, it ran **1,286,400 simulated games**: `search.py` (1,800 level orders x 2 settings x 200 games = 720,000), `verify.py` (top 24 orders x 4 settings x 1,500 games = 144,000), `grid.py` (96 rule combinations x 4 settings x 600 games = 230,400), `gen_data.py` (23 jobs x 4 settings x 2,000 games = 184,000), and `diag.py` (2 configs x 2 settings x 2,000 games = 8,000). Its bot behavior rates became the reference spec for `rules/bots.js`.
- **JavaScript balance checks (`npm run test:balance`):**
  - `Tests/check_balance.js`: Runs **2,000 seeded games per setting** across 3 headcounts (16, 20, 24 players) and 2 spending modes (typical, aware) = **12,000 games total**. Checks win-rate type gap against the 1 to 3 percentage point target and breaks out results by Contrarian count. Latest baseline (`Tests/baseline/check_balance.txt`): typical pooled graduation **68.3%** with **2.3-point type gap (PASS)** (16p: 61.0% grad, 2.4 gap PASS; 20p: 72.9% grad, 1.2 gap PASS; 24p: 69.3% grad, 3.8 gap FAIL); aware pooled graduation **62.6%** with **8.2-point gap (FAIL)**.
  - `Tests/check_cheese.js`: Runs **2,000 seeded games per setting** across 16, 20, and 24 players testing 4 exploit strategies against normal play (flagged `CHEESE?` if > 3 percentage points above normal): (1) Hearts-first spending (`+0.6 / -0.6 / -0.1`, all ok), (2) Contrarian switching teams after catch (`+3.5` at 16p flagged `CHEESE?`, `+2.4` at 20p ok, `+3.0` at 24p ok; switcher edge intentionally kept), (3) All-same-type lobbies (all-Independent `+5.4 / +7.4 / +6.6` flagged `CHEESE?`; all-Contrarian `-29.2 / -29.2 / -28.6`), and (4) Small 3-person teams with the quiet heart buff (`+8.7` at 16p 4/3/3/3/3 flagged `CHEESE?`).
  - `Tests/check_teams.js`: Runs **1,000 seeded games per headcount** (16, 20, 24 players = **3,000 games total**; 1.4 s) measuring team-size win spread (`0.7` points between 4-person and 3-person teams at 24 players).
  - `tools/gauntlet-tuning.js`: Information-only tuning script for Level 7 Graduation Gauntlet bot profiles (`careful`, `typical`, `sloppy`).

---

## 7. Save, Load, and Repeatable Runs

- **Serialization coverage (`Game.toJSON()` / `Game.fromJSON()`):** At NOW (`20b868b`), **29 classes** implement `toJSON()` and **27 classes** implement `static fromJSON()` (`AutoTrial` and `JudgedTrial` restore via `Trial.fromJSON()`, and `Timer` restores via `Timer.restore()`). Saved state covers:
  - Game metadata (`SAVE_VERSION = 1`, `level`, `host`, `over`, `log`, `prompts`, `submissions`).
  - All players (by ID): `CharacterType` key, `Hearts` count, `#attributes`, `#status` (glitches, idle, pending attendance), `#pathTracker` (progress, completion, locked ending), `#wallet` (earned, draft, placed, Skim, Cash Out), `#anomalies`, `look`, `caughtBy`, round flags, and attendance timestamps.
  - All teams (by ID): member IDs, `won`, `trialWins`, `trialResults`.
  - Current `Round` and active `Trial` mid-trial state across all 7 levels (`FalloutShelterTrial` placed bags/seed, `SplitBriefTrial` remapped letters/cards/notes/board/twist deadline, `MirrorTrial` `#seedRng`/`MirrorLobby`/`SetupCrew` deadlines/`DanceCrew` note charts, `GeekWeekTrial` queues/scores, `BlindBuildTrial` targets/sliders/hints/twist, `BugBashTrial` puzzle series/queues, `GauntletTrial` rooms/6 puzzle instances/pop-ups/scatter/coin/ghosts, `JudgedTrial` writing/ballots).
  - `Timer` current phase and deadline, `ReadyCheck` key and ready player IDs, `Attendance` settings, and `Rng` internal 32-bit state (`getState`/`setState`).
- **Save/load proof (`Tests/check_save.js`):** Verified in `Tests/baseline/check_save.txt` (**25 passed, 0 failed**, 11.4 s):
  - Plays **20 full games** side-by-side where Copy B serializes to JSON text and reloads after every single action (**8,271 saves**), asserting exact state equality after every action and identical endings across all 9 steps and all 15 timers.
  - Tests **87 passed-deadline saves** across all 15 timers, confirming late reloads close expired timers in exact chronological order and start each next timer from the missed deadline.
  - Verifies saved output contains only plain JSON data (no functions, Maps, class instances, `undefined`, or circular references) and refuses to save a game initialized with an unsaveable RNG.
  - Verifies mid-Level 3 reload (Q&A timeout, Sound hold, Mic flash, Dance chart), round details/anomalies, and Ready Check mid-check reload.
- **Seeded randomness and `Math.random()` audit:**
  - `rules/Rng.js` uses a saveable mulberry32 PRNG (`Rng.seeded(seed)`).
  - At NOW (`20b868b`), `rules/` contains **1** `Math.random()` call: `Rng.randomSeed()` (`rules/Rng.js:21`), used only to pick an initial seed when no seed is supplied. Gameplay rule logic has **0** `Math.random()` calls.
  - Screen files contain **16** `Math.random()` calls across 5 files (`effects.js`: 6, `exit-cutscenes.js`: 3, `gauntlet-view.js`: 3, `world-map.js`: 3 on line 190, `game.js`: 1 on `#rand`). **All 16 (100%)** are cosmetic only and tagged `// cosmetic-ok`, enforced by `Tests/check_screen_rules.js`.
  - Network layer (`net-client.js`) contains **1** `Math.random()` call used solely as a fallback connection ID generator if `crypto.randomUUID` is unavailable.

---

## 8. Multiplayer and Deployment on Base44

### What Is Built

- **Protocol (`docs/net-protocol.md`):** Fixed v1 WebSocket protocol using full-snapshot synchronization (Design A). Client sends `{ t: "hello", name }`, `{ t: "character", choices }`, and `{ t: "act", m, a }`. Server sends `{ t: "welcome", playerId, serverNow, seq, state }`, `{ t: "lobby", names, startsAt }`, `{ t: "state", serverNow, seq, state }`, and `{ t: "error", m, msg }`.
- **Base44 Actor (`base44/actors/game/`):**
  - `base44/actors/game/entry.ts` (53 lines): Base44 `Actor` subclass (`tickIntervalMs = 100`) delegating lifecycle methods (`shouldTick`, `handleStart`, `handleConnect`, `handleMessage`, `handleClose`, `handleTick`, `handleWake`) to `GameServer`.
  - `base44/actors/game/server.js` (1,010 lines): Plain ESM `GameServer` class running the single authoritative `Game` instance, persisting `Game.toJSON()` to `this.storage` after every change, refusing 9 engine/test methods (`tick`, `advance`, `start`, `startNextRound`, `toJSON`, `fromJSON`, `jumpToLevel`, `setTrialForTest`, `constructor`), throttling tick/activity broadcasts (500 ms) while broadcasting other actions immediately with a 100 ms floor, managing the 120 s no-host lobby timer and auto-finish + bot fill to 16, and scheduling actor wakes from `Game.nextWakeAt(now)`.
  - `base44/actors/game/rules.bundle.js` (12,039 lines): Copied from `rules/rules.bundle.js` by `npm run build:actor` (`tools/build-actor.js`, 15 lines).
  - `base44/config.jsonc` (7 lines): Tracks Base44 app configuration (`base44/.app.jsonc` stays gitignored).
- **Client Proxy and Auth (`net-client.js`, 555 lines; `net-config.js`, 6 lines):**
  - Plain site URL runs solo locally with no login. A `?room=CODE` URL triggers Base44 Google sign-in (`base44.auth.loginWithProvider("google", returnUrl)`), saving the room code in `sessionStorage` (`ep.net.pendingRoom`) across the OAuth redirect.
  - Maintains `offset = serverNow - Date.now()` so client countdowns align with actor time, wraps the local `Game.fromJSON` mirror in a `Proxy` forwarding state-changing calls to the actor, ignores stale `seq` messages, and turns off dev jump online.
- **Site Build (`tools/build-site.js`, 107 lines; `npm run build:site`):** Copies static frontend assets into `dist/` for `base44 site deploy --yes`.
- **Automated Actor & Wake Tests:** `Tests/check_actor.js` and `Tests/check_next_wake.js` (both in `npm test`), plus `Tests/check_bundle_scramble.js` (`npm run test:bundle`).

### What Is Parked or Not Built Yet (from `CLAUDE.md`)

- **View privacy:** Parked for v1 (Design A sends full `Game.toJSON()` to all clients; per-player filtered snapshots are deferred).
- **Shared walking on Open Floor:** Parked (players do not see each other move on Floor 60).
- **Display name uniqueness and real-name rule (decided Dec 6, partly built):** Bots skip human names, but the actor does not yet reject duplicate human display names on `hello`/`character`, and the screen still displays `"No real names."`.
- **Screen polish items (from Dec 6 audit, not built):** Showing all 3 stat numbers (placed + type bonus + total) on point screens, and showing type drawbacks on the work-style picker `V[3]` before selection.
- **Known unfixed online bugs (parked pending rule OK):** An idle player can let a bots-only Ready Check pass; reconnect and reload may be broken; joining a shared game from the plain site link (without `?room=`) is not built.
- **Other parked items:** Human host mode controls (replaced by no-host 120 s lobby), difficulty dials, clue special abilities, engine auto-dials, no-repeat prompts across games, and Ollama prompt generation.

---

## 9. Timeline

| Date | Commit | Author | Milestone |
|---|---|---|---|
| 2026-11-05 | `be0181d` (`performance_review`) | Ben Coppage | First Python rules simulation committed in `performance_review`. |
| 2026-11-08 | `b3bf137` | Myia Mack | First commit in `exit-protocol`: playable Level 1 prototype (`game.js`, 844 lines; `index.html`, `styles.css`, docs). |
| 2026-11-12 | `49682d1`, `e77504b` | Ben Coppage | Added rules v2 Python balance simulation (`Tests/v2_balance/sim_v2.py` and data). `e77504b` is the **BEFORE** snapshot. |
| 2026-11-13 | `ffb6a73` | Ben Coppage | First `rules/` split: added 8 rule classes (`Player`, `Team`, `Round`, `Sabotage`, `Accusation`, `Gift`, `Vote`, `Game`) and `bots.js`. |
| 2026-11-13 | `e3b092d`, `694c034`, `f630ba8` | Ben Coppage | Added `Tests/check_rules.js`, `Tests/check_steps.js`, and `CLAUDE.md`. |
| 2026-11-14 | `d8c677b`, `db63a2d`, `e9419ce` | Ben Coppage | Parts 1-3: `Hearts`, `CharacterType` (+ 3 subclasses), and `Trial` (+ `SopTrial`, `AutoTrial`, `JudgedTrial`). |
| 2026-11-14 | `33fcb94`, `24b37f3`, `9d9f105` | Ben Coppage | Parts 4b-5b: stat abilities, `Tests/check_balance.js`, and `Tests/check_cheese.js`. |
| 2026-11-14 | `1a884ab`, `4047b73` | Ben Coppage | Added `pages/vote-test.js` and shared Progress Board (`board.js`). |
| 2026-11-15 | `a3c2e8a`, `6f6bb39` | Ben Coppage | Part 7: `Attendance` class and `attendance-view.js`. |
| 2026-11-15 | `44ff074` | Ben Coppage | Added `.claude/settings.json` disabling Claude commit attribution. |
| 2026-11-15 | `a42ed7a`, `3737150` | Ben Coppage | Fixed stale-timer freeze on Replay/Sign Out and created jsdom screen suite `Tests/check_screens.js`. |
| 2026-11-15 | `d932835` | Ben Coppage | Part 12: converted `rules/` to ES modules, added `tools/build-rules.js`, `rules/rules.bundle.js`, and `Tests/check_bundle.js`. |
| 2026-11-15 | `62cfb5a` | Ben Coppage | Part 13: added `Game.toJSON`/`fromJSON`, deadline timers on injected clock, `rules/Rng.js`, and `Tests/check_save.js`. |
| 2026-11-16 | `5ae8a3c` .. `82c3cc2` | Ben Coppage | OOAD Refactor Steps 1 to 14: baseline runner (`6129a92`), `Timer` (`637be89`), `Wallet` (`7905148`), `PlayerStatus` (`4fd41a7`), `Round` actions (`32d7688`), `Economy` (`5ff5f11`), `Trial` flows (`38c00e3`), `Attributes` and `PathTracker` (`fedd6f6`), `Bots.hooks` decoupling (`8745c9b`), split `game.js` into `pixel-art.js` and `world-map.js` (`6be32c6`), docs/encapsulation report (`21077f4`), encapsulation fixes (`82c3cc2`). |
| 2026-11-17 | `862d9fa`, `9912e34` | Ben Coppage / `bcoppage-IC` | **AFTER REFACTOR** snapshot (`862d9fa`, tip of `ben-ooad`) and PR #1 merge into `main` (`9912e34`). |
| 2026-11-20 | `f771611` .. `b013d09` | Ben Coppage | Built and wired Level 2 Split Brief (`rules/scenarios.js`, `SplitBriefTrial`, `splitbrief-view.js`, `judged-view.js`, `AGENTS.md`; wired at `76e826b`). |
| 2026-11-20 | `cdf3eff` (`origin/Level3`) | Hannah Ziegler | Created original Level 3 Presentation Day prototype on branch `Level3` (archived read-only reference). |
| 2026-11-20 | `ba8451f` .. `a4b9224` | Ben Coppage | Rebuilt Level 3 Presentation Day in OOAD (`rules/mirrorData.js`, `MirrorParts.js`, `MirrorTrial`, `mirror-view.js`, `mirror-dance-view.js`; wired at `fe80f93`). |
| 2026-11-22 to 2026-11-24 | `3f3faf6` .. `a6ca477` | Ben Coppage | Screen-state cleanup Steps 0 to 14: fixed 39+ of 42 audited violations, added `Tests/check_screen_rules.js` (`86342f7`), and wrote `docs/code-analysis.md` (`a6ca477`). |
| 2026-11-24 to 2026-11-25 | `d2104be`, `86fc297` | Kimi / `bcoppage-IC` | Added `ReadyCheck` (`rules/ReadyCheck.js`) and merged PR #2 (`86fc297`). |
| 2026-11-25 | `4ca564f`, `092db2a`, `e6ec64f` | Kimi | Added `Tests/check_rules_guard.js` and built Level 4 Geek Week (`level4Data.js`, `Level4Parts.js`, `geekweek-view.js`). |
| 2026-11-28 to 2026-11-30 | `859854d`, `e999cef`, `1ae57bc` | Kimi / Ben Coppage | Built Level 5 Blind Build (`blindBuildData.js`, `Level5Parts.js`, `blindbuild-view.js`); Ben tuned scoring band (`55ce3b2`) and merged (`1ae57bc`). |
| 2026-11-30 | `cf4554a` .. `264f2d3` | Ben Coppage / `bcoppage-IC` | Cleanly ported Ready Check onto `levels-4-6` without CRLF/old-Level-3 noise (PR #4, `264f2d3`). |
| 2026-11-30 | `c0f0674`, `cece821`, `459423b` | Ben Coppage (co-authored Kamouyon Vinson) | Ported Kamouyon Vinson's audio assets and `sound.js` from PR #3 (PR #5, `459423b`). |
| 2026-11-30 | `7600b51`, `1b20f43`, `2464ada` | Kimi / Ben Coppage | Built Level 6 Bug Bash (`bugBashData.js`, `Level6Parts.js`, `bugbash-view.js`); Ben added fixes and merged PR #6 (`2464ada`). |
| 2026-11-30 | `49936e0`, `d1e96cc` | Ben Coppage | Built dynamic `Team.deal` team count (`check_team_count.js`) and Open Floor team-switch UI (`switch-view.js`, `check_team_switch.js`). |
| 2026-11-30 | `1f90d0a`, `fc1f2a8`, `2255348`, `a087126` | Kimi / Ben Coppage | Built Level 7 Graduation Gauntlet (`gauntletData.js`, `gauntletBanks.js`, `Level7Parts.js`, `Level7Puzzles.js`, `exit-cutscenes.js`, `gauntlet-view.js`, `gauntlet-puzzles-view.js`). |
| 2026-12-01 | `35bc5fe`, `83258e7` | Ben Coppage / `bcoppage-IC` | Earlier balance pass (graduation total raised to 26), merged into `origin/main` as PR #8 (`83258e7`; later superseded on `base44-setup` by `20b868b` setting `GRAD_TOTAL = 23`). |
| 2026-12-01 to 2026-12-02 | `7e0b5ef`, `10b30f1`, `eccf8c4`, `3e3f7a7`, `9b2fbe5`, `fe72bb0` | Ben Coppage | Built Base44 multiplayer stack: `base44/config.jsonc`, `Game.nextWakeAt()`, `base44/actors/game/` (`M4`), `net-client.js` (`M5`), and `tools/build-site.js` for Base44 deploy. |
| 2026-12-02 | `52c7bcc` | Ben Coppage | Fixed Base44 bundler class-renaming `instanceof` crash in `Trial.register` and actor. |
| 2026-12-06 | `f08ef18`, `0c029e6` | Ben Coppage | Added `Tests/check_rules_class_guard.js` and `Tests/check_bundle_scramble.js` (`npm run test:bundle`). |
| 2026-12-06 | `9db370b` .. `e50caaa` | Kimi (`[Team, Hannah Ziegler]`) | Built Level 1 Fallout Shelter (`level1Data.js`, `Level1Parts.js`, `shelter-view.js`), wired it in (`696c514`), and deleted old SOP code and `LOOP` anomaly. |
| 2026-12-06 | `fd8adcc`, `2206b91`, `7b37bdf`, `b1d8fe3`, `ff2c05e`, `13bc7dd`, `7474fc7`, `d3aa341` | Ben Coppage | Extracted 7 modules out of `game.js` (`game-content.js`, `effects.js`, `trial-registry.js`, `sabotage-view.js`, `stats-view.js`, `hud-view.js`, `gift-view.js`), added Base44 Google sign-in redirect flow, and fixed online attendance/broadcast bugs. |
| 2026-12-06 to 2026-12-07 | `8a5d6ae`, `cdff5e2`, `8d67bf6`, `f43a1ba`, `d7a72ff` | Kimi (`[Team, Hannah Ziegler]`) | Shelter tap-handle fix (`8a5d6ae`), online Geek Week/Bug Bash result fix (`cdff5e2`), Blind Build pinned hints (`8d67bf6`), Mirror parallel Setup (`f43a1ba`), and colored Dance notes (`d7a72ff`); merged by Ben Coppage (`71c41a0`, `899cb51`, `245fab9`, `260f82f`). |
| 2026-12-07 | `754e2cf`, `8b870d2`, `60f8565`, `20b868b` | Ben Coppage | Actor redeploy build stamp (`754e2cf`), `#netErr` above HUD (`8b870d2`), Gauntlet 10:00 timer (`60f8565`), and NOW Graduation Total set to **23** in `rules/PathTracker.js:4` (`20b868b`, **NOW** snapshot). |

---

## 10. Problems Solved

### Card 1: God-Class Split of `Game` and `Player` (OOAD Refactor)
- **Problem:** After extracting the first 8 rule classes from `game.js`, `Game` and `Player` accumulated unrelated responsibilities (timers, points, glitches, trial flows, graduation checks, and a direct `Game` -> `Bots` dependency), while `game.js` still held sprites and map geometry.
- **How it was found:** Architectural review documented in `docs/archive/refactor-progress.md` and `docs/archive/encapsulation-report.md`.
- **What changed:** Across 14 small commits (Steps 1 to 14), extracted `Timer`, `Wallet`, `PlayerStatus`, `Economy`, `Attributes`, and `PathTracker`, moved round actions into `Round` and trial logic into `Trial` subclasses, made `Player`'s 4 helper objects private `#` fields, replaced the `Game` -> `Bots` link with `hooks`, split `pixel-art.js` and `world-map.js` out of `game.js`, and made `attrs` and `timer` getters return copies.
- **Result:** `rules/` reached 25 focused classes with 0 `Game`-to-`Bots` coupling, `game.js` dropped from 844 to 568 lines, and every step verified identical behavior against `tools/baseline.js`.
- **Commit hashes:** `5ae8a3c` through `82c3cc2` (Nov 16, 2026), merged in `9912e34` (Nov 17, 2026).

### Card 2: Stale-Timer Freeze Leading to `Tests/check_screens.js`
- **Problem:** Clicking Replay or Sign Out left an earlier `setInterval` timer running in `game.js`. When the old timer reached 0, it cleared `S.timer`, stopping the active game's countdown and freezing transitions.
- **How it was found:** Manual playtesting of Replay and Sign Out in the browser.
- **What changed:** Updated `tick()` in `game.js` so each interval stores its own `id` and clears only itself, added `stopTimer()` in `signOut()` and `#replay`, and created `Tests/check_screens.js` using jsdom to automate full Level 1 + Replay timer verification.
- **Result:** Stale timers stopped freezing replays, and `Tests/check_screens.js` grew from a replay-timer test into a 41-run, 431-assertion browser regression suite.
- **Commit hashes:** `a42ed7a` and `3737150` (Nov 15, 2026).

### Card 3: Screen-State Cleanup (Rules Owning All Game State)
- **Problem:** Even after the OOAD refactor, screen files still held game state and rule math (client `Date.now()` attendance checks, `Math.random()` in Level 3 and SOP shuffling, local Level 3 Q&A/deck/mic/dance timers, `S.found` anomalies, `S.pay`/`S.acc`/`S.gw` round copies, direct `Vote.cast` and `EP.Bots.answer` calls, and early-closing buttons on timed steps). This prevented reload persistence and server-authoritative multiplayer.
- **How it was found:** Systematic audit recorded in `docs/screen-state-audit.md` identifying 42 violations (`V-01` through `V-42`), followed by Step 14 analysis in `docs/code-analysis.md`.
- **What changed:** Over Steps 0 to 13, moved all clocks, Level 3 seeds, Setup/Dance deadlines, anomalies (`Player.#anomalies`), scoring/standings, and rule validation into `rules/`, added player-scoped read views on `Game`, locked `Back` on live steps, moved bot gift answers into `Bots.hooks.onGift`, and added two standing static guards (`Tests/check_screen_rules.js` and `Tests/check_rules_guard.js`).
- **Result:** All 16 remaining `Math.random()` calls in screen files are strictly cosmetic and tagged `// cosmetic-ok`; zero gameplay `Math.random()` or `Date.now()` calls remain in screen code, enforced automatically on every `npm test`.
- **Commit hashes:** `3f3faf6` through `86342f7` (Nov 22-24, 2026) and `4ca564f` (Nov 25, 2026).

### Card 4: Branch Divergence and Clean Ready Check Port
- **Problem:** Branch `backup/main` merged Ready Check (`d2104be`) on top of commit `aa9ebec` (which copied Hannah's old Level 3 prototype and flipped 63 files from LF to CRLF), while `levels-4-6` held Levels 2-4 and the screen-state cleanup. A direct merge produced 31 conflicted files and broke 12 Ready Check dependencies.
- **How it was found:** Read-only in-memory `git merge-tree` dry run documented in `docs/merge-report.md`.
- **What changed:** Ported only `rules/ReadyCheck.js` and the Ready Check hooks/UI cleanly onto `levels-4-6`, applied all 12 compatibility fixes (including `_syncReady()` on `closeSplitBrief`/`closeGeekWeek`, Level 7 navigation, and `resetRoundUI`), and recorded `main` as merged with `-s ours` to drop `aa9ebec` and CRLF noise while keeping full git history.
- **Result:** Merged cleanly into `main` via PR #4 with zero CRLF corruption and all tests passing.
- **Commit hashes:** `cf4554a`, `777e938`, `e81158c`, `9a52933`, `9cf3cf6`, `264f2d3` (Nov 30, 2026).

### Card 5: Base44 Bundler Renaming Classes and Crashing `instanceof` Checks
- **Problem:** When deployed to Base44, Base44's actor bundler renamed class declarations (for example `GeekWeekTrial` to a mangled identifier). `Trial.register(kind, C)` stored subclasses under `Trial[C.name]`, so `Trial.GeekWeekTrial` became `undefined` and `t instanceof Trial.GeekWeekTrial` threw a `TypeError` that crashed the actor's message queue.
- **How it was found:** Live online testing of the deployed Base44 actor on Dec 2, 2026.
- **What changed:** Updated `Trial.register(kind, C, name = C.name)` in `rules/Trial.js` so every registered trial passes an explicit string name (`"GeekWeekTrial"`, `"BlindBuildTrial"`, `"BugBashTrial"`, `"GauntletTrial"`, `"FalloutShelterTrial"`), guarded `instanceof` checks (`Trial.X && t instanceof Trial.X`), and added two permanent automated guards: `Tests/check_rules_class_guard.js` (blocks new unguarded `instanceof`/class-name checks in `rules/`) and `Tests/check_bundle_scramble.js` (`npm run test:bundle`, scrambles all 42 class names and plays a full 7-level game).
- **Result:** Bundler class renaming no longer crashes the actor; `npm run test:bundle` proves normal and scrambled bundles produce byte-identical saves across all 7 levels and catches a planted `52c7bcc` regression.
- **Commit hashes:** `52c7bcc` (Dec 2, 2026), `f08ef18` and `0c029e6` (Dec 6, 2026).

### Card 6: Online Actor Broadcast Races and Attendance Check-In Bugs
- **Problem:** Early online playtests surfaced actor timer wake/broadcast drops, activity-throttle races hiding Ready Check updates, actor queue timeouts, 7 attendance edge cases (missed check-in dialog hidden on paused steps, dismissal flashing popup back open before server reply, reload replaying old misses, Briefing miss showing wrong copy), and online pending replies showing as wrong answers in Geek Week and Bug Bash.
- **How it was found:** Live Base44 multiplayer playtesting and the Dec 6 online audit.
- **What changed:** Added immediate broadcasts (100 ms floor) for non-activity actions while throttling activity/tick broadcasts at 500 ms, hardened actor queue timeouts and lazy storage restore, fixed attendance dialog/z-index/reload handling across `rules/Game.js`, `server.js`, `net-client.js`, and `attendance-view.js`, and added automated online attendance tests (Run 38) to `Tests/check_screens.js`.
- **Result:** Online state updates propagate reliably, attendance popups stack above Ready Check (`z-index: 100` vs `20`), and all online attendance regressions are covered by jsdom tests.
- **Commit hashes:** `a0a689c`, `da1f87c`, `5bbb410` (Dec 2, 2026), `d42608c`, `cd39a9d`, `b5a95e3`, `ce59234`, `cdff5e2`, `d3aa341` (Dec 6, 2026).

### Card 7: Game Balance Tuning Across Simulation and Playtests
- **Problem:** Early prototype rules produced wide win-rate gaps between work styles, unrewarding stat choices, and skewed graduation rates as new trials (Levels 2 to 7) replaced `AutoTrial` and `JudgedTrial`.
- **How it was found:** Python Monte Carlo simulations (`performance_review`, `Tests/v2_balance/sim_v2.py`), JS standing checks (`check_balance.js`, `check_cheese.js`, `check_teams.js`), `tools/gauntlet-tuning.js`, and team playtests.
- **What changed:** Tuned graduation total over multiple iterations down to the NOW constant **`GRAD_TOTAL = 23`** (`rules/PathTracker.js:4`, `20b868b`), added stat abilities and light trial influence (`33fcb94`), lowered Level 6 cost to 5 (`b2c4e8f`), switched Level 5 Blind Build to test Composure (`78cc7e2`) and tightened its scoring band to 3-50 (`55ce3b2`), slowed Bug Bash bots 2.5x (`735a884`), reduced Gauntlet rewards by 1 (`7eb9ea9`), and set Gauntlet timer to 10:00 (`60f8565`).
- **Result:** Standing `check_balance.js` baseline achieved **68.3%** typical graduation and a **2.3-point type gap (PASS)** across 6,000 typical games (16/20/24 players). Note: `CLAUDE.md` line 256 notes the type gap has not yet been re-measured after `20b868b` set `GRAD_TOTAL = 23`.
- **Commit hashes:** `49682d1`, `c8bd51a`, `33fcb94`, `a4ee9dd`, `b2c4e8f`, `78cc7e2`, `735a884`, `55ce3b2`, `7eb9ea9`, `35bc5fe`, `60f8565`, `20b868b`.

---

## 11. Contributions by Author, and AI-Assisted Work

### Per-Author Git Statistics (`origin/base44-setup`, 369 commits)

Line counts below come from `git log origin/base44-setup --numstat` across non-merge commits (merge commits are excluded from line sums to avoid double-counting). `rules/` excludes the generated `rules/rules.bundle.js`.

| Git Author | Total Commits (Non-Merge / Merge) | Date Range | `rules/` (+ / -) | Screen Files (+ / -) | `Tests/` (+ / -) | `docs/` & Root `.md` (+ / -) |
|---|---:|---|---:|---:|---:|---:|
| `Ben Coppage <bcoppage@icstars.org>` | 295 (283 / 12) | 2026-11-12 to 2026-12-07 | +11,380 / -2,912 | +6,109 / -2,744 | +23,500 / -2,179 | +6,056 / -2,421 |
| `bcoppage-IC <bcoppage@icstars.org>` *(Ben's GitHub PR merge account)* | 5 (0 / 5) | 2026-11-17 to 2026-12-01 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `Kimi <kimi@moonshot.ai>` *(AI agent)* | 68 (57 / 11) | 2026-11-24 to 2026-12-07 | +8,328 / -3,959 | +4,301 / -1,846 | +11,853 / -6,051 | +2,098 / -1,893 |
| `Myia Mack <mmack@icstars.org>` | 1 (1 / 0) | 2026-11-08 | 0 / 0 | +844 / 0 | 0 / 0 | +707 / 0 |

*(Ben's combined git identities: 300 of 369 commits on `origin/base44-setup`, plus all 8 commits in `C:\Users\shcop\projects\performance_review`.)*

### Off-Branch and Co-Authored Teammate Contributions

- **Hannah Ziegler (`Hannah Ziegler <hziegler@icstars.org>`) `[Team, Hannah Ziegler]`:**
  - Authored `cdf3eff` (2026-11-20) on `origin/Level3` (`backup/Level3`, archived reference): original Level 3 Presentation Day prototype and `Ctrl+Shift+3` dev jump.
  - Per `CLAUDE.md`, `docs/code-analysis.md`, and `docs/team-features-check.md`, Hannah designed and led the `levels-4-6` track (Levels 4, 5, 6, 7), the replacement Level 1 Fallout Shelter (`level1-fallout-shelter`, `9db370b`..`e50caaa`), and the Dec 6-7 follow-up commits (`8a5d6ae`, `cdff5e2`, `8d67bf6`, `f43a1ba`, `d7a72ff`), whose commits appear in git under the AI agent author `Kimi <kimi@moonshot.ai>`. All of this work is marked `[Team, Hannah Ziegler]`.
- **Kamouyon Vinson (`Kamouyon Vinson <kvinson@icstars.org>`, K. Vinson):**
  - Authored 2 commits on `origin/kv-sounds` (`317644f`, `211532a`, 2026-11-29): 5 music tracks (`.mp3`), 9 sound effects (`.wav`), and `sound.js`.
  - Ported onto `main` by Ben Coppage on 2026-11-30 in `c0f0674` and `cece821` with `Co-authored-by: Kamouyon Vinson <kvinson@icstars.org>` trailers (PR #5, `459423b`).
- **Myia Mack (`Myia Mack <mmack@icstars.org>`):**
  - Created the initial repository commit `b3bf137` (2026-11-08): original `game.js` (844 lines), `index.html`, `styles.css`, `pages/character-concepts.html`, `pages/character-system.html`, `README.md`, `docs/Game_Index.md`, `docs/design/*`, and `docs/research/*`.

### Files, Classes, Levels, and Tests Created by Each Git Author (First `--diff-filter=A` Commit)

- **Myia Mack (`b3bf137`, Nov 8):**
  - Screen/frontend: `game.js`, `index.html`, `styles.css`, `pages/character-concepts.html`, `pages/character-system.html`.
  - Docs: `README.md`, `docs/Game_Index.md`, `docs/design/*`, `docs/research/*`.
- **Ben Coppage (`bcoppage@icstars.org`):**
  - `rules/` files (25 files, 29 classes at NOW): `Accusation.js`, `Attendance.js`, `Attributes.js`, `CharacterType.js` (`CharacterType`, `Cooperative`, `Independent`, `Contrarian`), `Economy.js`, `Game.js`, `Gift.js`, `Hearts.js`, `MirrorParts.js` (`MirrorLobby`, `SetupCrew`, `DanceCrew`), `PathTracker.js`, `Player.js`, `PlayerStatus.js`, `Rng.js`, `Round.js`, `Sabotage.js`, `Team.js`, `Timer.js`, `Trial.js` (`Trial`, `AutoTrial`, `SplitBriefTrial`, `MirrorTrial`, `JudgedTrial`, plus original `SopTrial`), `Vote.js`, `Wallet.js`, `bots.js`, `index.js`, `package.json`, `scenarios.js`, `mirrorData.js`.
  - Levels wired/built: original Level 1 SOP, Level 2 Split Brief, OOAD rebuild of Hannah's Level 3 Mirror, retired JudgedTrial.
  - Screen/view files (19 files): `attendance-view.js`, `board.js`, `effects.js`, `fullscreen-view.js`, `game-content.js`, `gift-view.js`, `hud-view.js`, `judged-view.js`, `mirror-dance-view.js`, `mirror-view.js`, `pages/vote-test.js`, `pixel-art.js`, `sabotage-view.js`, `sound.js` *(ported from Kamouyon Vinson with Co-authored-by)*, `splitbrief-view.js`, `stats-view.js`, `switch-view.js`, `trial-registry.js`, `world-map.js`.
  - Multiplayer & build tooling (10 files): `base44/config.jsonc`, `base44/actors/game/entry.ts`, `base44/actors/game/server.js`, `base44/actors/game/rules.bundle.js`, `net-client.js`, `net-config.js`, `tools/build-rules.js`, `tools/baseline.js`, `tools/build-actor.js`, `tools/build-site.js`.
  - Test files (28 files): `Tests/v2_balance/sim_v2.py` + 27 `Tests/check_*.js` files (`check_actor`, `check_balance`, `check_bundle`, `check_bundle_scramble`, `check_cheese`, `check_gifts`, `check_mirror_bots`, `check_mirror_dance`, `check_mirror_data`, `check_mirror_lobby`, `check_mirror_score`, `check_mirror_setup`, `check_mirror_timing`, `check_next_wake`, `check_rules`, `check_rules_class_guard`, `check_save`, `check_scenarios`, `check_screen_rules`, `check_screens`, `check_split_bots`, `check_split_brief`, `check_split_timing`, `check_steps`, `check_team_count`, `check_team_switch`, `check_teams`).
  - Docs (16 files, including the 5 archived docs originally created by Ben): `CLAUDE.md`, `AGENTS.md`, `docs/class-diagram.md`, `docs/code-analysis.md`, `docs/level3-progress.md`, `docs/level3-report.md`, `docs/merge-report.md`, `docs/net-protocol.md`, `docs/screen-state-audit.md`, `docs/screen-state-plan.md`, `docs/team-features-check.md`, and `docs/archive/{refactor-progress,ooad-analysis,encapsulation-report,game-report,level2-progress}.md`.
- **Kimi (`Kimi <kimi@moonshot.ai>`) `[Team, Hannah Ziegler]`:**
  - `rules/` files (13 files, 13 classes at NOW): `ReadyCheck.js` (`ReadyCheck`), `level1Data.js`, `Level1Parts.js` (`FalloutShelterTrial`), `level4Data.js`, `Level4Parts.js` (`GeekWeekTrial`), `blindBuildData.js`, `Level5Parts.js` (`BlindBuildTrial`), `bugBashData.js`, `Level6Parts.js` (`BugBashTrial`), `gauntletData.js`, `gauntletBanks.js`, `Level7Parts.js` (`GauntletTrial`, `PlaceholderPuzzle`), `Level7Puzzles.js` (`FinishLinePuzzle`, `BadgeBarcodePuzzle`, `EavesdropPuzzle`, `WipedBoardPuzzle`, `SoftenMessagePuzzle`, `EscapeLoopPuzzle`).
  - Levels built: Level 4 Geek Week, Level 5 Blind Build, Level 6 Bug Bash, Level 7 Graduation Gauntlet, replacement Level 1 Fallout Shelter.
  - Screen/view files (8 files): `blindbuild-view.js`, `bugbash-view.js`, `exit-cutscenes.js`, `gauntlet-puzzles-view.js`, `gauntlet-view.js`, `geekweek-view.js`, `online-state-sig.js`, `shelter-view.js`.
  - Test & tool files (11 files): `Tests/check_blind_build.js`, `Tests/check_bug_bash.js`, `Tests/check_bug_bash_bank.js`, `Tests/check_gauntlet.js`, `Tests/check_gauntlet_puzzles.js`, `Tests/check_geek_week.js`, `Tests/check_level7.js`, `Tests/check_rules_guard.js`, `Tests/check_shelter.js`, `Tests/check_shelter_bank.js`, and `tools/gauntlet-tuning.js`.

### AI-Assisted Work and `Co-Authored-By` Trailers

- **`Co-Authored-By` trailers naming an AI tool:** **0 commits** across all branches (`git log --all --format="%H|%an|%(trailers:key=Co-Authored-By)"`). Commit attribution trailers were turned off on Nov 15 (`44ff074`, `.claude/settings.json`: `{ "attribution": { "commit": "", "pr": "" } }`). The only 2 `Co-Authored-By` trailers in the repo are on `c0f0674` and `cece821`, crediting human teammate `Kamouyon Vinson <kvinson@icstars.org>`.
- **Ben's AI coding workflow (per Ben, not provable from git):** Per Ben (not provable from git), Ben built the code by directing AI coding agents (Claude Code and Antigravity), one step per session. He wrote each agent prompt, reviewed each result, and approved each merge. He used a separate planning chat to settle rules first. In-repo artifacts consistent with this workflow include `CLAUDE.md` (added `f630ba8`, 256 lines of single-source-of-truth agent rules), `AGENTS.md` (`fd653b7`), `.claude/settings.json` (`44ff074`), step-by-step plan docs (`docs/archive/refactor-progress.md`, `docs/screen-state-plan.md`), and the 3 automated guard tests agents must pass (`check_screen_rules`, `check_rules_guard`, `check_rules_class_guard`). Because commit trailers were disabled in `44ff074`, the exact per-commit tool split cannot be proved from git metadata alone.
- **Kimi (`Kimi <kimi@moonshot.ai>`) `[Team, Hannah Ziegler]`:** **68 commits** (57 non-merge, 11 merge) on `origin/base44-setup` are authored and committed directly by `Kimi <kimi@moonshot.ai>`. Project docs (`CLAUDE.md`, `docs/code-analysis.md`, `docs/team-features-check.md`) tie Kimi's `levels-4-6` (Levels 4-7), `level1-fallout-shelter` (`9db370b`..`e50caaa`), and Dec 6-7 follow-up commits (`8a5d6ae`, `cdff5e2`, `8d67bf6`, `f43a1ba`, `d7a72ff`) to Hannah Ziegler's Level 1 Fallout Shelter and trial work; all of these commits are marked **`[Team, Hannah Ziegler]`** (git author `Kimi <kimi@moonshot.ai>`, merged by Ben Coppage in `71c41a0`, `899cb51`, `245fab9`, `260f82f`).

### Key Branch Merges

| Feature / Branch | Written By (Git Author / Track Owner) | Merged By | Merge Commit & Date |
|---|---|---|---|
| `ben-ooad` (OOAD Refactor Steps 1-14) | Ben Coppage `[Solo]` | `bcoppage-IC` (PR #1) | `9912e34` (2026-11-17) |
| `level3-mirror` into `screen-state-cleanup` | Ben Coppage (rebuilding Hannah's Level 3) | Ben Coppage | `5f7f3d4` (2026-11-22) |
| `ready-check` into `main` | Kimi (`d2104be`, `[Team, Hannah Ziegler]`) | `bcoppage-IC` (PR #2) | `86fc297` (2026-11-24) |
| `ready-check-port` (clean port onto `levels-4-6`) | Ben Coppage (porting Ready Check) | `bcoppage-IC` (PR #4) | `264f2d3` (2026-11-30) |
| `kv-sounds-port` (audio + `sound.js`) | Kamouyon Vinson (ported by Ben Coppage) | `bcoppage-IC` (PR #5) | `459423b` (2026-11-30) |
| `test-blind-build` (Level 5 Blind Build + Ben's tuning) | Kimi (`[Team, Hannah Ziegler]`) + Ben Coppage | Ben Coppage | `1ae57bc` (2026-11-30) |
| Level 6 Bug Bash (PR #6) | Kimi (`[Team, Hannah Ziegler]`) + Ben Coppage fixes | Ben Coppage | `2464ada` (2026-11-30) |
| Level 7 Graduation Gauntlet (`levels-4-6-pr`) | Kimi (`[Team, Hannah Ziegler]`) + Ben Coppage fixes | Ben Coppage / Kimi | `7c0218e`, `a087126` (2026-11-30) |
| `balance-grad-26` (PR #8) | Ben Coppage `[Solo]` | `bcoppage-IC` (PR #8) | `83258e7` (2026-12-01) |
| `client-proxy` (M5 Base44 client proxy) | Ben Coppage `[Solo]` | Ben Coppage | `9b2fbe5` (2026-12-02) |
| `online-fixes-trials`, `shelter-tap-handle`, `8d67bf6`, `f43a1ba`, `d7a72ff` | Kimi (`[Team, Hannah Ziegler]`) | Ben Coppage | `71c41a0`, `899cb51` (2026-12-06); `245fab9`, `260f82f` (2026-12-07) |

---

## 12. Skills Evidence Matrix

| Skill Area | Evidence (Files, Commits, Verified Numbers) |
|---|---|
| **Object-oriented design** | Designed and created 29 of 42 classes at NOW across 25 `rules/` files (`ffb6a73` through `82c3cc2`, `ce97dec`, `9fdba17`): abstract `CharacterType` + 3 subclasses, abstract `Trial` + plugin registry (`Trial.register`), private `#` composition in `Player` (4 parts) and `MirrorTrial` (3 parts), injected clock/RNG, and `Bots.hooks` decoupling (`8745c9b`). |
| **Refactoring** | Executed a 14-step OOAD refactor (`5ae8a3c` to `82c3cc2`, `game.js` 844 -> 568 lines), a 14-step screen-state cleanup (`3f3faf6` to `a6ca477`, clearing 39+ of 42 audited violations), and 7 Dec 6 module extractions out of `game.js` (`fd8adcc`, `2206b91`, `7b37bdf`, `b1d8fe3`, `ff2c05e`, `13bc7dd`), keeping baselines intact at each step. |
| **Automated testing** | Created 27 `Tests/check_*.js` files and `tools/baseline.js` (`6129a92`): fixed-seed baseline runner (`npm test`: 32/32 passing), save/load suite (`check_save.js`: 8,271 action saves + 87 passed-deadline saves across 15 timers), jsdom browser suite (`check_screens.js`: 431 assertions across 41 runs), static guards (`check_screen_rules.js`, `check_rules_class_guard.js`), and scrambled-bundle test (`check_bundle_scramble.js`: 42 classes renamed). |
| **Simulation and data analysis** | Built Python Monte Carlo simulations in `performance_review` (`sim/exit_protocol_sim.py`, Nov 5) and `Tests/v2_balance/sim_v2.py` (`49682d1`, Nov 12), plus JS standing simulations (`check_balance.js`: 12,000 games; `check_cheese.js`: 2,000 games/setting across 4 exploit strategies; `check_teams.js`: 3,000 games). |
| **Game rule and balance design** | Designed core economy, heart-cover math, stat abilities (`33fcb94`), and second-path rules; tuned graduation thresholds (`c8bd51a`, `35bc5fe`, `60f8565`, `20b868b`), Level 6 cost (`b2c4e8f`), Blind Build scoring (`55ce3b2`), and Gauntlet rewards (`7eb9ea9`) to reach 68.3% typical graduation and 2.3-point type gap in `check_balance.txt`. |
| **Cloud deployment** | Built and deployed Base44 multiplayer backend and static site: `base44/actors/game/entry.ts` (53 lines), `server.js` (1,010 lines), `net-client.js` (555 lines), `base44/config.jsonc`, Google sign-in redirect flow (`7474fc7`), scheduled wakes via `Game.nextWakeAt()` (`10b30f1`), and bundler crash fix (`52c7bcc`). |
| **Build tooling** | Built zero-dependency Node build scripts: `tools/build-rules.js` (ES modules -> plain-script `EP` bundle for `file://`, Node, and Base44), `tools/build-actor.js` (`npm run build:actor`), `tools/build-site.js` (`npm run build:site`), and `.gitattributes` LF enforcement on bundles (`0c029e6`). |
| **Project and team coordination** | Authored 300 of 369 commits (including 17 merges), ran `git merge-tree` dry runs (`docs/merge-report.md`) to resolve a 31-file conflict into a clean Ready Check port (`264f2d3`), ported Kamouyon Vinson's audio PR #3 (`459423b`), rebuilt Hannah's Level 3 design (`cdf3eff`) into OOAD rules, and reviewed/merged Levels 4-7 with fixes (`1ae57bc`, `2464ada`, `7c0218e`). |
| **AI agent orchestration `[Solo]`** | Per Ben (not provable from git): directed AI coding agents (Claude Code and Antigravity) one step per session using a separate planning chat to settle rules, writing each prompt, reviewing each result, and approving each merge (0 AI `Co-Authored-By` trailers; turned off in `44ff074`). In-repo evidence: `CLAUDE.md` (256 lines of agent rules) and `AGENTS.md`, step-by-step plan docs (`docs/archive/refactor-progress.md` [originally `docs/refactor-progress.md`], `docs/screen-state-plan.md`, `docs/archive/level2-progress.md`, `docs/level3-progress.md`), and 3 mandatory guard tests (`check_screen_rules`, `check_rules_guard`, `check_rules_class_guard`). |
| **Technical documentation** | Authored 16 engineering docs in `exit-protocol` (`CLAUDE.md`, `AGENTS.md`, `docs/class-diagram.md` [635 lines of Mermaid], `docs/net-protocol.md`, `docs/code-analysis.md`, `docs/merge-report.md`, `docs/screen-state-audit.md`, `docs/screen-state-plan.md`, `docs/team-features-check.md`, `docs/level3-report.md`, `docs/level3-progress.md`, and 5 archived milestone docs). |

---

## 13. Metrics Bank

Every number used in this report is listed below with its exact source.

### Snapshot & Branch Metrics

| Metric | Value | Source |
|---|---:|---|
| Commits `origin/base44-setup` ahead of `origin/main` | 71 | `git rev-list --count origin/main..origin/base44-setup` |
| Commits `origin/base44-setup` behind `origin/main` | 0 | `git rev-list --count origin/base44-setup..origin/main` |
| Total commits at BEFORE (`e77504b`) | 3 | `node C:\Users\shcop\projects\metrics-tmp\count.js` (`git rev-list --count e77504b`) |
| Total commits at Step 14 (`82c3cc2`) | 132 | `git rev-list --count 82c3cc2` |
| Total commits at AFTER REFACTOR (`862d9fa`) | 136 | `count.js` (`git rev-list --count 862d9fa`) |
| Total commits at PR #1 merge (`9912e34`) | 137 | `git rev-list --count 9912e34` |
| Total commits at NOW (`20b868b`) | 369 | `count.js` (`git rev-list --count 20b868b`) |
| Total commits in `performance_review` | 8 | `git -C C:\Users\shcop\projects\performance_review log --oneline` |

### Code Size, Classes, Methods, and Functions

| Metric | Value | Source |
|---|---:|---|
| `rules/` files excl. bundle (BEFORE / AFTER / NOW) | 0 / 22 (21 `.js`) / 38 (37 `.js`) | `count.js` (`git ls-tree -r --name-only <hash>`) |
| `rules/` class files (BEFORE / AFTER / NOW) | 0 / 19 / 27 | `count.js` |
| `rules/` data files (BEFORE / AFTER / NOW) | 0 / 0 / 8 (995 lines) | `count.js` |
| `rules/` total JS lines excl. bundle (BEFORE / AFTER / NOW) | 0 / 2,654 / 12,025 | `count.js` |
| `rules/rules.bundle.js` lines (AFTER / NOW) | 2,666 / 12,039 | `count.js` |
| `rules/` classes total (BEFORE / AFTER / NOW) | 0 / 25 / 42 | `count.js` (independent recount #1 confirmed 42) |
| `rules/` base classes / subclasses (AFTER) | 19 / 6 | `count.js` |
| `rules/` base classes / subclasses (NOW) | 30 / 12 | `count.js` |
| `rules/` total class methods (AFTER / NOW) | 385 / 1,119 | `count.js` |
| Top 5 classes at AFTER by methods | `Player` (82), `Game` (69), `Attributes` (25), `Wallet` (20), `Round` (18) | `count.js` |
| Top 5 classes at AFTER by lines | `Game` (534), `Player` (214), `Attributes` (136), `JudgedTrial` (111), `Trial` (104) | `count.js` |
| Top 5 classes at NOW by methods | `Game` (215), `MirrorTrial` (103), `SetupCrew` (89), `Player` (87), `GauntletTrial` (60) | `count.js` |
| Top 5 classes at NOW by lines | `Game` (2,341), `SetupCrew` (1,466), `DanceCrew` (829), `MirrorTrial` (727), `GauntletTrial` (510) | `count.js` |
| `game.js` lines (BEFORE / AFTER / NOW) | 844 / 568 / 718 | `count.js` (independent recount #2 confirmed 844 at BEFORE) |
| `game.js` top-level functions (BEFORE / AFTER / NOW) | 84 (65+19, IIFE) / 85 (54+31) / 90 (61+29) | `count.js` |
| Screen/view `.js` files (BEFORE / AFTER / NOW) | 1 (844 lines) / 7 (1,390 lines) / 28 (6,023 lines) | `count.js` |
| `game-content.js` lines (NOW) | 214 | `count.js` |
| `rules/bots.js` lines (AFTER / NOW) | 184 / 542 | `count.js` |
| `CLAUDE.md` lines / `docs/class-diagram.md` lines (NOW) | 256 / 635 | `read_file` on `CLAUDE.md` and `docs/class-diagram.md` |
| `Tests/v2_balance/sim_v2.py` lines / `performance_review/sim/exit_protocol_sim.py` lines | 265 / 275 | `read_file` |

### Multiplayer & Build Files (NOW)

| Metric | Value | Source |
|---|---:|---|
| `base44/actors/game/entry.ts` lines | 53 | `count.js` |
| `base44/actors/game/server.js` lines | 1,010 | `count.js` |
| `base44/actors/game/rules.bundle.js` lines | 12,039 | `count.js` |
| `base44/config.jsonc` lines | 7 | `count.js` |
| `net-client.js` / `net-config.js` lines | 555 / 6 | `count.js` |
| `tools/build-actor.js` / `tools/build-site.js` lines | 15 / 107 | `count.js` |
| Core multiplayer server + client proxy lines (3 files, Ben solo) | 1,618 | `base44/actors/game/server.js` (1,010) + `base44/actors/game/entry.ts` (53) + `net-client.js` (555) |
| Authored multiplayer runtime/config/build/doc lines (10 files, excl. bundle) | 1,881 (1,618 core + 263 supporting; 1,804 Ben-only) | Core 3 files (1,618) + 7 supporting files (263): `base44/config.jsonc` (7), `net-config.js` (6), `tools/build-actor.js` (15), `tools/build-site.js` (107), `docs/net-protocol.md` (51), plus Kimi (`[Team, Hannah Ziegler]`): `online-state-sig.js` (52) and `rules/ReadyCheck.js` (25, ported by Ben) |
| Multiplayer test files total lines (6 files) | 3,107 | Sum of newline counts across `check_actor.js` (921), `check_next_wake.js` (219), `check_bundle_scramble.js` (1,318), `check_rules_class_guard.js` (260), `check_team_count.js` (181), `check_team_switch.js` (208) |
| `REFUSED_METHODS` in `server.js` | 9 | `read_file` on `base44/actors/game/server.js` lines 15-25 |
| `net-client.js` `READ_METHODS` / `DROPPED_METHODS` | 52 / 34 | Node regex count on `git show 20b868b:net-client.js` |
| `Tests/check_actor.js` / `check_next_wake.js` / `check_rules_class_guard.js` checks | 21 / 3 / 100 | `node Tests/check_actor.js`, `node Tests/check_next_wake.js`, `node Tests/check_rules_class_guard.js` |
| Online-path jsdom checks in `Tests/check_screens.js` | 18 (across runs 35, 36, 38, 41) | Node count on `git show 20b868b:Tests/check_screens.js` |
| Actor tick interval / lobby timer / throttle / immediate floor | 100 ms / 120,000 ms / 500 ms / 100 ms | `entry.ts:7`, `server.js:6-8` |
| Min players before bot fill / implicit max humans (8 bird names) | 16 (24 bot names) / 33 (34 throws) | `rules/Team.js:5-13, 69-75`, `Tests/check_team_count.js:79-80` |
| NOW Graduation Total (`GRAD_TOTAL`) | 23 (`GRAD_MIN = 2`) | `rules/PathTracker.js:4, 76`, `rules/Player.js:19, 298`, commit `20b868b`, `CLAUDE.md:169, 197, 256` |
| Kamouyon Vinson audio files ported (`c0f0674`, `459423b`) | 14 audio files (5 `.mp3` + 9 `.wav`) + `sound.js` (79 lines) | `git show --stat c0f0674`, `count.js` |

### Tests, Save/Load, Randomness, and Balance

| Metric | Value | Source |
|---|---:|---|
| `Tests/check_*.js` files (BEFORE / AFTER / NOW) | 0 / 9 / 37 | `count.js` |
| `Tests/baseline/*.txt` files (BEFORE / AFTER / NOW) | 0 / 7 / 25 | `count.js` |
| `TESTS` in `tools/baseline.js` (BEFORE / AFTER / NOW) | 0 / 8 / 32 (22 snapshot + 10 `NO_SNAPSHOT`) | `count.js`, `tools/baseline.js` |
| `package.json` scripts (BEFORE / AFTER / NOW) | 0 / 4 / 8 | `count.js` |
| Guard check files (NOW) | 3 (`check_screen_rules`, `check_rules_guard`, `check_rules_class_guard`) | `count.js` |
| Classes with `toJSON` / `fromJSON` (AFTER) | 12 / 9 | `count.js` |
| Classes with `toJSON` / `fromJSON` (NOW) | 29 / 27 | `count.js` |
| `npm test` on NOW | 32 passed, 0 failed, 19.44 s | `npm test` in detached worktree at `20b868b` |
| `npm run test:bundle` on NOW | 8 passed, 0 failed, 2.57 s (1.74 s internal), 42 classes renamed | `npm run test:bundle` in detached worktree at `20b868b` |
| `npm run test:screens` run 1 on NOW | 429 passed, 2 failed (flaky throttle + console check), 212.39 s | `npm run test:screens` in detached worktree at `20b868b` |
| `npm run test:screens` run 2 on NOW | 431 passed, 0 failed, 202.62 s, 41 runs | `npm run test:screens` rerun in detached worktree at `20b868b` |
| `Tests/check_save.js` verified saves (NOW baseline) | 8,271 action saves (20 games) + 87 deadline saves (15 timers), 25 passed, 11.4 s | `Tests/baseline/check_save.txt` |
| `Math.random()` in `rules/` (AFTER / NOW) | 1 (`Rng.randomSeed()` only; 0 gameplay) / 1 (`Rng.randomSeed()` only; 0 gameplay) | `count.js` |
| `Math.random()` in screen files (BEFORE / AFTER / NOW) | 15 (0 tagged) / 14 (0 tagged) / 16 (16 tagged `// cosmetic-ok`) | `count.js` (independent recount #3 confirmed 16/16) |
| `Math.random()` in `net-client.js` (NOW) | 1 (fallback client ID) | `count.js` |
| Screen-state violations audited / fixed by Step 14 | 42 audited (`V-01` to `V-42`), 39 gone + 3 partial at Step 14 | `docs/screen-state-plan.md`, `docs/code-analysis.md` |
| `check_rules_class_guard.js` pre-existing allowlist | 61 entries covering 64 live lines | `Tests/check_rules_class_guard.js:23` |
| `Tests/v2_balance/` Python study volume (`49682d1`, `e77504b`, Ben Coppage) | 1,286,400 simulated games (1,800 orders in `search.py` = 720,000; 24 in `verify.py` = 144,000; 96 combos in `grid.py` = 230,400; 23 jobs in `gen_data.py` = 184,000; `diag.py` = 8,000) | `git show e77504b:Tests/v2_balance/{search,verify,grid,gen_data,diag}.py` |
| `performance_review/sim/exit_protocol_sim.py` default run (`be0181d`, Ben Coppage) | 24,000 simulated games (24 settings x 1,000 games) | `C:\Users\shcop\projects\performance_review\sim\exit_protocol_sim.py:267-271` |
| `check_balance.js` simulation volume & typical pooled result | 2,000 games x 6 settings = 12,000 games; typical pooled 68.3% grad, 2.3-pt gap (PASS; target 1 to 3 pts) | `Tests/check_balance.js`, `Tests/baseline/check_balance.txt` |
| `check_cheese.js` / `check_teams.js` volume | 2,000 games/setting / 1,000 games x 3 headcounts = 3,000 games (0.7-pt team-size spread) | `Tests/check_cheese.js`, `Tests/baseline/check_teams.txt` |
| Merge conflict dry run (`main` into `levels-4-6`) | 31 conflicted files (14 CRLF-only, 4 old Level 3, 13 Ready Check), 12 broken dependencies | `docs/merge-report.md` |

### Author & Contribution Metrics

| Metric | Value | Source |
|---|---:|---|
| `Ben Coppage` commits on `origin/base44-setup` | 295 (283 non-merge, 12 merge) | `git log origin/base44-setup --numstat` |
| `bcoppage-IC` commits on `origin/base44-setup` | 5 (0 non-merge, 5 merge) | `git log origin/base44-setup --numstat` |
| `Kimi <kimi@moonshot.ai>` commits on `origin/base44-setup` | 68 (57 non-merge, 11 merge) | `git log origin/base44-setup --numstat` |
| `Myia Mack` commits on `origin/base44-setup` | 1 (1 non-merge) | `git log origin/base44-setup --numstat` |
| `Ben Coppage` lines added / removed (`rules/`, screens, `Tests/`, `docs/`) | `rules/`: +11,380/-2,912; screens: +6,109/-2,744; `Tests/`: +23,500/-2,179; `docs/`: +6,056/-2,421 | `git log origin/base44-setup --numstat` (non-merge) |
| `Kimi` lines added / removed (`rules/`, screens, `Tests/`, `docs/`) | `rules/`: +8,328/-3,959; screens: +4,301/-1,846; `Tests/`: +11,853/-6,051; `docs/`: +2,098/-1,893 | `git log origin/base44-setup --numstat` (non-merge) |
| `Myia Mack` lines added / removed (screens, `docs/`) | screens: +844/-0; `docs/`: +707/-0 | `git log origin/base44-setup --numstat` (non-merge) |
| `Co-Authored-By` trailers naming AI / human | 0 AI / 2 human (`Kamouyon Vinson <kvinson@icstars.org>`) | `git log --all --format="%(trailers:key=Co-Authored-By)"` |
| Files created by Ben (`rules/`, screens, tests, tools/mp, docs) | 25 `rules/` (29 classes at NOW), 19 screens (incl. ported `sound.js`), 28 tests, 10 mp/tools, 16 docs | `git log --diff-filter=A` + `--follow` for archived docs |
| Files created by Kimi (`rules/`, screens, tests/tools) | 13 `rules/` (13 classes at NOW), 8 screens, 11 tests/tools | `git log --diff-filter=A` |

### Independent Verification Recounts (3 Random Checks)

1. **`rules/` class count at NOW (`20b868b`):** Recounted with `git grep -c "^\s*class " 20b868b -- "rules/*.js" ":!rules/rules.bundle.js"`. Sum across 27 matching files = **42 classes**. Matches `count.js` (**42**).
2. **`game.js` line count at BEFORE (`e77504b`):** Recounted with `(git show e77504b:game.js | Measure-Object).Count`. Result = **844 lines**. Matches `count.js` (**844**).
3. **`Math.random(` calls in screen files at NOW (`20b868b`):** Recounted with `git grep -n "Math\.random(" 20b868b -- "*.js" "pages/*.js" ":!net-client.js" ":!net-config.js" ":!rules/*"`. Found 14 matching lines containing **16 calls** (`effects.js`: 6, `exit-cutscenes.js`: 3, `gauntlet-view.js`: 3, `world-map.js:190`: 3, `game.js:549`: 1), all **16** tagged `// cosmetic-ok`. Matches `count.js` (**16 / 16**).

---

## 14. Raw Highlight Material

1. **[Solo]** Accomplished extracting teammate Myia Mack's single-file prototype (`b3bf137`) into an object-oriented rules engine / measured by moving from 0 rule files and 0 classes to 19 class files (21 `.js` files, 2,654 lines) and 25 classes while shrinking `game.js` from 844 to 568 lines / by doing a 14-step refactor (`5ae8a3c` to `82c3cc2`) with baseline checks after every step.
2. **[Team]** Accomplished scaling the game from 1 playable level to all 7 playable levels / measured by growing the engine to 37 `.js` rule files (12,025 lines), 42 classes (1,119 methods), and 28 screen/view files (6,023 lines) across 369 commits / by building Levels 2 and 3 in OOAD (`76e826b`, `fe80f93`) and integrating `[Team, Hannah Ziegler]` Levels 1 (Fallout Shelter), 4, 5, 6, and 7 (via Kimi) and Kamouyon Vinson's audio.
3. **[Ben solo]** Accomplished deterministic, fixed-seed regression testing / measured by 32/32 checks passing in `npm test` (19.44 s), including 22 exact line-by-line snapshot comparisons / by building `rules/Rng.js` (saveable mulberry32 PRNG) and `tools/baseline.js` (`6129a92`).
4. **[Ben solo]** Accomplished full-state save and load at every round step and mid-trial / measured by 8,271 action saves across 20 games and 87 passed-deadline saves across all 15 timers passing in `Tests/check_save.js` / by implementing plain-JSON `toJSON`/`fromJSON` serialization, saveable RNG state, and deadline-based timers on an injected clock (`62cfb5a`).
5. **[Ben solo]** Accomplished eliminating client-owned game state to make the engine server-ready / measured by resolving 39+ of 42 audited screen-state violations (`V-01` to `V-42`) and achieving 0 gameplay `Math.random()` calls in `rules/` and 16/16 screen calls marked `// cosmetic-ok` / by executing the 14-step screen-state cleanup (`3f3faf6` to `a6ca477`) and adding `Tests/check_screen_rules.js` (`86342f7`).
6. **[Ben solo]** Accomplished catching a production Base44 bundler crash and preventing regressions / measured by passing `npm run test:bundle` (8/8 checks, 42 classes scrambled, all 7 real trials and 7 mid-trial saves identical in 2.57 s) plus `Tests/check_rules_class_guard.js` / by replacing `C.name` registration with explicit string names in `Trial.register` (`52c7bcc`), writing a zero-dependency class scrambler test (`0c029e6`), and enforcing static `instanceof` guards (`f08ef18`).
7. **[Ben solo]** Accomplished building a multiplayer Base44 actor and WebSocket client proxy / measured by 1,010 lines in `base44/actors/game/server.js`, 53 lines in `entry.ts`, 555 lines in `net-client.js`, 9 refused engine methods, and passing `Tests/check_actor.js` and `Tests/check_next_wake.js` / by implementing authoritative state storage, 120 s no-host lobby timers, `Game.nextWakeAt()` scheduled wakes, Google OAuth room-code redirects, and a JavaScript `Proxy` mirror (`10b30f1`, `eccf8c4`, `3e3f7a7`, `7474fc7`).
8. **[Ben solo]** Accomplished automated end-to-end browser verification / measured by growing `Tests/check_screens.js` from 1 replay-timer test (`3737150`) to 431 passing assertions across 41 jsdom runs covering all 7 levels and online attendance flows / by fixing a stale-timer freeze (`a42ed7a`) and expanding jsdom tests alongside every screen change.
9. **[Solo]** Accomplished balancing a 3-role asymmetric game economy with Monte Carlo simulation before refactoring / measured by 1,286,400 Python simulated games across 1,800 level orders and 96 rule combinations in `Tests/v2_balance` (plus 24,000 games per run in `performance_review`), 12,000 seeded JS games in `Tests/check_balance.js` reaching 68.3% typical graduation and a 2.3-point type gap (within the 1 to 3 point target), and 3,000 games in `check_teams.js` showing 0.7-point team-size spread / by building Python (`be0181d`, `49682d1`, `e77504b`) and Node balance/cheese simulators and tuning level orders, costs, abilities, and graduation totals.
10. **[Ben solo]** Accomplished rebuilding a teammate's monolithic Level 3 prototype into modular OOAD code / measured by replacing inline `game.js` state with `MirrorTrial` (103 methods), 3 private parts (`MirrorLobby`, `SetupCrew`, `DanceCrew`), `mirrorData.js` (225 lines), 2 view files, and 7 test suites / by reading Hannah Ziegler's reference commit (`cdf3eff`) read-only and rebuilding it across Steps 0 to 10 (`ba8451f` to `fe80f93`).
11. **[Ben solo]** Accomplished breaking a circular dependency between `Game` and `Bots` / measured by 0 imports of `bots.js` in `rules/Game.js` and full bot support across all 7 levels / by replacing direct bot calls with 8 lifecycle hooks on `Game.hooks` (`8745c9b`).
12. **[Ben solo]** Accomplished zero-dependency multi-target JavaScript bundling / measured by compiling 37 ES modules into `rules/rules.bundle.js` (12,039 lines) for `file://`, Node tests, Base44 actor (`build:actor`), and static site (`build:site`), verified by `Tests/check_bundle.js` / by writing `tools/build-rules.js`, `tools/build-actor.js`, and `tools/build-site.js`.
13. **[Ben solo]** Accomplished resolving a 31-file divergent branch merge cleanly / measured by reducing 31 conflicted files (14 CRLF-only flips, 4 old Level 3 clashes, 13 Ready Check files) and 12 broken dependencies to a clean PR #4 merge (`264f2d3`) / by running an in-memory `git merge-tree` audit (`docs/merge-report.md`), porting only `ReadyCheck` onto `levels-4-6`, and recording `main` with `-s ours`.
14. **[Ben solo]** Accomplished separating UI content and views out of the main script / measured by extracting 7 dedicated files (`game-content.js`, `effects.js`, `trial-registry.js`, `sabotage-view.js`, `stats-view.js`, `hud-view.js`, `gift-view.js`) on Dec 6 while holding `game.js` to 718 lines across a 7-level multiplayer app / by enforcing the `game.js` extraction rule in `CLAUDE.md`.
15. **[Ben solo]** Accomplished implementing dynamic team dealing and live Open Floor team switching / measured by passing `Tests/check_team_count.js` and `Tests/check_team_switch.js` and removing hardcoded 4-team lookups (`TEAM` / cached `MYTEAM`) / by adding seeded `Team.deal` (`49936e0`), `switch-view.js` (`d1e96cc`), and live `G.teamOf(ME)` reads.
16. **[Ben solo]** Accomplished diagnosing and fixing online attendance and broadcast race bugs / measured by closing 5 online audit bugs (`d42608c`), 4 display bugs (`b1d8fe3`), and 7 attendance check-in bugs (`d3aa341`) with jsdom online tests (Run 38) / by adding 100 ms floored immediate action broadcasts (`cd39a9d`, `b5a95e3`) and fixing paused-step dialog and reload handling.
17. **[Ben solo]** Accomplished building Level 2 Split Brief end to end / measured by 1 `SplitBriefTrial` class (40 methods, 298 lines), `rules/scenarios.js` (58 lines), `splitbrief-view.js` (301 lines), and 4 dedicated test suites (`check_scenarios`, `check_split_brief`, `check_split_timing`, `check_split_bots`) / by implementing seeded card/letter remapping, capped team notes, 90 s twist timing, and bot hooks (`f771611` to `b013d09`).
18. **[Solo]** Accomplished structured AI agent orchestration and technical documentation (per Ben, not provable from git; 0 AI `Co-Authored-By` trailers after `44ff074`) / measured by 16 authored docs (including 256-line `CLAUDE.md`, 635-line `docs/class-diagram.md`, `docs/archive/refactor-progress.md`, `docs/screen-state-plan.md`, `docs/net-protocol.md`) and 3 automated static guard tests run on every `npm test` / by directing Claude Code and Antigravity one step per session using a separate planning chat, writing each prompt, reviewing each result, approving each merge, and enforcing automated guard checks.
19. **[Team, Hannah Ziegler]** Accomplished delivering Levels 4, 5, 6, 7, replacement Level 1 Fallout Shelter (`9db370b`..`e50caaa`), and Dec 6-7 trial updates (`8a5d6ae`, `cdff5e2`, `8d67bf6`, `f43a1ba`, `d7a72ff`) into the shared architecture / measured by 13 new classes across 13 `rules/` files (including `ReadyCheck`), 8 view files, and 10 test suites authored by Kimi (`kimi@moonshot.ai`) under Hannah Ziegler's design/build track, reviewed, tuned, and merged by Ben Coppage / by using `Trial.register()` plugins, plain data files, and standing baseline/guard checks.
20. **[Team]** Accomplished integrating custom game soundtrack and sound effects without breaking screen rules / measured by 14 audio files (5 `.mp3` tracks, 9 `.wav` effects) and `sound.js` (79 lines) passing `Tests/check_screen_rules.js` / by porting teammate Kamouyon Vinson's PR #3 audio work onto `main` with memory-only mute state and `Co-authored-by` attribution (`c0f0674`, `cece821`, `459423b`).

---

## 15. Glossary

- **Actor (Base44 actor):** A cloud-hosted server object that holds one live game room in memory, saves state when idle, and wakes up on timers or player messages.
- **Allowlist:** A fixed list of known, approved exceptions that an automated rule checker permits while blocking any new violations.
- **Base class:** A parent blueprint class that holds shared behavior that child subclasses reuse.
- **Baseline check:** A test that compares today's exact program output against a saved reference file to catch unintended changes.
- **Bundle (`rules.bundle.js`):** One combined JavaScript file built from many smaller module files so browsers can load it without a web server.
- **Class:** A code blueprint that bundles related data and functions (methods) into one unit.
- **Cohesion:** How focused a class or file is on doing one clear job instead of mixing unrelated tasks.
- **Composition:** Building a larger object out of smaller private helper objects it owns.
- **Coupling:** How tightly two pieces of code depend on each other; looser coupling makes changes safer.
- **CRLF / LF:** Two different invisible characters operating systems use to mark the end of a line of text (Windows uses CRLF; Unix/Mac use LF).
- **Dependency injection:** Passing helpers like a clock or random-number generator into a class from outside so tests can control them.
- **ES modules:** Standard JavaScript files that explicitly share code using `import` and `export` statements.
- **Facade:** One front-desk class that gives callers a simple interface in front of many internal helper classes.
- **Guard test:** An automated check that scans source code to enforce engineering rules before code is merged.
- **IIFE (Immediately Invoked Function Expression):** A JavaScript wrapper function that runs right away to keep its variables out of the global scope.
- **`instanceof`:** A JavaScript check that tests whether an object was created by a specific class.
- **jsdom:** A lightweight simulated browser environment in Node.js used to test web screens without opening Chrome.
- **Method:** A function defined inside a class that reads or updates that class's data.
- **Monte Carlo simulation:** Running thousands of simulated games with random inputs to measure win rates and spot balance problems.
- **OOAD (Object-Oriented Analysis and Design):** Organizing software around classes and objects that each own specific data and responsibilities.
- **Polymorphism:** Letting callers run the same method on different subclasses so each subclass applies its own rule without `if/else` type checks.
- **Private field (`#field`):** Data inside a JavaScript class that external code cannot read or overwrite directly.
- **Proxy:** A wrapper object that intercepts calls on one object and forwards them elsewhere, such as over a network connection.
- **Seeded RNG (Random Number Generator):** A random number function that produces the exact same sequence of numbers every time it starts from the same seed number.
- **Serialization (`toJSON` / `fromJSON`):** Converting live program objects into plain JSON text to save or send over a network, and rebuilding them later.
- **Subclass (`extends`):** A child class that inherits shared code from a base class and customizes specific parts.
- **WebSocket:** A persistent two-way internet connection between a player's browser and a game server for real-time updates.
- **Worktree (`git worktree`):** A separate temporary working folder linked to the same Git repository so tests can run cleanly without changing the main folder.

---

## 16. Limits

### Unconfirmed Items

- **AI coding tools used on Ben's commits:** **UNCONFIRMED from git metadata alone.** Git history carries 0 AI `Co-Authored-By` trailers because commit attribution was turned off on Nov 15 (`44ff074`, `.claude/settings.json`). Per Ben (not provable from git), Ben built the code by directing AI coding agents (Claude Code and Antigravity), one step per session, writing each prompt, reviewing each result, approving each merge, and using a separate planning chat to settle rules first.
- **Kimi (`Kimi <kimi@moonshot.ai>`) commits attribution:** Project docs (`CLAUDE.md`, `docs/code-analysis.md`, `docs/team-features-check.md`) tie Kimi's `levels-4-6`, Level 1 Fallout Shelter (`9db370b`..`e50caaa`), and Dec 6-7 follow-up commits (`8a5d6ae`, `cdff5e2`, `8d67bf6`, `f43a1ba`, `d7a72ff`) to Hannah Ziegler's work (`[Team, Hannah Ziegler]`), while git author metadata records `Kimi <kimi@moonshot.ai>` and Ben Coppage as merger.
- **Graduation Total (`23`) across NOW code, `CLAUDE.md`, and `origin/main`:** At NOW (`20b868b` on `origin/base44-setup`), `rules/PathTracker.js:4` defines `const GRAD_TOTAL = 23, GRAD_MIN = 2;` (last changed by Ben Coppage in `20b868b`). `CLAUDE.md` at `20b868b` agrees with `23` at every graduation reference (lines 169, 197, and 256; line 134's `"starting total 24"` is character-creation starting stats, not graduation total). Note that `origin/main` (`83258e7`, PR #8) still holds the earlier `26` because `base44-setup` has not merged into `main`. Type gap at Graduation Total `23` is **UNCONFIRMED**: `CLAUDE.md` line 256 states `"Graduation total 23: type gap not re-measured."`, and `Tests/baseline/check_balance.txt` (68.3% grad, 2.3-pt gap) predates `20b868b`.
- **Live Base44 cloud deployment state:** **UNCONFIRMED.** This audit is read-only and offline with respect to Base44 cloud services; actor build, client proxy, and unit/scramble tests were verified locally, not against live Base44 WebSockets.

### Disagreements Between `CLAUDE.md` (and `README.md`) and NOW Code (`20b868b`)

1. **`CLAUDE.md` class table (lines 92-115) and file map (line 117) omit 8 classes:** The table covers 34 classes and does not list `ReadyCheck` (`rules/ReadyCheck.js`), `PlaceholderPuzzle` (`rules/Level7Parts.js`), or the 6 Level 7 puzzle classes in `rules/Level7Puzzles.js` (`FinishLinePuzzle`, `BadgeBarcodePuzzle`, `EavesdropPuzzle`, `WipedBoardPuzzle`, `SoftenMessagePuzzle`, `EscapeLoopPuzzle`). Line 117 also omits `rules/ReadyCheck.js` by name. (All 8 classes do appear in `docs/class-diagram.md`.)
2. **`CLAUDE.md` Levels table (lines 149-157) vs `rules/Round.js` `LEVELS`:** `CLAUDE.md` lists Level 2 trial as `"Split Brief"` and Level 4 trial as `"Testing challenge"`, while `rules/Round.js` still stores `trialName: "Prioritize against a timer"` for Level 2 and `trialName: "Geek Week"` for Level 4.
3. **`CLAUDE.md` screen file list (line 51) vs `Tests/check_screen_rules.js`:** `CLAUDE.md` lists 28 screen files. `Tests/check_screen_rules.js` lists only 24 of those in `REQUIRED_SCREEN_FILES` (omitting `sabotage-view.js`, `stats-view.js`, `hud-view.js`, and `gift-view.js`, though all 4 are still auto-discovered and scanned). Also, `net-config.js` is not in `EXCLUDED_FILES`, so `check_screen_rules.js` scans it even though `CLAUDE.md` lists it outside Screen files.
4. **`CLAUDE.md` class-diagram sync rule (line 38) vs `docs/class-diagram.md` (line 634):** `docs/class-diagram.md` says `(updated from commit 8b870d2)`, two commits behind `20b868b` (`60f8565` and `20b868b` edited `rules/gauntletData.js` and `rules/PathTracker.js`).
5. **`CLAUDE.md` line 74 wording:** Describes Client Design A in future tense (`"about 55 call sites change"`), whereas `net-client.js` (555 lines) is already implemented.
6. **`README.md` is stale:** Still reflects the Level 3 milestone (claims single-player prototype covering Levels 1 to 3, 19 baseline checks, and 154 screen test checks instead of all 7 levels, Base44 multiplayer, 32 baseline checks, and 431 screen test checks).

### Known Bugs, Flaky Checks, and Parked Items (from `CLAUDE.md`)

- **Flaky screen test check:** `Tests/check_screens.js` attendance 1 s mouse-move throttle check (`performance.now()` vs `Game` clock) failed on run 1 (429/431) and passed on rerun (431/431), matching the rerun rule documented in `CLAUDE.md` line 127.
- **Known online bugs (not fixed yet):** An idle player can let a bots-only Ready Check pass; reconnect and reload may be broken; joining a shared game from the plain site link (no `?room=`) is not built.
- **Unbuilt approved items:** Duplicate human display-name rejection on `hello`/`character` and removing `"No real names."` copy; showing placed + bonus + total on point screens; showing type drawbacks before picking on `V[3]`.
- **Known balance limits:** Balance depends on near-even trial win rates and random guessing; with 0 Contrarians, Independents cannot finish Auditor; sabotage victims graduate less often; Contrarian switcher edge is intentionally kept; parked balance issues include all-Cooperative lobbies, odd team counts, aware spending trailing typical, Independents leading at high Contrarian counts, and small team-size vote gaps.
- **Parked features:** Per-player view privacy, shared walking on Open Floor, human host mode controls, difficulty dials, clue special abilities, engine auto-dials, no-repeat prompts across games, and Ollama prompt generation.
