# Dam Beaver

A 2D web game about leading a beaver family into the wild. You are a beaver who doesn't lift a paw: you walk your family out through an infinite forest, and **the beavers do all the work**. They fell the trees, haul the wood to your dams, blast through cliffs and fight off everything that bites. The farther you go, the tougher the trees and the worse the company, so you spend the wood on steadily better tools, and every fifth upgrade is a new tool that costs far more than the small steps between: teeth to a flint hatchet to a bronze axe to an iron axe.

Play: https://sailormetz.github.io/dam-beaver/

This began as a rework of the first version of the game, which is still at https://sailormetz.github.io/beaver-dam/, and is now where the game carries on. It keeps its own save (it never reads or changes the first version's save).

This page describes the game as it plays today. Where it's headed (more units, buildings, enemies and things to find out in the wild) is in [DESIGN.md](DESIGN.md), and a good deal here will change on the way.

- Desktop: WASD / arrows to walk, 1 / 2 to buy Chop / Haul, 3 Blast, 4 / 5 the warriors' Weapon / Armor, 6 Grow the Dam, 7 / 8 the archers' Weapon / Armor, Q / E / R / T to make a free kit a worker / warrior / archer / demolition beaver, F to change strategy, U (or Esc to close) for the upgrades panel, B for the build menu (C toggles canal digging, V new dam, N nursery). Tap the little ? in the bottom-right corner for help.
- Phone: hold & drag anywhere to steer.
- 📊 **Tallies**: under the tree and family counts, the HUD keeps a running count of ☠️ enemies killed (wolves, zombies, hunters, eagles, storm beasts and wasps, by anyone: fighters or lightning) and 🪦 beavers lost (every kit that dies). They're saved with your game.
- 🗺️ **Map**: the round dam button above the ? (or M) opens a big overhead map: the river, your canals and ponds, every dam with its level, cliffs, and where the forest still stands versus where you've cleared it. Drag to pan, pinch (or scroll) or use −/+ to zoom, 🎯 to jump back to yourself. The game pauses while it's open.

## You only lead

- **Your beaver can't chop or carry.** A new game starts with **no family at all**: the first thing to do is follow a pink arrow to a female and lead her home. Once you have workers, they work the trees around wherever you stand, so the game is walking your crew to fresh forest, keeping them alive, and choosing what to upgrade.
- Your beaver is the one wearing the **golden crown** 👑, so you can always pick it out of the family.
- **Strategy.** The button at the **bottom centre** of the screen (F on a keyboard) sets how the whole family behaves. Each tap moves to the next of three modes, and the button shows the one you're in:
  - 🌿 **Natural** (green): workers forage in the fan in front of you and fighters fight whatever turns up. This is the normal game.
  - 🛡️ **Defensive** (amber): workers stop chopping and hauling, and pack into a **tight block right behind you** (1 to 6 abreast, rows 26 px apart for kits), following your path so you can thread them past cliffs and out of danger. Fighters still fight. A worker keeps the wood it's carrying and stashes it if you lead it through a dam.
  - 🏃 **Retreat** (red): the same, and the fighters stop fighting too. Everyone comes back to you and holds formation: workers in their tight block behind you, then warriors and archers in their ranks behind.
  - The mode is saved with your game. Wounded beavers still limp home in any mode, and stepping into a dam still sends everyone in to sleep.
