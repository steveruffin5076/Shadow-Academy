# SHADOW ACADEMY — Full audit fix batch (F1–F14)

Applied 14 Dec 2026. All fourteen findings from the QA audit are closed. Every fix was
reproduced in a running browser before it was written and re-verified after.

**Zero open defects.** New safety net: `qa/asserts.py`, 15 assertions, exits non-zero on
failure — it caught two fresh bugs while this batch was being written.

## Critical

- **Shared enemy table was being mutated.** `startCombat(stats:…)` wrote onto `ENEMIES[key]`,
  so the prologue's practice numbers became every roadside ronin's numbers for the rest of
  the run — 29% weaker, paying 0 mon. Now reads from a copy.
- **Archery had no weapon gate.** All five bow techniques declared an arrow cost but no
  `weapon`, so a bow shot fired while you held a katana, eating an arrow and 4 stamina for
  nothing. Gated in the data (×11 skills) and enforced inside `useSkill`, not just the bar.
- **Balance path was a health farm.** The +15 HP / +8 stamina adoption bonus re-paid on every
  40-mon path switch — 2.7 HP per mon, cheaper than anything in the Armory.

## High

- **Rank ladder could stall permanently.** `checkRankUp` stepped one rung per call; a level
  40 player sat at Recruit forever. Now walks the whole ladder.
- **A failed save destroyed the existing save.** A quota error removed the key and wrote
  nothing. The last good save is now held in memory and restored.
- **16 scripted fights described the wrong enemy.** Hideo the Patient was narrated as "a
  swordsman with no pension and no lord" because `desc` was never overridden, only `name`.
  All sixteen now describe themselves.

## Medium / Low

- **The prologue answer is remembered.** `G.flags.answer` is written, and Shōan's "we shall
  see" is now payable later.
- **The "stayed down" lesson moved to the Ladder**, where a student can actually lose. It was
  unreachable in the tutorial (measured 0 losses in 16 runs at any survivable attack value).
- **Path selection no longer traps you.** All four plaques gate identically at level 5; the
  only-clickable option was previously Balance, the one path with a permanent stat grant.
- **Stale buttons are dead.** The action latch now disarms the whole bar, so attack + stance
  switch in the same tick can no longer resolve against a stance you left.
- **HUD bar relabelled `NEXT LEVEL`** — it measures XP, not rank. The real rank threshold is
  in the tooltip.
- **Rewards show the multiplier:** `+45 experience (18 × 2.1)` instead of a number the table
  could not explain.
- **`build.py --check-data`** diffs the `data/` exports against `src/game.js` and fails on
  drift. Every export carries a `_note` saying it is not a build input.

# SHADOW ACADEMY — The scene hands you one weapon; the fight offers one weapon

Applied 14 Dec 2026. Follow-up to the artwork build, in the same single-file package.

## The bug

The prologue has Shōan take a wooden practice sword from behind the gate, hand it to you, and take another for himself. Four lines later the fight was offering `Switch to Wakizashi · Switch to Yumi · Switch to Shuriken` and hitting with a katana — you were handed a length of oak and fought with a sword you did not own yet.

Two separate faults:

1. **The stance list** read every weapon in `G.owned` rather than what the scene gave you.
2. **The practice sword had the katana's numbers**, so the lesson also read `~15 damage · 12% crit` while the text said wooden.

## The fix

- `startCombat()` now carries an `only` option. Practice fights pass `only:"bokken"`, and the stance list renders `[C.only]` instead of the full rack. Guard, items, and flee are untouched — you are not locked out of options, you are locked into the weapon in your hands.
- `WEAPONS.bokken` is registered on demand: *Wooden Sword · 木刀 · dmg 13 · 8% crit*, with the line "A length of oak with a leather grip. It has never cut anything."
- `startCombat()` also accepts a `stats` override. A set-piece is not the enemy whose body it borrows.

## The second bug the fix exposed

With honest wooden numbers and a beginner's attack, borrowing the roadside ronin's stat line (`hp 56 · atk 15`) made the scripted lesson a **coin flip — 0 wins in 10 measured runs**. The old numbers only worked because the practice sword was secretly a katana.

The practice fight now declares its own set-piece stats: `hp 40 · atk 8 · def 1 · xp 36 · mon 0`.

Measured over 12 fresh runs: **12/12 won in 3–4 exchanges, health 84 → 77.** Three rounds of contact, a level-up, and Shōan's "that is the first time in four years" land where they should. Losing is still a real outcome (and still written for — *"You stayed down for exactly as long as it took to breathe"*), it is just no longer the default.

Kit is restored on both outcomes: you leave the lesson with the katana and all four weapons, and the next fight offers four stances.

# SHADOW ACADEMY — Artwork: favicon, chapter marks, icon vocabulary

Applied 13 Dec 2026. Still zero external assets — every addition is inline SVG or Unicode, so the game remains one downloadable file with no network requests.

## 1. Favicon

The tab showed a blank page icon. Now a data-URI SVG: a pale moon over two water lines, on the game's own `#0c0b09` background. ~400 bytes, no request, works from `file://`.

## 2. Chapter marks

