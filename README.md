# SHADOW ACADEMY — 影の学園 · Kage no Gakuen

A single-file text RPG set in Japan, 1599. No downloads, no build step, no server, no external assets.
Open `index.html` in any browser — desktop or phone — and play.

---

## What it is

You are a nameless drifter who walks onto an island nobody puts on charts and asks to be taught.
The school is **Kage no Gakuen** — the Shadow Academy — and its headmaster, **Shōan**, is the last
man alive who remembers what happened to Iga.

You swear the only oath the school asks for:

> **No lord. No master. Only the shadow and the blade.**

That oath is tested across three chapters, and the game never tells you which answer is correct.

**Scope:** 3 chapters · 5 side missions · 4 paths · 10 Ladder rungs · several endings.

---

## The three chapters

**Chapter I — The Shadow School.** Kage-jima, the island. Training, the Ladder, the curriculum,
your first contracts, the maintenance ritual, and Saburō, who hates you on principle and cannot
stop measuring himself against you.

**Chapter II — The Province.** The mainland. Kuroda Noriyuki is grinding a province flat with a
ledger and a grain tax, and Shōan sends you out of the school and into the world to be somebody
in it. Side work, road events, a defecting captain, a book that could hang a lord, and a man from
Iga who is selling the island's position.

**Chapter III — The Fortress.** Shōan is taken. You have five days, one castle town, and
everything you have done or refused to do in the first two chapters, and then a beach at dawn.

---

## Systems

| System | What it does |
|---|---|
| **義 / 悪 (gi / aku)** | The moral axis. Not honour — honour is what the school asks of you. 義 is what you *are*. Every choice nudges it, and Chapter III's endings read it directly. |
| **The three pillars** | Fear, Loyalty, Infamy. Separate from 義; a man can be merciful and feared at once. They unlock different routes in Chapter III. |
| **Path specialisation** | At level 5 you choose Blade, Shadow, Bow, or Balance. 40 mon buys a change. Paths change how you fight, not who you are. |
| **The Ladder** | Ten rungs. Each is a fight you are not ready for, and the school watches. |
| **Contracts, two approaches** | Most jobs offer a **shadow road** (quiet, cheap, high 義) and a **blade road** (loud, well paid, feared). Both work. They are remembered differently. |
| **Named weapons** | Your katana starts nameless. Name it, and it gains a trait and becomes a thing the world mentions. |
| **The Ledger** | The school writes down what you do. It is readable at any time, and it is read back to you at the end. |
| **Learning from losses** | Each loss to the same enemy makes it 10% weaker (up to 30%), so no fight is a permanent wall. |
| **Lingering injuries** | Wounds that don't heal with a good night's sleep and change how you play. |
| **The maintenance ritual** | Oil, cloth, patience. A small daily act that is also the whole theme of the game. |
| **Chapter select** | Once you have *reached* a chapter, you can jump back to it from the title screen. Locked chapters stay locked — no skipping ahead. |

---

## How to play

- **Read, then choose.** Every scene ends in buttons. Numbers on the buttons are what the choice costs or grants.
- **Combat is a menu, not a reflex test.** Each turn you can attack, use a skill, guard, switch weapon
  freely (katana / wakizashi / yumi / shuriken), drink a tonic, or break away. Weapon choice matters
  against different enemies.
- **Skill points** come from levels and the Ladder. Spend them in the curriculum.
- **The game saves itself** to your browser's local storage. *Save & quit* on the school hub is explicit.
  Chapter unlocks are stored separately from your run, so they survive starting a new character.
- **Mobile:** built for it. Tap targets are large, text is scaled for phones, safe-area insets are handled.

---

## Running it

**Locally:** download `index.html` and double-click it. That's the whole install.

**On GitHub Pages:**
1. Create a repository and unzip this archive into it — `index.html` must sit at the repo root.
2. Commit and push to `main`.
3. *Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`.*
4. Wait a minute. Your game is at `https://<your-username>.github.io/<repo-name>/`.

`.nojekyll` is included so GitHub serves the folder as-is (no Jekyll processing, no ignored files).

No dependencies, no CDN, no external fonts or images. Everything — CSS, art, script, story — is in
the one HTML file, which is why it works offline and from a USB stick.

---

## Content note

Feudal-era violence, executions, coercion, and the moral cost of both mercy and efficiency.
Nothing supernatural: no yōkai, no oni, no curses. The horror in this game is entirely human and
entirely historical.

## Credits

Written and built as a single-file browser game. The historical frame is 1599 — the year after
Toyotomi Hideyoshi died, and the year the province in this story becomes possible. All named characters are
fictional.
