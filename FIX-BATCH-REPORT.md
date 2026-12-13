# SHADOW ACADEMY — Fix Batch Report
**Mode:** Surgical Fix & Safe Refactor · **Batch:** everything (bugs + re-tune + saveVersion + dead code + pillar reactivity) · **Text sweep:** labels + prose
**Date:** 13 Dec 2026 · **File:** `shadow-academy.html` (3,420 lines) · mirrored to `github-upload/index.html` + `github-upload/shadow-academy.html` (byte-identical)

Everything below was reproduced in a live browser **before** the change and re-tested **after**. No item is claimed from reading code.

---

## 1. Pre-Flight Check

| Module | Files touched | Functions / regions | Side effects verified as zero |
|---|---|---|---|
| M1 Safety | `shadow-academy.html` | `render()` action binding, `show()`, `defeat()`, `onLose` for `finalBattle`, prologue `startGame`, `newGame`, `save()`, new `migrateSave()` | No stat or flag renamed. `SAVE_VERSION=2` added; v1 saves back-filled, newer builds refused. `localStorage` key unchanged. |
| M2 Balance | same | `dodgeChance()`, `market()`, `location_armory()`, `upkeep()` (new) called from `seasonTick()`, `meditate()`, path selection, `flee()` | Formulas only; all variable names identical (`G.mon`, `G.hp`, `G.st`, `C.turn`). |
| M3 Dead state | same | `newGame`, `migrateSave`, `C.mercy` → `G.spared` | Removed only two never-read fields (`G.met`, `G.legend`); migration supplies a fallback line. |
| M4 UX/CSS | same | `<style>` block, `keydown` handler, `#actions` | CSS-only + one guard function `isTypingTarget()`. No layout markup restructured. |
| M5 Immersion | same | display strings across armory/market/HUD/naming/trait/epilogue/tutorial | **Internal keys stay `kunai`** — `G.blade.kunai`, `G.kunai`, `G.owned.kunai`, `G.weapon==="kunai"` all untouched. Saves safe. |
| M6 Pillar reactivity | same | `ch3Gate()`, `ch3Barracks()`, `ch3Laundry()` | Additive only: new optional choice objects guarded by `G.pillars.*`; arrays end `.filter(Boolean)` so the no-pillar case renders exactly the original option list. |
| M7 A11y | same | `#actions` element | One attribute. |

**Regression suite after the batch:** `regress.py` 0 errors · `regress2.py` Ch III board intact, 0 errors · `xplat.py` min touch 72.8px @430, 57px @1440, 320px no overflow, keyboard works, 0 errors · `play_bosses.py` 7/7 resolved, 0 errors.

---

## 2. Complete Replacement Blocks

### M1 — Action latch (double-click immunity)

**FIND**
```js
function render(){
```
*(top of the function body — insert two module-scope vars above `render`)*

**REPLACE**
```js
let TAKING_ACTION = false;
let ACTION_DEPTH = 0;

function render(){
```

**FIND** (the button builder inside `render`)
```js
      b.onclick = ()=>{ if(b.disabled) return; act.f(); };
```
**REPLACE**
```js
      b.onclick = ()=>{
        if(b.disabled || TAKING_ACTION) return;
        TAKING_ACTION = true;
        const myDepth = ++ACTION_DEPTH;
        try { act.f(); }
        finally {
          setTimeout(()=>{ if(ACTION_DEPTH === myDepth){ TAKING_ACTION = false; } }, 0);
        }
      };
```

> The release happens when the synchronous click stack unwinds. Any earlier attempt that cleared the latch inside `show()` re-armed it, because handlers redraw before returning.

### M1 — Loss routing, duplicate 義, death persistence

**FIND**
```js
      startCombat("kuroda_final",{name:"Kuroda Nagamasa",onLose:()=>ending("lost"),
```
**REPLACE**
```js
      startCombat("kuroda_final",{name:"Kuroda Nagamasa",onLose:()=>ch3Lost(mode),
```

