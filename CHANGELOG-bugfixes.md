# Shadow Academy — Bug-Fix Changelog

**Build:** `shadow-academy.html` (single file, no dependencies)
**Scope:** every finding from the QA pass, Critical → Minor, fixed and re-verified in a real browser through the game's own UI (Playwright, 430×932 mobile viewport, HTTP-served — not `file://`).

---

## Critical

### 1. Error storm on every screen after the first render
- **Cause:** `updateHUD()` wrote `hudName.innerHTML = …`, which destroyed the nested `#hudRank` element. The very next line, `$("hudRank").textContent = rankName()`, then threw on *every* render after the first, leaving the HUD half-updated and filling the console with errors.
- **Fix:** `updateHUD()` now rebuilds `hudName.innerHTML` *including* `<small id="hudRank">`, and the stale trailing assignment is gone.
- **Verified:** `hudRank` still exists after 5 forced re-renders; **0 pageerrors** at boot and after full playthroughs.

### 2. Chapter select soft-locks (Chapter II / Chapter III)
- **Cause:** `startAtChapter()` called `show(...)` and then `updateHUD()`-adjacent code that threw (see #1). The screen was drawn but the buttons never got wired, so every click did nothing.
- **Fix:** root cause was #1; `startAtChapter` also now passes `{keepInput:true}` so the chapter's own input handling survives the transition.
- **Verified:** selecting Chapter II and Chapter III from the title screen both advance into a live hub.

### 3. Defeat spiralled into unwinnable states
- **Cause:** losing a fight deducted HP but never capped wounds or restored stamina, so a second loss was near-certain and a third could leave the character permanently dead-ish.
- **Fix:** defeat now records `beaten`, caps `G.wounds` at 3, restores HP to 60% of max, stamina to 50%, and applies 義 −8. Defeat text now explains the infirmary recovery and the 義 cost.
- **Verified:** two consecutive deaths → HP 46/77, 2 wounds, play still continues.

### 4. Boss loss silently dumped the player into the hub
- **Cause:** combats were written `onWin`-only. Losing a story boss (e.g. Gennosuke) fell through with `C` already cleared, so the mission was never recorded and the narration simply stopped.
- **Fix:** `defeat()` captures `C.boss` / `C.name` before clearing state; when no `onLose` exists it routes to the hub with an explicit *"…left you alive on purpose…"* passage.
- **Verified:** losing the Gennosuke duel now produces a written outcome instead of a silent dump.

---

## Major

### 5. 義/悪 axis was not actually wired
- **Cause:** all Chapter I content called `honor()`, which moved a separate `G.honor` counter, while Chapter II/III displayed `G.gi`. Early choices therefore had no visible effect on the axis that matters.
- **Fix:** `honor(n)` now routes through `gi(n)`, and `gi()` mirrors `G.honor = G.gi` for legacy reads.
- **Verified:** Chapter I blade/kind branch 義 64→75; shadow/no-blood branch 64→72.

### 6. 義 saturating by mid-Chapter II (side effect of #5)
- **Cause:** with both chapters feeding one axis, the positive sources alone pushed 義 to 100 before Chapter III, so the ending bands stopped discriminating.
- **Fix:** `gi()` now applies diminishing returns — a deed lands at full weight near the middle of the axis and proportionally less near 0 or 100 (`step = n × min(1, room/50)`), with a floor of ±1 so any deed still registers.
- **Verified:** kind-play trail 66→99 across 19 deeds (no pinning); cruel-play trail 59→8; a fresh 64 still moves +14 → 78.

### 7. Arrows were infinite
- **Cause:** the bow attack never decremented `G.arrows`.
- **Fix:** bow attacks consume an arrow, warn on an empty quiver, and halve damage at 0.
- **Verified:** 14 → 11 arrows over three shots.

---

## Minor

| # | Issue | Fix |
|---|---|---|
| 8 | Chapter III budget said "four days… fifth" but code allowed 6 steps | Prose, `ch3DaysLeft()` (4→6), hub warning (`>=4`→`>=6`, "fifth day"→"last day"), too-late prose, the *Too Late* heading, and both *"four days, one old man"* card subtitles all reconciled to six days / seventh |
| 9 | Prep actions didn't say they cost a day | "THE APPROACH" separator now interpolates the live count: *"each costs a day. You have N."* |
| 10 | `undefined` rendered as a menu separator | two `{sep:""}` placeholders given real labels (`ELSEWHERE`) |
| 11 | Wrong glyph in the account-book result (`業`), and `疑 −6` on the barracks | corrected to `義` and `悪 −6` |
| 12 | "Nameless Drifter" stuck in the title list after naming the character | `titleList()` helper drops it once `G.name` is set; all 5 render sites switched |
| 13 | "six names" contradicted the four names actually listed | corrected in **three** places (two Gennosuke branches + the Chapter II end recap) |
| 14 | Ladder opponents showed generic names ("Rung 1") | all 10 rungs named (Hideo the Patient … Sanada First of the School); `startCombat` now honours `opts.name` for any opponent |
| 15 | Gennosuke duel sub-choice didn't warn it's the hardest fight | subtitle now says so, and why the loud option exists |

---

## Verification summary

- **0 JS pageerrors** at boot, after each fix, and after every regression playthrough.
- Full Chapter I → II → III played through the UI: three contracts, mainland side work, the Iga Deserter, Chapter III prep, the assault, and the ending screen (name entry → epilogue).
- Endings exercised: **Unfinished** (lost on the beach) and **the win path** (named epilogue with school/companion fates).
- Chapter select into Chapters II and III; gating still refuses earlier chapters.
- No regression in: Chapter II side-mission 義 tracking, Chapter III prep → assault payoff, the three school fates, or the Chapter I end recap.
- Save compatibility: save key unchanged (`kageno_gakuen_save_v1`); new fields default safely for existing saves.
