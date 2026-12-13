# Dam Beaver: kits do everything

A stupid, mindless 2D web game about clearing land. You are a beaver who doesn't lift a paw: you lead a family of kits through an infinite forest, and **the kits do all the work**. They fell the trees, haul the wood to your dams, chip through cliffs and fight off everything that bites. You spend the wood on steadily better tools, and every tenth upgrade is a big jump: teeth to hatchets to chainsaws to a harvester, cheek pouches to wheelbarrows to a truck.

Play: https://sailormetz.github.io/beaver-dam-2/

This is a rework of the original game, which is still at https://sailormetz.github.io/beaver-dam/. The rework keeps its own save (it never reads or changes the original game's save), so everyone starts a new game.

- Desktop: WASD / arrows to walk, 1–5 to buy Chop / Haul / Rock / Arms / Armor, 6 Grow the Dam, Q / E to make a free kit a worker / fighter, R / T / X / Y to park or run the truck / harvester / grinder / war machine, F to board or leave the Earth Mover, U (or Esc to close) for the upgrades panel, B for the build menu (C toggles canal digging, V new dam, N nursery). Tap the little ? in the bottom-right corner for help.
- Phone: hold & drag anywhere to steer.
- 📊 **Tallies**: under the tree and family counts, the HUD keeps a running count of ☠️ enemies killed (wolves, zombies, hunters, eagles, storm beasts and wasps, by anyone: fighters, gear, war machines or lightning) and 🪦 beavers lost (every kit that dies, including crews in a wrecked machine). They're saved with your game.
- 🗺️ **Map**: the round dam button above the ? (or M) opens a big overhead map: the river, your canals and ponds, every dam with its level, cliffs, and where the forest still stands versus where you've cleared it. Drag to pan, pinch (or scroll) or use −/+ to zoom, 🎯 to jump back to yourself. The game pauses while it's open.

## You only lead

- **Your beaver can't chop or carry.** A new game starts with **2 worker kits**. They work the trees around wherever you stand, so the game is walking your crew to fresh forest, keeping them alive, and choosing what to upgrade.
- You have 100 HP. Heal at any dam. Faint and you just wake up at the nearest dam.
- Outside the quiet woods (below), wasp nests hang in about 2% of trees. When one is chopped, a swarm comes out for 10s (5 a sting). Fighters swat them.
- There are only **two jobs**, set in the 🦫 Family section (or Q / E): 🪓 **Workers** and 🗡️ **Fighters**. A big number shows your **free kits** (resting at a dam), and a colour bar shows the split. **+ takes a free kit, − frees one.** 🏠 Everyone rests frees every kit at once.
- 🧺 The bar under your HP is the **field load**: all the wood your kits and machines are carrying right now, against how much they can hold.
- 💨 **Everyone moves at one fixed pace.** There is no speed upgrade. You walk at 214 px a second (60% faster in water), and kits, fighters and machines keep a set ratio to that.

## The upgrade tracks

Every track is a long row of small upgrades. **Ten upgrades make a tier**: nine small steps, and the tenth (the green button, 3× the price) unlocks the next tool. Inside a tier each step costs 10% more than the last. Upgrades are bought in the panel at a dam and apply to every kit in that job at once.

**🪓 Workers**