- You have 100 HP. Heal at any dam. Faint and you just wake up at the nearest dam.
- Outside the quiet woods (below), wasp nests hang in about 2% of trees. When one is chopped, a swarm comes out for 10s (5 a sting). Fighters swat them.
- There are **four jobs**, set in the 🦫 Family section (or Q / E / R / T): 🪓 **Workers**, two kinds of fighter, 🗡️ **Warriors** and 🏹 **Archers**, and 🧨 **Demolition** beavers, who blast cliffs. A big number shows your **free beavers** of the picked kind (resting at a dam), and a colour bar shows the split. **+ takes a free kit, − frees one.** 🏠 Everyone rests frees every kit at once.
- 🌱 **Growing up.** Four kits can grow into one **teen**, and four teens into one **adult** (🌱 Grow up, in the 🦫 Family section at a dam). It can't be undone. Health is the main gain: a teen has **2.5× a kit's health** and an adult 2.5× a teen's (6.25× a kit's). **Damage and load grow 1.5× each time** (2.25× a kit's for an adult): chopping, spear jabs, arrows, dynamite and how much wood they carry. They also **act faster**: a teen swings, jabs and shoots at **1.25×** a kit's rate and an adult at **1.5×** (a kit warrior jabs once a second, a teen every 0.8 s, an adult every 0.67 s; archers shoot every 1.5 / 1.2 / 1.0 s; chopping and dynamite throws speed up the same way). So four kits into one teen keeps about 94% of their combined output, and sixteen kits into one adult about 84%, and it frees 3 places in your population each time, so the same dams hold a much stronger family. **Growing up costs fish**: 10 🐟 for a teen and 40 🐟 for an adult, on top of the four beavers. Fish come from fisheries (below), and the Grow up button shows the price and how many you have. Free beavers are used first, then workers, then warriors, archers and demolition beavers, and the grown one takes the job most of the four had. You can tell them apart at a glance: **kits** are small and light tan, **teens** are a true brown and about 25% bigger, and **adults** are a deep brownish gray and 25% bigger again (bigger than you).
- The 🦫 Family section has three tabs, **Kits / Teens / Adults**. The tab you pick is the kind that + and − (and Q / E) move, so you can put, say, adults on the spears and kits on the axes. Each job row lists how many of each kind it has.
- 🧺 The bar under your HP is the **field load**: all the wood your workers are carrying right now, against how much they can hold. When a tree falls, its wood goes to the worker that felled it; whatever that worker can't hold is spread over your other workers' loads, wherever they are, and wood is only dropped when every worker is full. The numbers under it say the same thing (42 / 420 🪵): the second is every worker's load added up, so it grows with Haul upgrades and with teens and adults.
- 💨 **Everyone moves at one fixed pace.** There is no speed upgrade. You walk at 214 px a second (60% faster in water), and kits and fighters keep a set ratio to that.

## The upgrade ladders

Every job has its own ladders, and every ladder is the same shape: **7 tiers of 5 levels**. A tier is a new tool; a level is a small improvement to the tool you have. A new tool starts at 0/5, and you buy all five of its levels before the next tool. **Levels are cheap and tiers are steep**: inside a tier each level costs 10% more than the last; the step to the second tool costs 1,800 for Chop and Haul, 4,000 for armor and 5,000 for weapons and Blast, and each later step costs 8 times the one before. A new tool's first level costs a sixth of the step that bought it. Upgrades are bought in the panel at a dam and apply to every beaver in that job at once.

**Only the first four tiers can be bought, with wood.** Tiers 5 to 7 are shown locked 🔒: they are waiting for resources that aren't in the game yet. So a ladder has 23 upgrades to buy for now (20 levels and 3 new tools).

| Ladder | Tier 1 | Tier 2 | Tier 3 | Tier 4 | 🔒 Tier 5 | 🔒 Tier 6 | 🔒 Tier 7 |
|---|---|---|---|---|---|---|---|
| 🪓 **Chop** (workers) | Teeth | Flint hatchet | Bronze axe | Iron axe | Bow saw | Crosscut saw | Chainsaw |
| 🧺 **Haul** (workers) | Cheek pouch | Bark basket | Pack frame | Travois | Wheelbarrow | Hand cart | Log cart |
| 🗡️ **Weapon** (warriors) | Sharpened stick | Wooden spear | Flint spear | Bronze spear | Iron pike | Steel pike | Halberd |
| 🛡️ **Armor** (warriors) | Fur | Hide vest | Bark plate | Boiled leather | Bronze scale | Iron scale | Steel plate |
| 🏹 **Weapon** (archers) | Sling | Short bow | Hunting bow | Recurve bow | Longbow | Crossbow | Arbalest |
| 🧣 **Armor** (archers) | Leaf cloak | Fur hood | Padded jerkin | Leather jerkin | Studded leather | Brigandine | Feather mantle |
| 🧨 **Blast** (demolition) | Firecracker | Dynamite stick | Twin sticks | Dynamite bundle | Powder keg | Nitro flask | Nitro barrel |

**Every level adds 10% of what its tool starts with**, so a tool at 5/5 is one and a half times as good as when it was new (teeth chop 1, then 1.1, 1.2 … 1.5; the flint hatchet 3, 3.3 … 4.5).

What the four wood tiers do, and what they cost. **These numbers are placeholders**: they will be redone together with the trees' and enemies' numbers.

| Ladder | At the start of tiers 1 / 2 / 3 / 4 | A level adds, in tiers 1 / 2 / 3 / 4 | First level of each tier costs 🪵 | The step to tiers 2 / 3 / 4 costs 🪵 | Whole ladder |
|---|---|---|---|---|---|
| 🪓 Chop | 1 / 3 / 9 / 25 damage a swing | +0.1 / 0.3 / 0.9 / 2.5 | 75 · 300 · 2,400 · 19,200 | 1,800 · 14,400 · 115,200 | 265,567 |
| 🧺 Haul | 8 / 28 / 90 / 280 wood a worker | +0.8 / 2.8 / 9 / 28 | 94 · 300 · 2,400 · 19,200 | 1,800 · 14,400 · 115,200 | 265,683 |
| 🗡️ Weapon (warriors) | 7 / 14 / 24.5 / 42 a jab (63 at the top) | +0.7 / 1.4 / 2.45 / 4.2 | 375 · 834 · 6,667 · 53,334 | 5,000 · 40,000 · 320,000 | 738,694 |
| 🛡️ Armor (warriors) | 120 / 240 / 420 / 720 HP (1,080 at the top) | +12 / 24 / 42 / 72 | 313 · 667 · 5,334 · 42,667 | 4,000 · 32,000 · 256,000 | 591,033 |
| 🏹 Weapon (archers) | 20 / 40 / 70 / 120 a shot (180 at the top) | +2 / 4 / 7 / 12 | 375 · 834 · 6,667 · 53,334 | 5,000 · 40,000 · 320,000 | 738,694 |
| 🧣 Armor (archers) | 40 / 80 / 140 / 240 HP (360 at the top) | +4 / 8 / 14 / 24 | 313 · 667 · 5,334 · 42,667 | 4,000 · 32,000 · 256,000 | 591,033 |
| 🧨 Blast | 20 / 36 / 65 / 115 cliff damage a throw; leftover damage spills 1 / 2 / 3 / 4 blocks out | +2 / 3.6 / 6.5 / 11.5 | 375 · 834 · 6,667 · 53,334 | 5,000 · 40,000 · 320,000 | 738,694 |

Each Chop tier also adds a 3% chance that a falling tree knocks the next one over.

**Older saves:** the ladders used to be 3 or 5 tiers of 10 levels with different tools, and the old levels don't map onto the new ones. A save from then starts every ladder again and gets back all the wood it spent on them.

Workers can't break rock: cliffs are the demolition beavers' job alone. There are no machines either; an older version had trucks, harvesters and an Earth Mover.

## Trees

Seven land squares in ten hold a tree. There are seven kinds, and **any tool cuts any of them**: nothing is locked, but the bigger kinds have so much life that the wrong tool is just hopelessly slow. A bigger tree gives more wood in total and slightly more for each bite too (0.30 wood per point of life for a Sapling, rising to 0.50 for an Ancient), so the forest pays better the further out you work.

| Tree | Life | Wood | First appears | At its most common around |
|---|---|---|---|---|
| Sapling | 10 | 3 | home | home (8 trees in 10) |
| Pine | 35 | 11 | home (2 trees in 10) | threat 1.7 (300 m) |
| Birch | 125 | 45 | threat 0.8 (190 m) | threat 3.3 (570 m) |
| Oak | 440 | 170 | threat 2.5 (425 m) | threat 5 (890 m) |
| Cedar | 1,500 | 630 | threat 4.2 (725 m) | threat 6.7 (1,250 m) |
| Redwood | 5,400 | 2,500 | threat 5.8 (1,065 m) | threat 8.3 (1,640 m) |
| Ancient | 19,000 | 9,500 | threat 7.5 (1,440 m) | threat 10 (2,060 m) and beyond |

**The forest changes slowly.** A new kind starts as the odd tree and spreads over two and a half points of threat. The next kind starts creeping in before it has finished, and the smaller kinds thin out but never disappear. Measured mixes (Sapling / Pine / Birch / Oak / Cedar / Redwood / Ancient, in %):

| Where | Mix |
|---|---|
| Home | 78 / 22 |
| Threat 1 (210 m) | 59 / 37 / 4 |
| Threat 2 (345 m) | 38 / 38 / 24 |
| Threat 4 (690 m) | 17 / 17 / 36 / 30 |
| Threat 6 (1,100 m) | 8 / 8 / 16 / 30 / 36 / 3 |
| Threat 8 (1,560 m) | 3 / 3 / 7 / 13 / 25 / 39 / 10 |
| Threat 10 (2,060 m) and beyond | 1 / 2 / 3 / 6 / 12 / 25 / 51 |

A kit's bite does 1 damage about twice a second, so three kits take a Sapling down in a second and a half and a Pine in under 4, and would need over 6 minutes on a Redwood.

## Workers

- 🪓 **Chopping: the fan.** Workers follow you in a **fan in front of you**: arcs of spots, ring after ring as the crew grows, each worker chopping the trees around its own spot. Walk and the fan sweeps a swath in the direction you're heading; turn and it swings round. **Stand still** and the fan stays where it is: each worker clears the trees farther out around its spot (up to about 300 px from it, including trees beside you and just behind you), comes back, and then stands and waits for you to lead on. While you walk they only take trees ahead of you, within about 100 px of their spots. They never go far (about 250–300 px from you at most), so you clear land by pointing them at it: walk nonstop with weak tools and they can't keep up with the chopping; pause and they finish what's in reach. Each worker goes for a tree nobody is on first; when there isn't one in reach it joins a tree that's already being chopped, and they stand evenly round the trunk. **The bigger the tree, the more can work on it at once**: 3 on a Sapling or Pine, 4 on a Birch, 5 on an Oak, 6 on a Redwood, 8 on an Ancient (it was 2 on any tree). The wood goes into each worker's own load. When it's full they walk the load to the nearest dam themselves, stash it at that dam's bonus, and hurry back. Kits find their way around cliffs. A worker that dies loses what it was carrying.
- 🧺 **Hauling.** A worker with a full load runs it to the nearest dam and runs back to the crew at the same speed, faster than it normally walks, and faster the more grown it is: a **kit at 1.25×** a kit's normal pace, a **teen at 1.75×**, an **adult at 2.25×**. Over a 1,300 px trip a kit takes about 6 s each way, a teen a bit over 4 s, an adult a bit over 3 s. A load never slows a worker down.
- ⛰️ **Cliffs.** Workers can't get through them, and neither can you: only 🧨 demolition beavers break cliffs (below). A blasted block turns to rubble you can walk, swim and dig canals through, for good. A half-broken block heals if you reload.

## Demolition beavers

- 🧨 A demolition beaver does one thing: it **throws dynamite at cliff blocks**. It can't chop, carry or fight, and it has a worker's health (45 as a kit).
- With nothing to blast it stands in the ranks behind you, after the archers. When a cliff block is within about **190 px of you** it walks to the open ground beside it and throws from up to **120 px** away, once every **3 seconds**. While you walk it only blasts what's ahead of you; while you stand it blasts all round.
- A cliff block has 100 HP and a firecracker does **20**, so a single kit with no upgrades clears a block in **5 throws** (about 13 seconds). It brings in no wood, so every demolition beaver is a worker you don't have.
- It grows up like the others: a teen does 1.5× the damage and throws every 2.4 s (a block in 4 throws), an adult 2.25× every 2 s (a block in 3 throws).
- **Leftover damage spills**: whatever a blast has left after its block is gone goes into the cliff blocks around it, nearest first. An adult with a fully upgraded Dynamite bundle (the best you can buy for now) does about 1,800 in one throw: its own block and 17 more, if that many are within 4 blocks.
- Dynamite hurts nothing but rock: not trees, not enemies, not your family.
- In 🛡️ Defensive and 🏃 Retreat they hold their ranks and throw nothing. Inside a dam they sleep with everyone else.

## Fighters

- There are two kinds of fighter, and they are built to need each other. Level for level, an archer hits about **3× as hard** as a warrior and has **a third of the health**.
  - 🗡️ **Warriors** are the wall: 120 HP and a 7-damage jab once a second at the start. They surround an enemy, up to 6 evenly spaced in a ring with extras waiting just outside, so one foe takes at most about 6 jabs a second. A jab knocks a wolf back. They swat wasps.
  - 🏹 **Archers** are the damage: 40 HP and a 20-damage shot every 1.5 seconds at the start, from up to 230 px away. Any number of them can shoot the same foe, and their arrows reach an **eagle at any height** (spears only reach one that has swooped low). They **shoot wasps** too, one arrow each, when there's nothing bigger to fight; three archers clear a swarm of 5 in under 2 seconds, about as fast as three warriors. But an arrow doesn't knock anything back, cliffs block their line of fire, and they don't back away: whatever reaches them bites, and two wolf bites put an archer kit out of the fight. A hunter's musket ball (40) kills one outright until you buy Garb.
- With nothing to fight they march in **ranks stacked right behind you** (the workers have the front): warriors in the front ranks, archers behind them.
- Benchmarks against a 3-wolf pack with no upgrades, 4 fighters, 4 runs each: **4 warriors** win in 17–20 s and lose 0–1 beside a dam, but far from one they lose 1–3 and sometimes the fight (the wounded have nowhere to limp to). **4 archers** win in 8–16 s but lose 1–3 of the 4. **2 warriors + 2 archers** win in 11–16 s and lose 0–1, near a dam or far.
- There are no treasure chests or gear: an older version had ten chests of warrior gear with their own upgrade menu. A save from then gets back the wood it spent upgrading gear. A fighter is exactly what its two tracks make it.

## Family and dams

- **Grow your family.** **The first two females of a game give their kit the moment they nest**; every one after that takes 45 seconds, at any dam. Three female beavers wait out in the woods at any time, **around you**: each is **45 to 65 m away** when she appears, and each new one goes on whichever side of you has the fewest, so they're spread around you instead of bunched together. Walk about 14 m past that range from one (79 m) and she turns up nearer, on an emptier side, so they keep up with you as you explore. None ever appears or vanishes on screen, and one that is following you or nesting is never moved. Faint pink arrows point to the ones off screen, and the nearest has a distance label. Touch one and she follows you; you can lead **up to 2 at once** in a line behind you. Inside any dam ring each takes her own nest; they're pregnant at the same time for **45 seconds**, and **each has one kit**, so bringing 2 home gives you 2 kits together. Then they wander off, and new females keep appearing.
- **Population:** you start with room for **4** beavers, and every dam level at any dam adds room for **4 more** (like houses in Age of Empires). The first Grow the Dam costs 🪵200, and each one after costs three times the last (600, 1,800, 5,400, 16,200…). Each nesting female needs room for her own kit; if there isn't enough, the ones at the back of the line wait until you grow a dam.
- **Warriors fight until they die.** They never limp home, and they don't lie down while there's a foe to fight, even if you step into a dam's ring; switch to Retreat to pull them out. They won't chase a foe more than a little way off your screen.
- **Kits can die for good.** Any other kit hurt to half HP limps home to heal (and goes back to work once healed), but wolves and eagles can still catch it on the way; at 0 HP it dies, leaving a 🪦. Worker kits have 45 HP; warrior kits start at 120 and Armor raises it; archer kits start at 40 and Garb raises it. Teens have 3× that and adults 9×.
- 💤 **Home is nap time.** Walk into any dam's ring and the whole working family comes in after you and dozes there (workers stash what they're carrying on the way in, fighters break off and come too). Walk out and they go straight back to work. There are no buttons for it. You count as inside until you're 16 px past the ring, so they don't flip back and forth while you stand on the edge.
- **📊 Stats** in the upgrades panel shows what one worker, warrior, archer and demolition beaver does as a kit, a teen and an adult with the upgrades you have now (health, damage, speed of work, load), and how many of each you have.
- Two buttons appear above Build while you're inside a dam's safe ring: **🦫 Family** (or G), where you give beavers jobs and grow them up (it shows how many are free), and **🛠️ Upgrades** (or U), for tools, stats and the dam. Both close when you leave the ring. It fills the screen, split into sections you can fold open or shut (🦫 Family, 🪓 Workers, 🗡️ Warriors, 🏹 Archers, 🧨 Demolition, 🏗️ This Dam); the game remembers which are open, and a green badge on each header counts what you can afford there. Close it with the ✕ at the top or the big Close bar at the bottom, or walk out of the ring.
- **Build menu** (🔨 bottom left): dig canals off the river (2 cells wide, 50 wood per step; switch digging ON and every cell you walk onto from the water becomes canal, until you switch it off or run out of wood; you can collapse the menu to see better and keep digging, and the Build button glows blue while it's on) and drop **new dams** on your canals (2,000 wood, ×1.8 for each one after; at least 12 cells from any other dam). Every dam works exactly like the home dam: it starts at Lv1, has its own Grow the Dam upgrade (buy it while standing in that dam's ring), grows its own pond and safe zone, takes wood at its own multiplier, heals you and your kits, and has its own 🛠️ UPGRADES button. Every dam level anywhere adds room for 4 more beavers, the female nests at whichever dam you lead her to, and resting kits go home to the nearest dam. **A dam's circle is its pond and its safe zone at once**: the round pond you see is exactly the safe ring. It starts about 2.7 cells across in radius and grows only 10% of that per level (Lv10 is twice the size).
- 🐟 **Fish from dams.** Every dam, the home dam included, catches **1 fish every 2 minutes** and holds **10**, whatever its level. So a family with no fishery can still raise a teen (10 fish) after 20 minutes, and each new dam adds another slow catch. Fisheries are four times as fast.
- 🐟 **Fishery** (Build menu, H): a fish trap built in a dam's pond where you're standing, placed like a nursery. Each one catches **1 fish every 2 minutes** (the same as a dam) and adds **storage for 20**; when your storage is full the fisheries stop until you spend some. Fish go straight into one shared count (🐟 in the top bar, next to your population): nobody carries them and nothing steals them. **Fish are only for growing beavers up.** The first fishery costs 🪵800 and each one after costs 60% more (1,280, 2,048…). A dam holds **one fishery per dam level**, counted apart from its nurseries, so the home dam needs its first Grow before it can take one.
- 🛖 **Nursery** (Build menu, N): a beaver lodge built in a dam's pond where you're standing (not on the dam itself or its buttons). Each one raises a kit on its own every **5 minutes (1⅔ day/night cycles)**, as long as there's room in your population for it; a timer ring above it counts down. A dam holds **2 nurseries per level** (none at Lv0). They're pricey: 🪵5,000 for the first, ×1.35 for each one after. For comparison, a female brings 1 kit in 45 seconds but you have to find her and lead her home.
- Water is a beaver highway: you and your family swim 60% faster in the river and canals. Wolves slow down in water.