Four hand-drawn inline SVGs at `viewBox 0 0 320 64`, in the same style as the existing title illustration:

| Mark | Where | What it draws |
|---|---|---|
| `island` | End of Chapter I | shoreline, a lone pine, a small figure with a spear, low moon |
| `road` | Chapter II / End of Chapter II | a road with milestones curving to a torii gate |
| `fortress` | Chapter III | three tiers stepping up, with a gold lamp at the top |
| `moon` | reserved | moon over two water lines |

They render at 100% width capped to 320px, so at a 320px viewport they shrink to 278px and cause no overflow.

## 3. Icon vocabulary

`◈` was doing 132 different jobs — shop, talk, travel, mission, recap — which is the visual equivalent of a shrug. The hub now sorts by eye:

| Glyph | Means | Was |
|---|---|---|
| `⬆` | The Ladder | `◈` |
| `◇` | Curriculum | `◈` |
| `⚒` | Armory, Market | `◈` |
| `✚` | Infirmary | `◈` |
| `◉` | Where You Stand (information) | `◈` |
| `❖` | The Ledger (records) | `◈` |
| `⚔` | Contracts and mainland trouble | `◈` |
| `◈` | now means *a person you can talk to*, and nothing else | — |

Ten distinct leading glyphs on the hub, all measured as single glyphs in the fallback serif (no tofu boxes).

## Verified
Favicon link present · all four marks render, 320px wide desktop / 278px at a 320px viewport, zero overflow · 11 screens clean of `undefined`/`NaN`/overflow · `regress.py`, `regress2.py` green · 0 JS errors.

File grew 264,145 → 265,7xx bytes — about 1.6 KB for everything.

---

# SHADOW ACADEMY — The coin now buys decisions

Applied 13 Dec 2026. Four changes, all aimed at one problem: income across a full run is ~370 mon, mandatory spend was ~90, so the player finished with a surplus and nothing to want. Every shop was furniture.

## 1. Decency now has a price, and you might not be able to afford it

`Dyke at Hirosato` already had a "pay for the timber with your own coin" road — and it was broken three ways: the 70-mon cost never appeared on the button, it was never disabled when you couldn't afford it, and clicking it with 0 mon printed *"It costs seventy mon and you have 0"* and dead-ended.

Fixed, and it now carries the thesis:

> **Pay for the timber with your own coin** · 義 +16 · **70 mon** — greyed out at "You do not have 70 mon"

Clicking it without the coin now offers the real choice instead of a dead end:

> *"Seventy mon. You have 40. You could take the timber by force, and the dyke would still hold. That is the whole of the choice, and it is not a moral one — it is whether you can afford to be decent."*

Three live options from there: take it by force (−14 義, +70 mon), mend it by hand (+12 義, 3 days), or walk away and leave the dyke rotten.

`sideMission()` now renders costs on every option and gates on them, so any future mission can carry a price the same way.

Also fixed: opening the Dyke and leaving via *Leave it* let you re-open it forever with the reward intact — the same bug family as the Ladder soft-lock. All three resolution paths now mark the job done.

## 2. Upkeep scales with the chapter

`1 mon/day` was a rounding error. It is now **1 / 2 / 3** across Chapters I / II / III, framed as the province getting harder to move through. Verified: 3 days costs 3 / 6 / 9 mon.

## 3. A sink that competes with the anvil

