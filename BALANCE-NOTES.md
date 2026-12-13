# Balance issues — *not* bugs, not touched

Everything below is the game **working as written**. Nothing here is broken; each item is a tuning or design decision. **I have changed none of them** — they are listed for your call.

Numbers are from the shipped build (`shadow-academy.html`), computed from the actual formulas, and the two combat expectations were confirmed by playing rather than reading.

---

> **STATUS: RE-TUNED.** Everything flagged in this document has now been addressed — see
> **`TUNING-REPORT.md`** for what changed and the measured before/after. This file is kept as the
> original diagnosis so the reasoning is on record.
>
> One correction to the diagnosis below: **point 5 was wrong.** Max HP does *not* also grow from
> fights — `G.hpMax` only rises from levels, meditation and skills. The "leaky" reading came from a
> misread of the level-up path.

---



## 1. The final boss is a step function, not a difficulty curve

Kuroda: **280 HP, 32 attack, 16 defence.** Damage in this game is subtraction, so defence below his attack cancels almost everything:

| Your level | Your damage per hit | Hits to kill Kuroda | His damage to you | Turns before you fall | Result |
|---|---|---|---|---|---|
| 8 | 10.9 | 28 | 16 | 7 | **loss** |
| 9 | 11.6 | 26 | 15 | 8 | **loss** |
| 10 | 13.8 | 22 | 12 | 10 | **loss** |
| 12 | 16.8 | 18 | 7 | 19 | **win** |
| 14 | 19.7 | 15 | 4 | 34 | **win** |
| 16 | 22.6 | 13 | 1 | 144 | **win, trivially** |

There is no "close fight." You lose badly or you win without being touched, and the crossover is around **level 12**. Confirmed in play: a level-10 character with a full inventory of tonics still loses; a level-30 character wins in six turns without using one.

- **Knob:** Kuroda's `atk:32 / def:16` in `ENEMIES.boss_final`, or the `0.75` / `0.62` defence coefficients in `dmgToEnemy` / enemy turn.
- **My opinion:** the cliff is the problem, not the numbers. A `def` coefficient closer to 0.4–0.5 on bosses would turn this into a curve you can feel.

## 2. The intended level curve and the real one don't match

`XP_MULT 2.1` was introduced to speed up levelling, and it half-worked:

| | XP needed | What it means |
|---|---|---|
| Level 10 | 4,310 | |
| Level 12 | 6,849 | |
| Level 14 | 10,100 | boss crossover is here |
| Level 30 | 67,029 | rank cap is 11; **no content above ~11** |

**All main-story XP in the game totals 2,079.** Add every side mission and you get 3,213.

- Story-only player reaches the final fight at **~level 7**.
- Completionist reaches it at **~level 8**.
- Both are **below the crossover**, so the boss ending is a loss for almost everyone.
- Levels 15–30, and the top three school ranks, are unreachable through play. The only place `level:30` exists is nowhere; chapter select gives you 6 and 10.

Rank titles stop at **Master of the Academy (level 11)**. A player who does everything never sees the top rank.

## 3. The Training Yard has no cap, and it trivialises the whole game

Sword drill: **+1 permanent attack for 1 day, unlimited.** Rest restores stamina and health; days are near-free outside Chapter III.

- 20 drills = +20 attack. That is roughly **nine character levels** of attack, for twenty clicks.
- There is no cap, no diminishing return, and no cost once you stop caring about days.

This is the single largest balance lever in the game, and it means the stats you get from levelling are almost decorative.

## 4. Weapon sharpening is very cheap for what it does

Sharpen and oil: **5 mon → +1 weapon level → +22% damage** (plus +8% on skill multipliers), capped at 8 per blade. **5 mon → +22% damage** with no story cost is the best purchase in the game by a wide margin. Arrows cost 6 mon for 12 and tonics 10 mon for 2.

## 5. Leaky-max-HP again (different from the bug I fixed)

`hpMax()` is `G.hpMax + level*4`, and **`G.hpMax` also grows from fights.** So multi-level fights grant permanent HP twice: each level gives +4, and the *base* keeps rising too (a Ladder run to L10 yields about **610** permanent max HP).

The defeat fix I shipped caps *current* HP at 60% of max, but max itself is inflated the same way. Same class of design decision as the bug, not a bug.

## 6. Chapter III prep is over-budgeted

The QA fix raised the day budget from 4 to 6. There are **eight** day-costing preparations (gate, wall, laundry house, account book, barracks, shrine road, Saburō, Gennosuke). You can always afford **more than half of them**, so the "what matters" choice is rarely a real sacrifice.

You know this one is a deliberate consequence of my fix. If you'd rather it sting, the budget is 5 and the flags stay as they are.

## 7. 義 starts at 50 and drifts up

Positive events (±6 to ±16) outnumber heavy negatives, and every contract resolves kindly unless you pick the cruelty option. My diminishing-returns change (see below) stops the pin at 100, but the *drift direction* is still upward for almost every player, so the ending band is usually "Decent" or better.

## 8. Combat is heavily front-loaded

`weaponDmg()` scales with `playerAtk/42` on top of the level term, and skills multiply on top of that (Severing Cut ×3.2). Late-game damage compounds faster than enemy HP does — which is why the level-16 fighter one-shots the final boss's damage output.

---

## Changes I already made that are really balance decisions

I should flag these rather than bury them, because they are not bug fixes in the strict sense:

1. **義 diminishing returns** (`step = n × min(1, room/50)`). The wiring fix made 義 saturate at 100 before Chapter III; I chose to soften it rather than leave it pinned. That changes how fast the axis moves — a tuning call you may want to revisit.
2. **Chapter III budget 4 → 6 days.** The prose said four and the code allowed six; I reconciled to six. That made Chapter III *easier* than the code intended. It could just as fairly have gone the other way.
3. **Defeat → 60% HP, stamina 50%, wounds capped at 3.** Prevents the death spiral, but it is a recovery tuning value.
4. **Ladder opponents given names.** Flavour, not function.

---

## What I would do, in order, if you want it tuned

1. Cap or taper the training drill (`+1 atk` up to a bonus of ~15, then half) — removes the trivialisation.
2. Flatten boss defence: `def` coefficient 0.75 → ~0.5 for boss enemies, so the fight degrades smoothly instead of cliff-edging.
3. Raise story XP or lower `xpNext()` so a normal player meets the final fight around the intended level, and the rank ladder actually completes.
4. Then re-tune Kuroda against real playthroughs at that level.

Say the word on any of these and I'll implement and re-verify them the same way — in the browser, through the UI.