| Track | On foot (per worker) | Machine tiers | First step of each tier costs 🪵 |
|---|---|---|---|
| 🪓 **Chop** | Teeth 1 damage a swing · Flint hatchet 3 · Iron axe 9 · Crosscut saw 25, 2 trees a swing · Chainsaw 70, 3 trees a swing and a faster swing. +7% a step. Each tier adds a 3% chance that a falling tree knocks the next one over. | 🚜 **Harvester**, 5 sizes (Harvester, Twin-drum harvester, Feller, Mulcher, Timber Titan) | 12 · 150 · 900 · 3,000 · 8,000 · 40K · 100K · 250K · 500K · 1M |
| 🧺 **Haul** | Cheek pouch 8 wood · Bark basket 28 · Pack frame 90 · Wheelbarrow 280 and half the slowdown from a full load · Log cart 800. +8% a step. | 🚚 **Truck**, 5 sizes (Truck, Dump truck, Log hauler, Heavy hauler, Road train) | 15 · 120 · 700 · 2,400 · 6,500 · 32K · 80K · 200K · 400K · 800K |
| ⛏️ **Rock** | Stone pick 0.5 cliff damage a second · Iron pick 0.9 · Sledgehammer 1.6 · Jackhammer 2.8 · Rock drill 5. +7% a step. | ⛏️ **Grinder**, 5 sizes (Grinder, Wide grinder, Rock eater, Cliff breaker, Mountain mill) | 60 · 300 · 1,500 · 5,000 · 14K · 40K · 90K · 220K · 450K · 900K |

**🗡️ Fighters**

| Track | Tiers | First step of each tier costs 🪵 |
|---|---|---|
| 🗡️ **Arms** (130 upgrades) | On foot: Wooden spear, Flint spear, Iron pike. A jab does 10, +1 an upgrade, +5 a tier (49 at the top of the pike), once a second. Then the 10 war machines, Humvee to Starbreaker (below). | 60 · 250 · 1,500 · then 5,000 · 9,000 · 16K · 28K · 50K · 90K · 160K · 280K · 500K · 900K |
| 🛡️ **Armor** (50 upgrades) | Fur, Hide vest, Bark plate, Iron scale, Steel plate. Fighter HP is 80, +6 an upgrade, +30 a tier (494 at the top; a wolf bites for 15). | 50 · 200 · 800 · 3,000 · 10,000 |

Rough pace with no fights, leading the crew through fresh forest in short walks: 2 workers with teeth bring in about 30–50 wood a minute; 6 with flint hatchets up to about 200; 16 with iron axes about 800–1,500; 30 with chainsaws about 7,000–20,000. How you lead matters a lot: the numbers swing by 2–3× with how often you move on. The first harvester costs a few minutes of chainsaw income. Prices for the bigger machines were set when a speed upgrade existed, so they will feel slow until they're retuned.

## Workers