**Kanae's lesson — 80 mon, once:** *"+12 maximum health, and she stops treating you like a customer."* Sits in the Armory next to sharpening, so the player meets their first genuine "I cannot afford both" moment. Verified: hpMax 92 → 104, 500 → 420 mon, and the row becomes `✓ Kanae's lesson taken` on re-entry.

## 4. One enemy that punishes the one correct answer

New `guard_elite_braced` — **Braced Spearman**, 104 hp / atk 21 / def 12. Every third turn, if your last action was a heavy skill, he reads the wind-up and counters for ~17. Plain attacks, weapon switches and cheap skills give him nothing to read.

It's the only enemy in the game that makes spamming your best skill a mistake. Placed on the repeatable bandit nest and on the optional Chapter III gate kill, so it teaches the mechanic somewhere survivable.

---

# SHADOW ACADEMY — The ending now tells you what it needs

Applied 13 Dec 2026. No balance numbers changed.

## What the measurement found

The final battle was the one fight a player could be **mathematically unable to win, with no warning**. Player damage multiplies; Kuroda's armour is flat 16. Result, fixed stats (L9, atk+14, def+12), 4 trials each:

| Katana level | Result |
|---|---|
| 1 | L L L L |
| 2 | L L L L |
| 3 | W W W L |
| 4 | W W W W |

Weapon level alone decided the ending. A player who spent their coin on decoctions instead of the anvil could not win Chapter III, and nothing in the game said so.

## Fix 1 — the pre-fight scene is now honest

`bladeReadiness()` runs once, immediately before the beach, and prints one line based on where the player's blade actually is:

- **Level 1–2:** *"Your blade is at level 1. Against a man in dō armour that is not enough edge — you will be swinging at a wall. The school's smith would take 6 mon to fix that, and there is still time to walk back down and pay him."*
- **Level 3:** *"Serviceable against armour. The smith would still take 15 mon to make it better than serviceable."*
- **Level 4+:** *"Your edge is as fine as Kanae can make it. That is the only part of this you could have prepared better, and you did."*

It names the real cost from the live sharpening table, so the advice is actionable. It is not a gate — the player can still walk into the fight.

## Fix 2 — the Armory stops underselling itself

> was: *"Raise katana or wakizashi level by 1 (+8% damage per level)."*
> now: *"Katana or wakizashi +1 level (+8% damage). Against armour that is worth far more than it sounds — the men at the end of this story are armoured."*

Same number, honest framing.

## Fix 3 — attempted, measured, reverted

I tried softening the gear curve against heavy targets (0.05/level instead of 0.08 when enemy defence ≥ 14). Measured result was **worse**, not better:

```
Kuroda L9, wl3:  W L W   (was W W W before the change)
```

A shallower curve lowers damage at *every* level, so it deepens the cliff instead of compressing it. Reverted; the file is byte-identical to the version before that experiment apart from the two text fixes above. The right shape for that change would be capping enemy defence rather than flattening the gear curve — not attempted here, because it retunes every boss in the game and would need a full matrix re-run.

## Harness fixed

`qa/play_bosses.py` read `onWin`/`onLose`, which only fire when the *Continue* button is pressed — so every win was reported as `?`. It now reads the rendered text. All seven rows resolve. The `?` results in earlier reports were this bug, not the game.

---

# SHADOW ACADEMY — Full audit pass: Chapter II gate, dead code, HUD boundary

Applied 13 Dec 2026. Whole-file audit: every flag, every function, every CSS rule, every screen at every breakpoint.

## Chapter II now matches Chapter I

`The Iga Deserter` is marked `chapterEnd` and locked until `The Captain Who Left` **and** `The Province Ledger` are taken:

> *Shōan will not hand you this until the smaller work is done. What you learn on the other two roads comes with you.*

This was not cosmetic. Those two contracts set `defectorAlive` (puts Sekiguchi on the beach in the final battle) and `knowsKuroda` (read by the ending). Letting a player skip straight to Gennosuke quietly cost them half of Chapter III.

The mainland hub also gained the same paper counter Chapter I has (`THE SCHOOL'S PAPER · 1 of 3 taken`), the story contract sorts to the bottom, and the warning now names the right chapter:

> *"This is the school's own work. When it is finished, Chapter II is over and you move on. Anything left on the board stays on the board."*

Verified across four board states and both chapters.

## Dead code removed

Audited by reference count, not by eye:

| Removed | Why |
|---|---|
| `addTitle()`, `addChoices()`, `cLog()`, `giClass()` | zero call sites each |
| `.fill-gi`, `.fill-aku` | only consumer was `giClass()` |
| `--ink2`, `--ink3` | custom properties defined, never referenced |
| `G.flags.kurodaFirst`, `kurodaFought`, `knowsTakeda`, `tsuruReal` | written, never read anywhere |

No dead CSS classes remain, no duplicate function definitions, no flag is read without being written.

## The HUD was 4–8px too wide on every phone

`#hud` bled to the panel edges with a hard-coded `margin:0 -16px`, but `#app`'s horizontal padding is 16px only on desktop — 12px on mobile, 8px under 360px. So the header overhung the viewport by 4–8px on **every screen**, invisible only because `html,body` clip `overflow-x`.

Fixed by matching the negative margin to each breakpoint's own padding. Caught a second bug doing it: the `max-width:360px` block comes *after* the mobile block and was overriding its margin, so the 320–360px range needed its own value.

Verified at ten widths:

```
320 340 360 375 390 420 430 760 1024 1440
hud flush to both edges, overflow = 0 at every one
```

## Verified
26 screens render with no `undefined` / `NaN` / `[object` and no JS errors · 14 enemies fuzzed 40 turns each, clean · `regress.py`, `regress2.py`, `xplat.py`, `diag.py`, `play_bosses.py` all green · touch targets still 72.8px mobile / 57px desktop · no horizontal overflow at 320px.

---

# SHADOW ACADEMY — Chapter I now tells you what it wants

Applied 13 Dec 2026. Chapter I had three contracts, one of which ended the chapter, and nothing anywhere said which. A player could take the story contract cold, or grind Road patrol indefinitely without ever learning that progress was sitting two buttons above them.

## The gate

`The Magistrate's Box` is now marked `chapterEnd` and locked until **both** small contracts (`Salt and Ash`, `The Road Camp`) are taken:

```
✦ The Magistrate's Box · pays 60 mon
  Shōan will not put this in your hands until the small work is finished.
  [Finish the open work first]
```

Verified across three board states — fresh, one-done, both-done — the lock clears at exactly the right moment and the option becomes available with its real description.

## The board now reads as a list with a shape

```
THE SCHOOL'S PAPER · 0 of 3 taken. The one marked ✦ closes the chapter.

ALREADY TAKEN
  ✓ Salt and Ash — Done. What you did is written down.
OPEN WORK
  ◈ The Road Camp · pays 30 mon
THE SCHOOL'S OWN WORK — ✦
  ✦ The Magistrate's Box · pays 60 mon
TRAINING WORK — costs coin, pays in experience only. Nothing here is a wage.
  ◈ Road patrol · costs 10 mon
  ◈ Clear a bandit nest · costs 10 mon
```