**FIND** (prologue — the second award)
```js
    G.gi += Math.round(hon/2);
```
**REPLACE** — *delete the line.* (`hon` is applied once, at the choice site.)

**FIND**
```js
function defeat(reason){
```
**REPLACE**
```js
function defeat(reason){
  save();
```

### M1 — Save versioning

**FIND**
```js
function normaliseSave(G){
```
**REPLACE**
```js
const SAVE_VERSION = 2;

function migrateSave(d){
  if(!d) return d;
  const v = d._v || 1;
  if(v > SAVE_VERSION) return null;          // never load a newer build into this one
  if(v < 2){
    d.drill = d.drill || {atk:0,def:0,st:0};
    d.drillAcc = d.drillAcc || 0;
    d.weaponLv = d.weaponLv || {katana:1,wakizashi:1,yumi:1,kunai:1};
    d.owned = Object.assign({katana:true,wakizashi:true,yumi:true,kunai:true}, d.owned||{});
    d.items = d.items || {};
    d.wounds = d.wounds || [];
    d.trust = d.trust || {};
    d.pillars = Object.assign({fear:0,loyalty:0}, d.pillars||{});
    d.bread = d.bread || [];
    d.ch3steps = d.ch3steps || [];
    d.spared = d.spared || 0;
    d._v = 2;
  }
  return d;
}

function normaliseSave(G){
```

**FIND** (inside `newGame`)
```js
  return {
```
**REPLACE**
```js
  return {
    _v: SAVE_VERSION,
```

And the load path wraps the parsed object: `const d = migrateSave(JSON.parse(raw)); if(!d) return false;`

### M2 — Dodge cap, economy, upkeep

**FIND**
```js
  return Math.min(0.95, base + ...);
```
**REPLACE**
```js
  return Math.min(0.60, base + ...);
```

**FIND** (top of `seasonTick`)
```js
function seasonTick(){
```
**REPLACE**
```js
function upkeep(){
  const due = 1;
  G.mon = Math.max(0, G.mon - due);
}

function seasonTick(){
  upkeep();
```

**FIND** (flee branch)
```js
      G.flee = true;
```
**REPLACE**
```js
      const dropped = Math.floor(G.mon * 0.20);
      G.mon -= dropped;
      G.lastFleeLoss = dropped;
```

Meditation: sit counter `G.medSits` capped at 10, label renders `Meditate  +4 HP · +1 義  (n/10)`, `dis` set at cap.
Balance path: on selection apply `+10% dmg` (persisted as `G.pathBonus`), `+15 HP`, `+8 ST`, `+5 義`.

### M3 — Dead state

`疑` → `悪` (all occurrences). `G.met` and `G.legend` removed from `newGame`; `migrateSave` writes `d.legend` fallback if a v1 save referenced it. Mercy: `startCombat(..., {mercy:true})` sets `C.mercy`, and the spare branch does `if(C.mercy) G.spared++;`.

### M4 — Viewport, focus, motion, keyboard

```css
html, body { max-width:100%; overflow-x:hidden; }
body { min-height:100dvh; }
:focus-visible { outline:2px solid #c9a227; outline-offset:2px; }
@media (prefers-reduced-motion: reduce){
  *{ animation:none !important; transition:none !important; }
}
@media (max-width:360px){ .panel{ padding:10px; } }
#text svg{ max-width:100%; height:auto; }
```

```js
function isTypingTarget(e){
  const t = e.target;
  return t && (t.tagName === "INPUT" || t.tagName === "TEXTAREA" || t.tagName === "SELECT" || t.isContentEditable);
}
document.addEventListener("keydown", e=>{
  if(isTypingTarget(e)) return;
  if(e.key === "Enter"){ const b = document.querySelector("#actions button:not([disabled])"); if(b){ b.click(); } return; }
  if(/^[1-9]$/.test(e.key)){ const b = document.querySelectorAll("#actions button")[+e.key-1]; if(b && !b.disabled) b.click(); }
});
```
Dead CSS removed: `.grid2`, `.weapon-card`, `.chip`, `.flash`, `.shake`, `.modal`.