- 🪓 **Chopping: the fan.** Workers follow you in a **fan in front of you**: arcs of spots, ring after ring as the crew grows, each worker chopping the trees around its own spot. Walk and the fan sweeps a swath in the direction you're heading; turn and it swings round. **Stand still** and the fan stays where it is: each worker clears the trees a little farther out in front of its spot, comes back, and then stands and waits for you to lead on. They only work in front of you and close by, so you clear land by pointing them at it: walk nonstop with weak tools and they can't keep up with the chopping; pause and they finish what's in reach. The wood goes into each worker's own load. When it's full they unload into the truck if it's within about 12 cells and has room; with no truck they walk the load to the nearest dam themselves, stash it at that dam's bonus, and hurry back. Kits find their way around cliffs. A worker that dies loses what it was carrying.
- ⛏️ **Chipping rock on foot.** Cliffs have 100 HP a block. Walk up to a cliff and face it: up to **6 workers** line up and chip the block in front of you. With stone picks that's 33 seconds a block for a full crew of 6; with rock drills about 3. The block turns to rubble you can walk, swim and dig canals through, for good. A half-chipped block heals if you reload.
- **Machines crew themselves.** When a track reaches its machine tier, workers climb in on their own. First crews go in this order: 🚚 truck (4 workers, and only once you have 8, so someone is left to load it), 🚜 harvester (8), ⛏️ grinder (4). After that the machines grow a size at a time in the same order while there are workers for it, up to the size you've unlocked. The truck and harvester need **twice the crew for each size** (truck 4, 8, 16, 32, 64; harvester 8, 16, 32, 64, 128); the grinder needs 4 more a size (4 … 20). Workers left over stay on foot with the best hand tools.
- Each machine card has a **Park / Run** button (R / T / X / Y). Parking sends its crew back to work on foot, for example the grinder when there are no cliffs about. A parked truck keeps its load until it runs again.
- 🚜 **Harvester**: drives out in front of you with a spinning cutter drum, and when you stop it clears the trees around you. At first it hits 8 trees a chop, 4 times a second, for 400 each (a chainsaw does 70), in a swath about 5 cells wide. Each upgrade is +7% damage and a little more reach, with +1 tree every 3 upgrades; each size multiplies the trees per chop and widens the swath by 20%, and the camera pulls back a little to show it. It cuts into its own hopper (about 12,800 wood a size) and empties it into the truck whenever that's close. With no truck out it drives a full hopper to the nearest dam itself; while the truck is away it waits. 480 HP a size.
- 🚚 **Truck**: follows you and takes loads from workers and the harvester. Its bed holds 30,000 (+4% an upgrade, × its size; four workers with log carts hold 6,400 between them). When the bed is full it drives to the **nearest dam**, stashes the wood at that dam's bonus and comes back, so dams close to the work matter. 240 HP a size.
- ⛏️ **Grinder**: a squat, wide rock eater that runs ahead of the harvester and only grinds cliffs. Face a cliff and walk at it: the drum chews every block it touches at 60 damage a second each (1.7s a block; six rock drills manage 30 on one block), +3% an upgrade and +15% a size. The drum is about 1 cell wide at first and about 5 at the top. While it's out, workers don't chip by hand. 360 HP a size.
- **Machines get hurt.** At half HP a machine drives home for repairs. If it's wrecked, **its whole crew dies**, but the machine is rebuilt at a dam after **2 minutes** and keeps every upgrade.
- 🏭 **Earth Mover**: the capstone. Needs the Harvester tier of Chop, costs 🪵1,000,000 at a dam, and takes **100 workers** every time you board it (F, or the button on its card). You ride inside and steer; it rolls at its own speed (200; you walk at 214) and the camera pulls back.
  - Every tree it touches is flattened into its hopper, which holds 10 truck beds (at least 50,000). Unload by driving into any dam ring.
  - It grinds every cliff block in front of it at once, about 3 seconds a block.
  - It doesn't hurt foes. While you're inside, everything hits the machine instead of you (15,000 HP); it repairs fast in a dam ring (400 HP/s). If it's wrecked you're thrown clear, all 100 workers die and it's gone (another costs 🪵1M).
  - F again parks it where it stands and its crew goes back to work.

## Fighters

- 🗡️ Fighters march in **ranks stacked right behind you** (the workers have the front), and break ranks to swat wasps and fight whatever comes. They surround an enemy, up to 6 evenly spaced in a ring with extras waiting just outside, so one foe takes at most about 6 jabs a second. Benchmarks near a dam: 4 fighters with no upgrades beat a 3-wolf pack in about 15 seconds and sometimes lose one; with 3 upgrades each in Arms and Armor, about 11 seconds with no losses. Far from a dam the same 4 lose, because the wounded have nowhere to limp to.
- 🪖 **War machines**: from Arms tier 4, fighters crew a war machine on their own, **6 per machine tier** (Humvee 6, Bradley 12 … Starbreaker 60). It runs the biggest machine your fighters can crew, up to the one you've unlocked; the rest fight on foot. Each machine has 10 upgrades of +2.5% damage and HP, and a machine below your top one runs fully upgraded. It drives on your left flank, its turret shoots every foe within about 6 cells (eagles at any height too), and the crew fire from the hatches. Y parks it. At half HP it drives home; a wreck kills its crew and it's rebuilt after 2 minutes.

  | Arms tier | Machine | Weapon | Turret dmg/s | HP |
  |---|---|---|---|---|
  | 4 | Humvee | .50 cal machine gun | 130 | 700 |
  | 5 | Bradley | 25mm chain gun, small blasts | 180 | 950 |
  | 6 | Sherman | 75mm cannon, splash | 240 | 1,250 |
  | 7 | T-34 | 85mm cannon, bigger splash | 310 | 1,600 |
  | 8 | Panzer VI Tiger | 88mm, huge splash, knockback | 390 | 2,000 |
  | 9 | Specter Plasma Tank | hovering plasma mortar, sets foes on fire | 490 | 2,500 |
  | 10 | Ion Strider (walker) | chain lightning across 5 foes | 610 | 3,100 |
  | 11 | Railhammer | railgun that pierces a whole line | 760 | 3,800 |
  | 12 | Void Lancer | black-hole shell that drags foes together | 940 | 4,600 |
  | 13 | Starbreaker Dreadnought | sweeping orbital laser | 1,150 | 5,500 |