- Taken work moves to the top and greys out, instead of vanishing without trace.
- A counter says how much paper exists and how much you have cleared.
- The chapter-ending contract sits alone, in its own section, at the bottom.

## Taking the story contract now warns you

> *"This is the school's own work. When it is finished, Chapter I is over and you sail for the mainland. Anything left on the board stays on the board."*

Because it does: `convoyRun()` sets `G.act = 2` on completion and unspent paper is left behind.

## Verified
Fresh board header reads `0 of 3 taken`; after one contract it reads `1 of 3` with the done paper moved to ALREADY TAKEN; after both, the ✦ unlock fires and the brief renders all three choices. Chapter-ending flow into the convoy scene intact. `regress.py`, `regress2.py`, `diag.py` (27 screens + 14 enemies) all green, 0 JS errors.

---

# SHADOW ACADEMY — Clarity pass: labels, pay wording, and the Ladder

Applied 13 Dec 2026 after a screen-by-screen read of what a player actually sees. **No balance numbers changed.** One bug fixed in passing (a Ladder soft-lock).

## The Ladder no longer sells what the Curriculum sells

Both systems handed out the same ten techniques: winning a rung granted one, and the Curriculum sold the same one for a skill point. That made the Ladder a way to skip a purchase and the Curriculum a way to skip a fight, with nothing in the UI admitting the two doors were the same door.

Rungs now grant **permanent attribute gain** instead, and techniques are Curriculum-only:

| Rung | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Gains | +1 atk | +1 def | +1 agi | +1 atk | +1 def | +2 max ST | +1 agi | +1 atk | +2 def | +1 atk, +1 def |

Verified: rung win leaves `G.skills` untouched, adds exactly +1 attack, advances `G.ladder` to 1.

**Bug fixed in passing:** the old handler had `G.ladder = ...` *after* a `show()` in the already-known branch, so that write never ran — a repeat win left the rung permanently unfinished. The new handler writes the rung exactly once, before showing anything.

## Prices now say which direction the money goes

`contractBrief()` never mentioned the payout at all — the board said `25 mon` and the number was never explained again. Meanwhile day work used identical styling for the opposite meaning (you spend it).

- Contracts: `25 mon` → **`pays 25 mon`**. The brief now carries *"The school pays **25 mon** when the work is done. Not before."*
- Day work: `10 mon` → **`costs 10 mon`**, and the section header reads *"TRAINING WORK — costs coin, pays in experience only. Nothing here is a wage."*
- "Road patrol" now says what it is: *"You pay for food and a room; what you get is experience and a hard fight."* Same for the bandit nest.

## Two hub entries that lied

- **"Sail to the mainland"** did not sail you to the mainland. It ran `location_mainland()` — a one-off village encounter that chains back into itself indefinitely, available from day one of Chapter I. Renamed **"Walk the island roads"**, with a sub-label saying it costs a day and pays nothing.
- The ✦ story marker was never explained. The section header now reads *"THE WORK — ✦ marks the school's own work. One of those ends the chapter."*

## Also

- Mainland hub: the two road options are not wages either, and the header now says so.
- Road patrol's end screen prints *"Training work · no pay, experience only."* so the player sees the deal confirmed, not just implied.

---

# SHADOW ACADEMY — Hotfix: mouse wheel would not scroll the page

Applied 13 Dec 2026. **Affects desktop only.** Reported by the player, reproduced in the browser, fixed, re-verified at five viewports.

## The bug

`body` carried `overscroll-behavior-y: contain`. On the root element that value propagates to the viewport, and Chromium then refuses to scroll the page from a wheel gesture entirely — the page could only be moved by dragging the scrollbar or by pressing PageDown/End.

Verified before the fix, 1440×900:

```
wheel 600px down   -> scrollY 22 -> 22   (no movement)
press End          -> scrollY 692        (keyboard still worked)
```

The `wheel` event reached the document unprevented, so nothing in the game's script was eating it — it was pure CSS. The intent behind the rule was to stop the page from rubber-banding when you scrolled past the top, which is a mobile nicety that cost every desktop player their scroll wheel.

## The fix

```css
/* REMOVED — this is the whole bug */
body{ ... overscroll-behavior-y:contain }

/* ADDED, scoped to the only element that actually needs it */
#hudTags{ ... overflow-x:auto; -webkit-overflow-scrolling:touch;
  overscroll-behavior-x:contain; }
```

Plus a comment where the rule used to be, so nobody re-adds it:

```css
/* Do NOT set overscroll-behavior on html/body. On the root it propagates to the
   viewport, and a containment value there stops the mouse wheel from scrolling
   the page at all in Chromium — the page could only be moved with the keyboard
   or the scrollbar. Scoped to the strips that actually need it, below. */
```

Also in this hotfix: `render()` now skips the smooth-scroll animation when the OS asks for reduced motion.

## Verified after