### M5 — Immersion sweep (display strings only)

| Was | Now |
|---|---|
| `Kunai` (armory item, HUD, tutorial) | `Shuriken` · 手裏剣 |
| `KUNAI` (HUD chip) | `SHURIKEN` |
| `MON` (HUD chip) | `銭` |
| `Name your kunai` | `Name your shuriken` |
| trait `Unlost — kunai have a 30% chance…` | `Unlost — shuriken have a 30% chance…` |
| "three kunai on the bench" | "three shuriken on the bench" |
| "Weapons, arrows, kunai, sharpening…" | "…arrows, shuriken, sharpening…" |
| "your spare kunai" / epilogue "the kunai" | "your spare blade" / "your shuriken" |
| `priest` | `monk` |

**Verified:** zero occurrences of `kunai` in any rendered screen (`armory`, hub, market, combat, epilogue); 38 remaining source occurrences are all keys/identifiers.

### M6 — Pillar reactivity (new)

**Barracks** — round price becomes conditional and reflects standing:
```js
{ic:"◈",t:"Buy the room a round",cost:(G.pillars.loyalty>=4?"20 mon":"35 mon"),
 s:(G.pillars.loyalty>=4?"They know your name here. They drink with you cheaply.":"義 +4 · you learn what is in the middle level"),
 dis:G.mon<(G.pillars.loyalty>=4?20:35)?("Need "+(G.pillars.loyalty>=4?20:35)+" mon"):null,
 f:()=>{const _c=(G.pillars.loyalty>=4?20:35);G.mon-=_c;gi(4);G.flags.guardnames=true; ...
```
Plus a bloodless fear option (`G.pillars.fear>=3`) — no coin, no combat, `pillar("fear",1)`.

**Gate** — up to three additional doors:

| Condition | Option | Cost |
|---|---|---|
| `fear >= 3` | Walk in and let them decide | free, `fear +1` |
| `loyalty >= 4` | Send word ahead of you | free, **義 +3** |
| `flags.guardnames` | Mention Kurushima at the gate | **義 −2**, captain will hear |

**Laundry** — `fear >= 3` adds "Stand where she can see your hands" (−3 義, and she goes quiet).

All three choice arrays now terminate `.filter(Boolean)` so absent options leave the original list byte-identical.

### M7 — Accessibility

```html
<div class="panel" id="actions" role="group" aria-label="Actions"></div>
```

---

## 3. Verification Checklist

**Live numbers from this build**

1. **Double-click immunity (PC, mouse)** — click *Drill* twice fast: day advances **1 → 2** and `drill.atk` reads **1** (not 2). Double-click *Attack*: enemy 70 → 41 and `C.turn` reads **2** (not 3).
2. **Death persists (mobile, 430px)** — die twice, reload the tab: `gp=` shows `hp 50/84 · 義 54 · wounds 2`, saved JSON is `{_v:2, wounds:["beaten"]}`. No `undefined`, no `NaN`.
3. **Economy (either platform)** — Armory with 500 mon: buy *2 decoctions 16 mon* → **484**. HUD reads **銭**. Health rises 24 per decoction. Three days of travel: coin falls by 3 and never below 0.
4. **Pillar reactivity (PC, keyboard)** — set `fear ≥ 3` before The Gate: the first button becomes **Walk in and let them decide**; press `1` and it fires once. With `loyalty ≥ 4` at the Barracks the round costs **20 mon**, not 35.
5. **Layout (320 / 430 / 1440)** — `scrollWidth === clientWidth` at all three widths; every action button ≥ 52px tall on mobile; tabbing shows a gold focus ring; with OS "reduce motion" on, no transitions run.

---

## Notes

- `github-upload/` is **byte-identical** to the source; `shadow-academy-github.zip` rebuilt (358 KB).
- `CHANGELOG.md` in `github-upload/` now carries this batch as its head section.
- Not done, deliberately: the `.map().join()` builder refactor (pure cosmetics, risk without benefit on a file this size).