- ⚔️ **Fighter gear**: 10 treasure chests sit out in the wild, from about 50 cells from home to about 350, spread around the compass and far apart (the nearest two are about 90 cells apart). Each shows as a gold ❓ on the 🗺️ map (and a faint gold arrow when you're within ~35 cells), and each is guarded by zombies that rise when you come near (4 at the closest, up to 22 at the farthest). Touch a chest to open it and its gear is yours at Lv1. Fighters wear **one armor and one weapon at a time** (the same loadout for all of them): pick them in the ⚔️ **Fighter Gear menu** (the ⚔️ button above the map button, G, or from the dam panel). Equip anywhere (the game pauses while the menu is open; tap the worn one again to take it off); upgrade any piece to Lv10 there while you're at a dam (each level costs ×1.55 the last). A new piece equips itself if that slot is empty. Armor: Bark Armor, Acorn Helmet, Swift Boots, Moss Cloak, Thorn Mail. Weapons: Iron Sword, Torch, Beaver Musket, Bomb Satchel, Glow Saber. In order of distance:
  - 🛡️ Bark Armor: −5% damage taken per level
  - ⚔️ Iron Sword: +3 jab damage per level
  - ⛑️ Acorn Helmet: +15 fighter HP per level
  - 👢 Swift Boots: +6% speed and 4% faster jabs per level
  - 🌿 Moss Cloak: fighters heal 0.5 + 0.5/level HP a second anywhere
  - 🌵 Thorn Mail: anything that bites a fighter takes 3 + 3/level back
  - 🔥 Torch: jabs set foes on fire for 3s at 2/level a second (zombies burn 1.5× faster)
  - 🔫 Beaver Musket: a 6 + 4/level shot every 2.5s from up to 260px away, even at eagles up high
  - 💣 Bomb Satchel: a bomb every 8s for 10 + 5/level to every foe near where it lands
  - ✨ Glow Saber: +3 jab damage per level, and each jab slices 2 more foes in reach for half damage
  - Rough benchmark with 8 fighters: no gear beats 10 zombies in ~70s, with 1 wounded.

## Family and dams

- **Grow your family.** Five female beavers wait out in the woods at any time, scattered around your dams: some close, some farther out (the farthest distance grows slowly with every litter). Faint pink arrows point to the ones off screen, and the nearest has a distance label. Touch one and she follows you; you can lead **up to 3 at once** in a line behind you. Inside any dam ring each takes her own nest; they're pregnant at the same time for a day (2 min), and **each has one kit**, so bringing 3 home gives you 3 kits together. Then they wander off, and new females keep appearing.
- Kits need fish: you start with room for 2 kits, and every dam level at any dam adds room for 6 more (like houses in Age of Empires). Each nesting female needs fish for her own kit; if there isn't enough, the ones at the back of the line wait until you grow a dam.
- **Kits can die for good.** A kit hurt to half HP limps home to heal (and goes back to work once healed), but wolves and eagles can still catch it on the way; at 0 HP it dies, leaving a 🪦. Workers have 45 HP; fighters start at 80 and Armor raises it.
- Click the 💤 SLEEP / 🪓 WORK buttons under the dam to park the whole family safely at home or send them back out.
- The upgrades panel only opens inside a dam's safe ring: tap the 🛠️ UPGRADES button under any dam (or press U). It fills the screen, split into sections you can fold open or shut (🦫 Family, 🪓 Workers, 🗡️ Fighters, 🏗️ This Dam); the game remembers which are open, and a green badge on each header counts what you can afford there. Close it with the ✕ at the top or the big Close bar at the bottom, or walk out of the ring.
- **Build menu** (🔨 bottom left): dig canals off the river (2 cells wide, 100 wood per step; switch digging ON and every cell you walk onto from the water becomes canal, until you switch it off or run out of wood; you can collapse the menu to see better and keep digging, and the Build button glows blue while it's on) and drop **new dams** on your canals (2,000 wood, ×1.8 for each one after; at least 12 cells from any other dam). Every dam works exactly like the home dam: it starts at Lv1, has its own Grow the Dam upgrade (buy it while standing in that dam's ring), grows its own pond and safe zone, takes wood at its own multiplier, heals you and your kits, and has SLEEP / WORK buttons. Every dam level anywhere adds fish for 6 more kits, the female nests at whichever dam you lead her to, and resting kits go home to the nearest dam. **A dam's circle is its pond and its safe zone at once**: the round pond you see is exactly the safe ring. It starts about 2.7 cells across in radius and grows only 10% of that per level (Lv10 is twice the size).
- 🛖 **Nursery** (Build menu, N): a beaver lodge built in a dam's pond where you're standing (not on the dam itself or its buttons). Each one raises a kit on its own every **5 minutes (1¼ day/night cycles)**, as long as there's fish for it; a timer ring above it counts down. A dam holds **2 nurseries per level** (none at Lv0). They're pricey: 🪵5,000 for the first, ×1.35 for each one after. For comparison, a female brings 1 kit in 2 minutes but you have to find her and lead her home.
- Water is a beaver highway: you and your family swim 60% faster in the river and canals. Wolves slow down in water.

## What's out there

- 🌳 **The quiet woods.** Everything within about **40 cells of the home dam** (a bit over two phone screens up or down, about five sideways) is a safe place to learn and build. Nothing marks it on screen or on the map, but **no enemy ever spawns there**: no wasp nests in its trees, no eagles, no hunter camps, and while you're inside it no wolf pack, zombie horde, storm beast or treasure guard appears. Step outside at night and that night's wolves and zombies come then. Anything you pick up outside can still follow you back in, and storm weather (not its beasts) still reaches the outer part. The trees in here go up to Birch; the bigger ones are farther out.
- Day and night are **2 minutes each**. At night a pack of wolves (3, plus one per 6 family members; 120 HP, 15 a bite) hunts you and your family. A dam's ring is always a safe zone: no wolves, no wasps, no damage.
- 🦅 **Eagles** are out day and night. Each one circles its own territory (more of them the farther you go; none within about 46 cells of the home dam, and dams scare them off). Get too close and it screeches, hovers over you and dive-bombs for 25 damage, lands on its prey for a moment, then climbs and dives again until you leave its territory or reach a safe zone. 260 HP: fighters guard whoever it's hunting and can only spear it when it swoops low. A killed eagle's territory stays empty for 4 minutes.
- 🎯 **Hunters** are the toughest foes: humans with muskets, 2 to a camp (a tent and a campfire in a clearing), only far from home (about 50+ cells out, more of them farther away). They sit and stroll around their fire, sweeping a **vision cone** you can see on the ground (yellow = calm, orange = searching, red = after someone; shorter at night). Cliffs block their view, and anything right next to them gets heard. When one spots a beaver the whole camp aims: a red **danger lane** narrows from the musket onto its target while a reticle ring closes in (about 1.3s; 0.8s up close). Then the lane **locks**: it stops following, shrinks to the real hit width, flashes, and you get a "⚠️ DODGE!". You have 0.5s to step out of the lane sideways before the shot. Each shot does 40 (a worker dies in 2, you in 3, a truck in 6), then a 2.6s reload while they chase. Lose them and they search where they last saw you, then go back to camp. 420 HP; up close they aim faster and club anything within reach (18). Fighters fight hunters that are after someone or close by. Kill both hunters and the camp burns down for good; about 5 minutes later hunters set up a brand-new camp somewhere else, in an empty patch of forest off-screen.
- 🌩️ **Storms** roll in at dawn on every 7th day (the night before, you get a warning) and last one full day and night. They're **regional**: the storm hits the biome you're standing in at dawn (by direction from home) and only that biome, strongest deep inside it. Home's core (about 10 cells) and the other three directions stay calm, so walking out of the biome gets you out of the storm. A badge under your HP shows the storm and time left (red while you're in it), and the 🗺️ map tints its region.
  - ❄️ **Blizzard** (snowy north): everyone moves 25% slower on land, rivers, canals and ponds freeze (no swimming speed bonus, wolves cross the ice at full speed), and a white haze shrinks what you can see. 🦡 **Wolverines** roam in packs of 3–6: 180 HP (1.5× a wolf), only 8 per bite but they bite every half second, and they're faster than you in snow.
  - ⛈️ **Thunderstorm** (eastern pines): lightning strikes around you every 2–4 s. A glowing circle gives 1 s of warning, then it hits for 40 (a musket shot); it hurts enemies too (60). A strike next to a tree sets it on fire; fire spreads to neighbours and burns trees down with no wood, and standing in it burns you. Mud slows every machine 40%. 🐻 **Bears** (1–3): 600 HP (the toughest foe, more than a hunter), 35 per swipe and a swipe knocks you back, but they're slow.
  - 🌫️ **Flood & Fog** (southern marsh): the river swells 2 cells wider on each side (trees there go under until it passes), thick fog hides anything not close, and dams heal at half speed. 🐊 **Gators** (3–7) lurk underwater as a pair of eyes and a wake and can't be hit there. When something swims close, one surfaces and grabs it: you take 30 and are held for 2 s; a kit takes 10 and then 6 a second, so it dies in about 6 s unless the gator takes 60 damage and lets go. After a grab the gator rests on the surface for a few seconds, where fighters can hit it (300 HP). Gators ignore machines.
  - 🌬️ **Windstorm** (autumn west): the wind (shown by an arrow) pushes everyone about 80 px/s and shifts direction now and then, every load being carried (workers' loads, the harvester's hopper, the truck's bed) leaks 1% a second, and trees blow over every few seconds (a red ⚠️ shadow shows where; 30 if it lands on you; no wood). 🦝 **Raccoon bandits** (3–6) don't fight: 90 HP, the fastest thing around. They snatch about a third of the truck's load, half of a worker's, or 3% of a dam's stash (up to 600) from the edge of its ring, then run for it. Kill one before it gets away and the wood goes back to your stash with 50% extra.
  - Storm foes don't follow you out of their storm, and they leave when it ends. Wolves and zombie hordes still come that night on top of it.
- 🧟 **Zombies** come in hordes: undead beavers with a lot of HP (220, nearly twice a wolf) but weak bites (6, under half a wolf's) who shamble at well under half your speed and wade slowly through water. Two hordes rise each night, at dusk and at midnight, a short way off-screen, and crumble to dust at dawn. A horde is 6 zombies, plus 1 for every 3 family members, plus 5 for every 4 levels of the equipped armor and weapon (at most 45). They can't enter a dam ring.
- The farther from the dam, the more cliffs you'll find (impassable, go around).
- The world slowly changes look as you travel: snowy north, pine forest east, marshy south, colorful autumn woods west.
- Progress saves in browser cookies and localStorage (the map of felled trees is stored as packed bitmaps, so the forest never grows back). Add `?reset` to the URL to start over; it clears only this version's save.