```
desktop 1440x900   wheel down 0 -> 600   wheel up -> 300   End -> 692
laptop  1280x720   wheel down 0 -> 600   wheel up -> 300   End -> 872
desktop 1920x1080  wheel down 0 -> 512   wheel up -> 212
phone    430x932   wheel down 0 -> 600   wheel up -> 300
narrow   320x780   wheel down 0 -> 600   wheel up -> 300
```

Keyboard still intact (ArrowDown 40px, PageDown/End to bottom, Home to top, Space pages down), no horizontal overflow at 320px, no horizontal rubber-band regression, 0 JS errors, full regression suite green.

---

# SHADOW ACADEMY — Follow-up sweep: state bugs, economy, Ch III honesty

Applied 13 Dec 2026, second pass, in one verified module after a full diagnostic sweep (`DIAGNOSTIC-SWEEP.md`). Every item was reproduced in the browser first, then re-tested. `regress.py`, `regress2.py`, `xplat.py`, `diag.py` (27 screens + 14 enemies fuzzed) and `play_bosses.py` all green, 0 JS errors.

## Combat state
- **`Resolve` now actually saves you.** The passive fired but the killing blow had already been subtracted — verified surviving at **−7 HP**. The guard was also placed *after* the damage line, so it read `G.hp > 0` and never triggered. It is now checked after the whole turn resolves, so a three-hit flurry can't kill through it, and it sets exactly 1 HP.
- **`Iron Skin` gives +3, not +6.** It was applied at purchase (`G.defBonus += sk.def`) *and* again inside `playerDef()`. Removed the duplicate; players keep the value the skill advertises, and the boss curve was tuned against this number.

## Progression
- **`Ki Focus` now grants its +8 to `G.stMax`** (stamina ceiling) instead of to the per-turn regen, which had been letting it stack with `Quiet Mind` into a permanent +11/turn.
- **`Quiet Mind` is now the tier-3 upgrade of Ki Focus** (`req:["ki_focus"]`), not a duplicate sitting beside it. Its description was also wrong ("instead of 2" — base regen is `max(2, 5% of max)`), and now reads correctly. Verified: 3 base + 3 extra = 6/turn.

## Economy
Four options paid out **before** the fight started — verified taking 95 mon at 0 mon and then entering combat, so you could take the coin and flee, or keep it after dying. Payouts moved into `onWin` for: *The Tax Rider* (both roads), *The Archer on the Playhouse Roof*, and the coin on the two Iso/Road Camp combat branches. Verified: 0 mon pre-fight → 95 mon only after the kill. Non-combat paths (night theft, poison, the bait road) still pay immediately, by design, and now carry a comment saying so.

## Chapter III
- **The board now says one way in is enough.** Taking the gate or the wall disables the *other* door with "You are already inside. A second door buys nothing." — previously both charged a day and the game never said they were alternatives. The assault button now also shows the days you have left.
- **`ch3Assault()` derives the approach.** Nothing in the file ever set `G.flags.plan`, so the entire shrine-road variant of the assault text was unreachable and every player got the gate version. It is now `G.done.shrine ? "shrine" : "gate"`.
- **`G.flags.saburoGate` was also never written.** Saburō now holds the east gate if `trust.saburo >= 5` (or if he fought beside you), which is the trust level he can actually earn.
- **Preparedness is now worth something.** `guardnames` (−10%), Gennosuke's advice (−6%) and the account book (−6%) reduce the middle-level guard's health, floored at 78%. Verified: 88 HP unprepared → 69 HP with all three.
- **`gennosukeTip` pays off.** The "ask how he would do it on his own" choice (義 +2) used to write a flag nothing ever read; it now gives a line and an advantage in the assault.

