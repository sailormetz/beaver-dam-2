# Balance pass, 2026-12-17

Why: players get more beavers, sooner, than planned, so upgrades and maturity outrun the threat curve.
Status: committed on the branch `balance-pass` and merged into `main` on 2026-12-17.

| # | What | Constant | Before | After | Effect |
|---|---|---|---|---|---|
| 1 | Maturity: damage and load | `AGE_X` | 1 / 1.5 / 2 | 1 / 1.25 / 1.5 | kit / teen / adult |
| 1 | Maturity: health | `AGE_HP` | 1 / 2 / 4 | 1 / 1.25 / 1.5 | kit / teen / adult |
| 1 | Maturity: action speed | `AGE_SPD` | 1 / 1.25 / 1.5 | 1 / 1 / 1 | no faster chop, jab, shot or throw |
| 2 | Armor/Garb health per tier | `F_HP` | ×2 (200 / 400 / 800 / 1,600 / 3,200) | ×1.5 (200 / 300 / 450 / 675 / 1,013) | warrior ×1.5, archer ×0.5 of these |
| 2 | Armor/Garb health per level | `F_LV_X` (new) | +10% of tier start (5/5 = ×1.5) | +5% (5/5 = ×1.25) | other ladders keep 10% |
| 3 | Arms/Bows damage per tier | `F_DMG` | ×2 (10 / 20 / 40 / 80 / 160) | ×1.5 (10 / 15 / 22.5 / 33.8 / 50.6) | warrior ×1, archer ×2 of these |
| 3 | Arms/Bows damage per level | `F_LV_X` (shared with health) | +10% | +5% | a fighter tier is now ×2.25 fight strength, one enemy kind step |
| 4 | Hunter levels | `HUNTER_KINDS` (new) | one kind: 800 / 70 a shot | Hunter 800 / 70, Trapper 1,200 / 105, Marksman 1,800 / 158 | one level per camp |
| 5 | Wolf pack size | `PACK`, `THREAT.WOLF`, `packSize` (new) | 4 + floor(threat): 5 / 6 / 7 / 8 / 9 / 10 | 3 + 2 × whole threat level: 5 / 7 / 9 / 11 / 13 / 15 | threat 1 … 6; zombies and wasps stay without levels (both tried, then taken out); wasps don't grow in number either |
| 6 | Fox and warthog groups | `WILD.fox.n`, `WILD.hog.n`, `wildMix` (new) | 3 at every threat | 4 at threat 2, +1 a level, the extra ones of the group's lowest level: 4 / 5 / 6 / 7 / 8 at threats 2 … 6 | |

Net after change 1, for one beaver versus a kit:

| | Damage/s | Health | Fight strength (dmg/s × hp) | Per 4 or 16 kits used |
|---|---|---|---|---|
| Teen, before | ×1.875 | ×2 | ×3.75 | 47% output, 50% health |
| Teen, after | ×1.25 | ×1.25 | ×1.56 | 31% output, 31% health |
| Adult, before | ×3 | ×4 | ×12 | 19% output, 25% health |
| Adult, after | ×1.5 | ×1.5 | ×2.25 | 9% output, 9% health |

Fighter health after change 2 (tier start → 5/5):

| Tier | Warrior before | Warrior after | Archer before | Archer after |
|---|---|---|---|---|
| 1 | 300 → 450 | 300 → 375 | 100 → 150 | 100 → 125 |
| 2 | 600 → 900 | 450 → 563 | 200 → 300 | 150 → 188 |
| 3 | 1,200 → 1,800 | 675 → 844 | 400 → 600 | 225 → 281 |
| 4 | 2,400 → 3,600 | 1,013 → 1,266 | 800 → 1,200 | 338 → 422 |
| 5 | 4,800 → 7,200 | 1,519 → 1,898 | 1,600 → 2,400 | 506 → 633 |

Fighter damage after change 3 (tier start → 5/5):

| Tier | Warrior jab before | after | Archer shot before | after |
|---|---|---|---|---|
| 1 | 10 → 15 | 10 → 12.5 | 20 → 30 | 20 → 25 |
| 2 | 20 → 30 | 15 → 18.8 | 40 → 60 | 30 → 37.5 |
| 3 | 40 → 60 | 22.5 → 28.1 | 80 → 120 | 45 → 56.3 |
| 4 | 80 → 120 | 33.8 → 42.2 | 160 → 240 | 67.5 → 84.4 |
| 5 | 160 → 240 | 50.6 → 63.3 | 320 → 480 | 101 → 127 |

Fight strength (damage × health) of one fighter, tier 1 new → tier 5 at 5/5: before ×576 (damage and health ×24 each), after ×40 (×6.3 each).

All levels follow the shared rule: ×1.5 health and damage per level, gray-tier from threat 2, white-tier from threat 5, 3 threat points to take over. Zombies and wasps (on purpose) and storm beasts (weather is off) have one kind.

Not changed: base health and damage of every unit and enemy, worker Health, prices, `HAUL_SPEED` by age (260 / 350 / 430 px/s), growing-up wood and time.
Docs updated: README, help card in index.html, CLAUDE.md.
