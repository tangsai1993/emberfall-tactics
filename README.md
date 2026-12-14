# Emberfall Tactics

A complete, single-file, turn-based tactics game. Five blue units hold one bank
of a burning ford against five red units on the other. Eliminate the enemy
squad to win. There is no luck in this game: every damage number is shown in
an exact preview before you commit, so the only thing that decides the battle
is positioning.

## How to play

Open `game/index.html` in any desktop browser. No server, no build step, no
network access — everything (art included) is drawn in code inside that one
file.

- **Mouse:** click one of your blue units, click a blue tile to move, then
  click a pulsing target to see the attack/heal preview. Confirm with the
  button, or click the target again.
- **Keyboard:** arrow keys move the cursor, `Enter` selects/confirms,
  `Tab` jumps to the next unit that can still act, `W` waits, `E` ends the
  turn, `Esc` cancels a preview.
- Each unit may move once and act once per turn (attack, heal, or wait).
  You can undo a move any time before acting. When all five units have acted,
  press **End turn** and the AI plays the red squad.
- Clicking an enemy inspects it: its stats and its full threat zone (every
  tile it could strike next turn) are shown in red.

## The squads

Both sides field the same five classes on mirrored ground:

| Unit | HP | ATK | DEF | MOV | Range | Skill |
| --- | --- | --- | --- | --- | --- | --- |
| Knight | 32 | 10 | 4 | 5 | 1 | **Charge:** +4 ATK after moving 3+ tiles. +2 ATK vs Archers. |
| Infantry | 30 | 9 | 3 | 3 | 1 | **Spearwall:** +2 ATK vs Knights. |
| Archer | 20 | 9 | 1 | 3 | 2–3 | **Longbow:** +1 range from a Mountain, forest costs 1 to enter. +2 ATK vs Mages. Cannot shoot adjacent enemies. |
| Mage | 19 | 11 | 0 | 3 | 1–2 | **Emberburst:** ignores terrain defence; enemies standing beside the target take half damage. +2 ATK vs Infantry. |
| Cleric | 22 | 5 | 1 | 3 | 1 | **Mend:** heal an ally within 2 tiles for 11 HP instead of attacking. |

## Terrain and positioning

- **Plain** — no effect.
- **Forest** — +2 DEF, costs 2 movement to enter (1 for Archers). The forest
  in the middle of the map is the ford: the only way across.
- **Mountain** — +3 DEF, costs 3 movement to enter. Archers on a mountain
  shoot one tile farther.
- **River** — impassable. It splits the map and funnels both squads into the
  central forest, where the flanking rules matter most.
- **Castle** — +3 DEF, and a unit that ends its action on a castle recovers
  4 HP.

Damage = ATK + type advantage + charge + flanking − enemy DEF − terrain
cover (minimum 1). **Flanking:** every other ally standing next to the
defender adds +1 damage, so surrounding a target is worth real numbers. If
the defender survives and the attacker is inside its range, it counterattacks
for half damage — the preview always shows this before you confirm.

## The AI

For each red unit the AI scores every reachable tile combined with every
legal target: damage dealt, securing a kill, mage splash value, healing
value, terrain cover, counterattack risk, and closing distance. It picks the
best-scoring line, so it will punish exposed archers, finish wounded units,
and keep its cleric behind the front. It plays by exactly the same rules and
damage formula as the player.

## Design notes

- The game opens mid-battle with the Knight already selected, its move range
  in blue and its full threat zone in red — the whole system is visible in
  the first frame, no menu in the way.
- All artwork is original vector drawing on a `<canvas>` (terrain, castles,
  river animation, and five distinct unit silhouettes: lance-and-plume
  knight on horseback, spear-and-shield infantry, hooded archer with drawn
  bow, pointed-hat mage with a glowing ember staff, haloed cleric). Health
  bars show exact HP numbers; floating damage/heal text and hit flashes
  make every result readable.
- Deterministic combat plus mirrored deployment means a loss is always
  explainable — and the rematch is one click away.

## Files

- `game/index.html` — the entire game (HTML, CSS, JavaScript, art).
- `README.md` — this file.
- `LICENSE` — MIT licence.

## Licence

MIT — see `LICENSE`.

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/tangsai1993/emberfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/tangsai1993/emberfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Built for the [make.fun "Make the best turn-based tactics game" bounty](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).