## Accessibility
- **Action sub-labels raised to 4.84:1.** `.act small` was `--dim2` (#6f6659) on the panel background = **3.49:1**, failing WCAG AA for body text — on the single most-read class in the game. Now `#867D6D`. Gold (8.13:1) and `.quiet` (5.32:1) were already compliant.

---

# SHADOW ACADEMY — Fix batch: safety, balance, dead state, UX, immersion

Applied 13 Dec 2026 in seven verified modules. Every item below was reproduced in the browser before the fix and re-tested after it (`qa/regress.py`, `qa/regress2.py`, `qa/xplat.py`, `qa/play_bosses.py` — all green, 0 JS errors).

## 1. Critical safety
- **Action latch.** A double-click on any action button used to run the handler twice (drill advanced two days, attacks burned two turns). Handlers now take a synchronous latch (`TAKING_ACTION` / `ACTION_DEPTH`) that releases when the click stack unwinds, so redraws no longer re-arm it.
- **`finalBattle` loss** routed to `ch3Lost(mode)` instead of a dead end.
- **Prologue** awarded 義 twice; the duplicate `G.gi += round(hon/2)` is removed.
- **`defeat()`** now calls `save()` — deaths persist.
- **`SAVE_VERSION = 2`** with `migrateSave()`; v1 saves are back-filled (`drill`, `drillAcc`, `weaponLv`, `owned`, `items`, `wounds`, `trust`, `pillars`, `bread`, `ch3steps`, `spared`) so no old save hits `undefined`/`NaN`. Saves from a newer build are refused rather than corrupted.

## 2. Balance / economy
- Dodge capped at **0.60** (was unbounded; L30 reached 1.68 = untouchable).
- Arrows **12 mon / 12**; shuriken **8 mon / 6** (archery practice no longer hands out free arrows).
- Decoctions **16 mon / 2**, **+24 HP** each; single decoction **8 mon**. Full treatment **12 mon**.
- Road patrol and bandit nest cost **10 mon up front** and pay nothing — these are not income.
- **Upkeep 1 mon/day** charged in `seasonTick`, floored at 0.
- Meditation capped at **10 sittings** (counter shown `/10`, option disabled at cap).
- Path of Balance bonus (**+10% damage, +15 HP, +8 ST, +5 義**) now actually applied on selection.
- Fleeing drops **20% of carried coin**, and says so.

## 3. Dead state removed
- `疑` character replaced with `悪` everywhere.
- `G.met` / `G.legend` removed from `newGame`; legacy saves get a `legend` fallback in migration.
- `G.spared` is now incremented through the `C.mercy` flag (wired to taxmen combat), so the mercy counter works.

## 4. UX / CSS
- `html, body { max-width: 100%; overflow-x: hidden }`, `100dvh` viewport, no horizontal scroll at 320px (verified scrollWidth 320 = clientWidth 320).
- Removed dead CSS (`.grid2`, `.weapon-card`, `.chip`, `.flash`, `.shake`, `.modal`).
- `:focus-visible` gold outlines on every interactive element; `prefers-reduced-motion` block respected.
- Keyboard `1`–`9` / `Enter` with an `isTypingTarget()` guard so typing a weapon name doesn't fire actions. Minimum touch target 52px on mobile.

## 5. Immersion
- **Kunai → Shuriken (手裏剣)** in all player-facing text: armory, market, HUD, naming scene, trait text, epilogue, tutorial. Internal keys stay `kunai` so saves are untouched.
- HUD reads **銭** instead of `MON`, **SHURIKEN** instead of `KUNAI`.
- `priest` → `monk`. Decoction prose corrected.

## 6. Pillar reactivity (new)
The three Ch III approaches now respond to how you have actually played:
- **Gate:** `fear ≥ 3` → walk in unopposed; `loyalty ≥ 4` → a village vouches for you (+3 義); knowing Kurushima's name (bought in the barracks) → mention it (−2 義, and he will hear).
- **Barracks:** `loyalty ≥ 4` halves the round to **20 mon**; `fear ≥ 3` gives a bloodless intimidation option.
- **Laundry:** `fear ≥ 3` adds a coercive option (−3 義) alongside the honest one.

## 7. Accessibility
- `#actions` is now `role="group" aria-label="Actions"`, so screen readers announce the choice list as a landmark.

---

# SHADOW ACADEMY — Balance re-tune, 13 Dec 2026

Applied to `shadow-academy.html` and verified by playing, not by reading. Every number below was produced by running the fight **in the browser** and reading `C.hp`, `G.hp` and `G.st` turn by turn.

---

## 1. Damage model: subtraction → multiplicative armour

The root cause of the cliff from the balance notes. Old:

```js
d = raw - defence * 0.75          // 1 damage below a threshold, untouchable above it
```

New:

```js
function armourCurve(raw, eff){
  return Math.max(1, Math.round(raw * (raw / (raw + eff))));
}
```

Defence now always costs you a percentage of your hit and never cancels it entirely, so fights degrade smoothly across the whole level range instead of snapping.

Coefficients were fitted by search against target fight lengths, not guessed: **enemy armour `×2.5`, player armour `×1.4`**.

## 2. Bosses re-tuned around the new curve

| Boss | Before | After |
|---|---|---|
| Magistrate Hōjō | 110 hp / 20 atk | **100 / 15** |
| Gennosuke | 150 / 24 | **140 / 18** |
| Instructor Takeda | 210 / 28 | **180 / 20** |
| Kuroda Noriyuki | 280 / 32 | **280 / 22** |

Measured fights at the level a player actually arrives:

| Fight | Player | Boss hits to kill | Player turns to die |
|---|---|---|---|
| Kuroda | L10 | 13 | 10 |
| Kuroda | L12 | 15 | 11 |
| Kuroda | L14 | 10 | 14 |
| Gennosuke | L6 | 10 | 9 |
| Takeda | L9 | 9 | 10 |
| Hōjō | L4 | 10 | 8 |

Every boss is now a real 8–15 round fight you can lose. Verified losing: Kuroda at **L6 dies in 9 turns**, at **L8 in 12**. Verified winning: L10–L14 with tonics, and the full Chapter III route end-to-end at L11.

## 3. Skills were free and decisive — both fixed

Two compounding leaks, found by watching `G.st` not move:

- `skillCost()` subtracted `0.8 × level` with a floor of 4, so at L11 an 8-stamina skill cost less than the per-turn regen.
- Stamina regen was `8% of max` per turn (≈5 at L11), more than most skills cost.

Fixed: discount is now `0.5 × level` with a **floor of 60% of printed cost**, and regen is **5% of max** (min 2). A 34-stamina skill now costs 20 at the cap, so skills are a resource you spend, not a button you hold.

Separately, skill multipliers were double-dipping on the attack stat (`weaponDmg()` already carries `playerAtk()`, then `× 1.9` on top). A Power Strike hit for **63** where a normal cut hit for **20** — a two-round boss. Only 45% of the bonus is applied now:

| Kuroda @ L11 | Before damping | After |
|---|---|---|
| Power Strike only | 4 turns | **7 turns** |
| Full blade kit | 4 turns | **7 turns** |
| No skills | 10 turns | 10 turns |

## 4. XP curve re-fit so the progression actually completes

`xpNext()` went `45 × level^1.42` → **`16 × level^1.33`**.

| | Before | After |
|---|---|---|
| Level 11 (top rank) | 5,494 xp | 1,641 xp |
| Level 14 | 10,100 xp | 2,950 xp |
| Level 30 | 67,029 xp | 18,254 xp |

All story XP in the game is 2,079; with every side mission, ~3,213. Measured end-to-end playthrough: **Chapter I ends at L7, Chapter II at L11, Chapter III entered at L11** — precisely the intended band, with the rank ladder completing instead of stalling at Adept.

## 5. Training drill capped and tapered

Was: `+1 attack per day, unlimited`. Twenty clicks ≈ nine character levels.

Now: **12 drills per attribute, with diminishing returns** — +1 for the first 4, +0.5 for the next 4, +0.25 for the last 4, fractional rewards accumulating.

Measured through the UI: **12 drills = +7 attack, then the option disables** with *"You have taken this as far as the yard can take you (12/12)"*.

*(This also uncovered a real bug: `location_training` built its choice list with `drills.map(d=>({ic,t,s,f}))`, which silently dropped `dis` and `cost` — so nothing in the yard could ever be disabled. Fixed in the same change.)*

## 6. Sharpening made a real investment

Was **5 mon → +22% damage**, repeatable to level 8. Now **+8% per level** with an escalating price: 6 / 10 / 15 / 21 / 28 / 36 / 46 mon. Ten levels of both blades is a serious expense instead of pocket change.

## 7. Chapter III: five days

Day budget 6 → **5** against eight day-costing preparations, so the "choose what matters" line is a real sacrifice. `ch3Step()` is now clamped at 5, and the prose, hub warning, too-late heading and both card subtitles all say five days / sixth day.

Verified: board opens at 5, each prep −1, at 0 the assault is replaced by *"Go to the castle anyway / Walk away"* with the last-morning prose, and `ch3Step()` refuses to go past 5.

## 8. 義 recentred

Bands moved to a symmetric centre so a neutral run stays neutral instead of coasting upward on positive events: 88+ *A person of 義*, 70+ *Decent*, 56+ *Leaning toward 義*, 45+ *Unproven*, 30+ *Leaning toward 悪*, 15+ *Cold*, below that *A person of 悪*. The ending test threshold moved 72 → 70 and 32 → 30 to match.

## 9. Enemy spread

Trash enemies got slightly more health and attack (ashigaru 44→52 hp / 10→13 atk, sergeant 58→70 / 13→16, ronin 50→56 / 12→15, shinobi 48→54 / 14→17, retainer 76→88 / 18→21, gate guardian 92→110 / 19→23) so they remain fights after the curve change rather than becoming free.

---

## QC after tuning

- **0 JS errors** at boot, after every fight, and through both full regression suites.
- Chapter I → II → III played end-to-end twice: the losing ending (*Unfinished*) and the winning path (name entry → epilogue).
- Boss matrix: Hōjō L4/L6, Gennosuke L6/L8, Takeda L9/L11, Kuroda L10/L12/L14 — all played, all winnable at level, and Kuroda losing at L6 and L8.
- Old saves: a save stripped of every field the tuning added (`drill`, `drillAcc`, `weaponLv`) loads and plays; `normaliseSave` fills them.
- No regressions: 義 moves, arrow consumption, defeat recovery, chapter select, Ladder names, Chapter III prep→assault payoff, three school fates, Chapter I recap.

## Known remaining, deliberately not changed

- **`xpNext()` XP is not retroactive.** Existing saves keep their level; the curve only changes future levelling.
- **Ladder Rung 10** (Sanada First of the School) is still a flat stat block with no special behaviour. Balance-neutral, but it is the least interesting fight in the game.
- **Meditation** still grants +6 max HP and +2 義 for a day with no cap; it is now the strongest uncapped training option by default.

---

# SHADOW ACADEMY — Bug-fix pass, 13 Dec 2026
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

---

# SHADOW ACADEMY — QA pass, 12 Dec 2026

Full review of story, setting, and code across all three chapters. 25 defects found; all fixed.
Verification after fixes: `node --check` clean · 40-run random-path fuzz: **0 failures** ·
state-machine suite: **0 failures** · targeted route suite (3 Chapter III routes + Chapter II loop): **0 failures** ·
chapter-select gating suite: **all pass** · enemy/skill/path key integrity: **no bad references**.

---

## Story & continuity

1. **Chapter III prologue sent you to the wrong place.** `act3Intro` ("The Betrayal" — the night
   Instructor Takeda's room is found emptied) ended with *"Go to the docks"*, i.e. back into Chapter
   I's contract board, instead of into the fortress arc. It now leads to **Kurosawa**, with a fairer
   reason to speak to everyone first.
2. **Chapter III was reachable before Chapter II ended.** The school hub's *"Kurosawa — the fortress"*
   button was ungated. It now requires `chapter2Done`.
3. **Chapter II could be entered without its opening scene.** *"Sail to the mainland town"* dropped
   you straight into the hub, skipping the Chapter II intro and the 義 explanation. It now plays
   `act2Intro()` unless Chapter II is already finished.
4. **Chapter II's three story missions were only posted on the island.** A player standing on the
   mainland had to sail home to advance the chapter, which is nonsense in the fiction. They are now
   posted on the mainland hub under **THE SCHOOL'S WORK** as well.
5. **"Shōan will be on the beach" contradicted the cart route.** If you took the cart, the game still
   had him walk out of it and stand beside you. The cart route now leaves him on the sand watching;
   only the *stay* route puts him back on the beach with you.
6. **Saburō's beach appearance depended on flags, not on your relationship.** It now also triggers on
   trust ≥ 5, so a player who earned him gets him.
7. **The four-day Chapter III timer had no teeth.** Running out of days left the assault button merely
   disabled with "Too late" and no consequence. There is now a real scene, and a real ending:
   **Too Late**.
8. **Both chapter-end screens promised consequences without ever naming them.** End of Chapter I and
   II now print *"What the school wrote down"* — the actual mercies, cruelties, ladder progress and 義
   band of the run you just played.
9. **Chapter III's veteran start was over-levelled** (level 13 against a level-9 boss) and handed the
   player a near-complete build. Now level 10 with a leaner skill set, so the chapter still has teeth.
   Chapter II's veteran start gets 240 mon instead of 180, which matches mainland prices.

## Bugs that would crash or mislead

10. **Duplicate `act2Intro` definition.** Two functions of the same name; the second silently
    overrode the first, so the entire old Chapter II intro (winter on the island, Shōan calling the
    hall together) was dead code that could never run. The stale copy is deleted.
11. **Weapon-naming could throw.** `$("wn")` was dereferenced without a null guard; confirming the
    name with the Enter key on a redrawn modal crashed the scene. Guarded.
12. **Final naming could throw** for the same reason. Guarded, with a fallback to "the Nameless One".
13. **Undefined value rendered in the Chapter Select list** where an empty separator was pushed in
    place of a labelled one.
14. **Old saves were not normalised on load.** Anything written before the chapter system existed had
    no `chapter`, `pillars`, or `bread`, and could render "CHAPTER undefined" in the hub recap.
    `normaliseSave()` now back-fills all of them, and also migrates the pre-義 `honor` field.
15. **Hub read `G.chapter` before normalisation** on a fresh save. Guarded in `hub()`, `mainlandHub()`.

## Dead code and unused content

16. **`ninja_2` ("Iga Deserter") was defined but never used** — a complete enemy with no fight. It is
    now a Chapter II road event: a man on a milestone with noodles who knows what you are worth
    alive. You can fight him, **hire him** (義 +5, and he stands on the beach in Chapter III), or walk
    past.
17. **`boss_saburo_1` (the Saburō duel) was defined but never used.** Removed — Saburō's arc resolves
    through trust and dialogue, and a second boss version of him was a leftover from an earlier design.
18. **14 stale "ACT I/II/III" labels** survived in code comments, and one survived in **player-visible
    text** (the Chapter III intro heading). All now read CHAPTER. Count of residual ACT labels: 0.

## Polish

19. Chapter III's approach options are now labelled as costing a day of the four.
20. The "fifth day" warning now appears on the hub before you are out of time, not after.
21. Chapter I end screen lists Ladder rungs and 義 band explicitly.
22. Saburō / Iga deserter / Shōan ally effects added to the beach's ally system (the ally table had
    entries with no matching push).

---

### QA methodology (for the record)

- Static: undefined-call scan, duplicate-function scan, dead-function scan, enemy/skill/path/ladder
  key integrity, player-visible-string scan for stale chapter naming.
- Dynamic: a 40-run seeded random-path fuzzer (now distinguishes a legitimate hub loop — where the player
  can always choose to leave — from a genuine terminal-state failure), a full three-chapter route
  suite, a state-machine suite that asserts every chapter transition, unlock, summary and ending, and
  an 8-scenario gating suite for chapter select.
- Manual: full read of all three chapters' prose for continuity, historical framing (1582, no
  supernatural content), and choice/consequence wiring.

---

## Addendum, same day — save-system audit

26. **A refused save was silently swallowed.** `save()` wrapped the write in an empty `catch`, so in
    private browsing, with storage disabled, or with the quota full, the game appeared to save and
    saved nothing. There is now a probe on the title screen (`storageAvailable()`) that warns the
    player *before* they invest an evening, and `storageBroken()` raises an in-game notice the first
    time a write actually fails. Both are verified by the save-system suite (17 assertions).