## What's out there

- 🌳 **The quiet woods.** Everything within about **40 cells of the home dam** (a bit over two phone screens up or down, about five sideways) is a safe place to learn and build. Nothing marks it on screen or on the map, but **no enemy ever spawns there**: no wasp nests in its trees, no eagles, no hunter camps, and while you're inside it no wolf pack, zombie horde or storm beast appears. Step outside at night and that night's wolves and zombies come then. Anything you pick up outside can still follow you back in, and storm weather (not its beasts) still reaches the outer part. The trees in here are 8 Saplings to 2 Pines; the bigger kinds start outside.
- A day is **2 minutes** and a night **1 minute**. At night a pack of wolves (3 near home and more the farther out you are; a brown wolf has 120 HP and bites for 15) hunts you and your family. A dam's ring is always a safe zone: no wolves, no wasps, no damage.
- ⚠️ **The farther out, the worse it gets.** How dangerous a place is depends only on how far it is from the home dam, never on how big your family is. Call it **threat**: 0 inside the quiet woods, 1 at 70 cells from home (a cell is one square of the forest grid, 3 m across), about 2.8 at 160, 4.8 at 280, 8 at 520 and 13.5 at 1,000, so it climbs fast at first and ever more slowly after. Threat never makes an enemy you know stronger: a brown wolf is the same brown wolf everywhere. It does two things:
  - **More of them.** Each point of threat adds **1 wolf** to the night's pack and **2 zombies** to each horde, and storms bring bigger packs.
  - **Tougher kinds you can tell apart.** 🐺 **Brown wolves** (120 HP, 15 a bite) are the only kind near home. **Gray wolves** (bigger; 210 HP, 21 a bite) start joining packs at threat 2, about 116 cells out, and **white wolves** (bigger again; 360 HP, 30 a bite) at threat 5, about 296 cells out. A new kind takes over the pack gradually: at 280 cells a pack is 1 brown and 7 gray; by 520 it is 11 white. When a pack has a tougher kind in it, the howl says so.
  - Wolves are the only enemy with kinds so far. The small numbers in the **top right** of the screen show how far you are from the start in metres (a cell is 3 m, the same metres as on the dam arrows) and the threat there. In metres: the quiet woods end at 120 m, threat 1 is at 210 m, 2 (gray wolves) at about 345 m, 3 at 510 m, 5 (white wolves) at about 890 m and 8 at 1,560 m.
