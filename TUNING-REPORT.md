# Balance Re-Tuning — what changed, and what it measures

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