- 🦅 **Eagles** are out day and night. Each one circles its own territory (more of them the farther you go; none within about 46 cells of the home dam, and dams scare them off). Get too close and it screeches, hovers over you and dive-bombs for 25 damage, lands on its prey for a moment, then climbs and dives again until you leave its territory or reach a safe zone. 260 HP: fighters guard whoever it's hunting and can only spear it when it swoops low. A killed eagle's territory stays empty for 4 minutes.
- 🎯 **Hunters** are the toughest foes: humans with muskets, 2 to a camp (a tent and a campfire in a clearing), only far from home (about 50+ cells out, more of them farther away). They sit and stroll around their fire, sweeping a **vision cone** you can see on the ground (yellow = calm, orange = searching, red = after someone; shorter at night). Cliffs block their view, and anything right next to them gets heard. When one spots a beaver the whole camp aims: a red **danger lane** narrows from the musket onto its target while a reticle ring closes in (about 1.3s; 0.8s up close). Then the lane **locks**: it stops following, shrinks to the real hit width, flashes, and you get a "⚠️ DODGE!". You have 0.5s to step out of the lane sideways before the shot. Each shot does 40 (a worker dies in 2, you in 3), then a 2.6s reload while they chase. Lose them and they search where they last saw you, then go back to camp. 420 HP; up close they aim faster and club anything within reach (18). Fighters fight hunters that are after someone or close by. Kill both hunters and the camp burns down for good; about 5 minutes later hunters set up a brand-new camp somewhere else, in an empty patch of forest off-screen.
- 🌩️ **Storms** roll in at dawn on every 7th day (the night before, you get a warning) and last **60 seconds**. They're **regional**: the storm hits the biome you're standing in at dawn (by direction from home) and only that biome, strongest deep inside it. Home's core (about 10 cells) and the other three directions stay calm, so walking out of the biome gets you out of the storm. A badge under your HP shows the storm and time left (red while you're in it), and the 🗺️ map tints its region.
  - ❄️ **Blizzard** (snowy north): everyone moves 25% slower on land, rivers, canals and ponds freeze (no swimming speed bonus, wolves cross the ice at full speed), and a white haze shrinks what you can see. 🦡 **Wolverines** roam in packs of 3–6: 180 HP (1.5× a wolf), only 8 per bite but they bite every half second, and they're faster than you in snow.
  - ⛈️ **Thunderstorm** (eastern pines): lightning strikes around you every 2–4 s. A glowing circle gives 1 s of warning, then it hits for 40 (a musket shot); it hurts enemies too (60). A strike next to a tree sets it on fire; fire spreads to neighbours and burns trees down with no wood, and standing in it burns you. 🐻 **Bears** (1–3): 600 HP (the toughest foe, more than a hunter), 35 per swipe and a swipe knocks you back, but they're slow.
  - 🌫️ **Flood & Fog** (southern marsh): the river swells 2 cells wider on each side (trees there go under until it passes), thick fog hides anything not close, and dams heal at half speed. 🐊 **Gators** (3–7) lurk underwater as a pair of eyes and a wake and can't be hit there. When something swims close, one surfaces and grabs it: you take 30 and are held for 2 s; a kit takes 10 and then 6 a second, so it dies in about 6 s unless the gator takes 60 damage and lets go. After a grab the gator rests on the surface for a few seconds, where fighters can hit it (300 HP).
  - 🌬️ **Windstorm** (autumn west): the wind (shown by an arrow) pushes everyone about 80 px/s and shifts direction now and then, every worker's load leaks 1% a second, and trees blow over every few seconds (a red ⚠️ shadow shows where; 30 if it lands on you; no wood). 🦝 **Raccoon bandits** (3–6) don't fight: 90 HP, the fastest thing around. They snatch half of a worker's load or 3% of a dam's stash (up to 600) from the edge of its ring, then run for it. Kill one before it gets away and the wood goes back to your stash with 50% extra.
  - Storm foes don't follow you out of their storm, and they leave when it ends. A storm starts at dawn and is over well before nightfall, so it never overlaps the night's wolves and zombies.
- 🧟 **Zombies** come in hordes: undead beavers with a lot of HP (220, nearly twice a wolf) but weak bites (6, under half a wolf's) who shamble at well under half your speed and wade slowly through water. Two hordes rise each night, at dusk and at midnight (30 seconds later), a short way off-screen, and crumble to dust at dawn. A horde is 6 zombies near home and more the farther out you are (at most 45). They can't enter a dam ring.
- The farther from the dam, the more cliffs you'll find (impassable, go around).
- The world slowly changes look as you travel: snowy north, pine forest east, marshy south, colorful autumn woods west.
- Progress saves in browser cookies and localStorage (the map of felled trees is stored as packed bitmaps, so the forest never grows back). To start over, open the ? help card and tap **🔄 Restart game** at the bottom, then tap it again within 4 seconds to confirm (or add `?reset` to the URL). It clears only this version's save.
