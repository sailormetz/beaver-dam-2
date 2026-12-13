# Dam Beaver: kits do everything

A stupid, mindless 2D web game about clearing land. You are a beaver who doesn't lift a paw: you lead a family of kits through an infinite forest, and **the kits do all the work**. They fell the trees, haul the wood to your dams, chip through cliffs and fight off everything that bites. You spend the wood on steadily better tools, and every tenth upgrade is a big jump: teeth to hatchets to chainsaws, cheek pouches to wheelbarrows to log carts.

Play: https://sailormetz.github.io/beaver-dam-2/

This is a rework of the original game, which is still at https://sailormetz.github.io/beaver-dam/. The rework keeps its own save (it never reads or changes the original game's save), so everyone starts a new game.

- Desktop: WASD / arrows to walk, 1–5 to buy Chop / Haul / Rock / Arms / Armor, 6 Grow the Dam, 7 / 8 Bows / Garb, 9 Blast, Q / E / R / T to make a free kit a worker / warrior / archer / demolition beaver, F to change strategy, U (or Esc to close) for the upgrades panel, B for the build menu (C toggles canal digging, V new dam, N nursery). Tap the little ? in the bottom-right corner for help.
- Phone: hold & drag anywhere to steer.
- 📊 **Tallies**: under the tree and family counts, the HUD keeps a running count of ☠️ enemies killed (wolves, zombies, hunters, eagles, storm beasts and wasps, by anyone: fighters or lightning) and 🪦 beavers lost (every kit that dies). They're saved with your game.
- 🗺️ **Map**: the round dam button above the ? (or M) opens a big overhead map: the river, your canals and ponds, every dam with its level, cliffs, and where the forest still stands versus where you've cleared it. Drag to pan, pinch (or scroll) or use −/+ to zoom, 🎯 to jump back to yourself. The game pauses while it's open.

## You only lead

- **Your beaver can't chop or carry.** A new game starts with **2 worker kits**. They work the trees around wherever you stand, so the game is walking your crew to fresh forest, keeping them alive, and choosing what to upgrade.
- Your beaver is the one wearing the **golden crown** 👑, so you can always pick it out of the family.
- **Strategy.** The button at the **bottom centre** of the screen (F on a keyboard) sets how the whole family behaves. Each tap moves to the next of three modes, and the button shows the one you're in:
  - 🌿 **Natural** (green): workers forage in the fan in front of you and fighters fight whatever turns up. This is the normal game.
  - 🛡️ **Defensive** (amber): workers stop chopping, chipping rock and hauling, and pack into a **tight block right behind you** (1 to 6 abreast, rows 26 px apart for kits), following your path so you can thread them past cliffs and out of danger. Fighters still fight. A worker keeps the wood it's carrying and stashes it if you lead it through a dam.
  - 🏃 **Retreat** (red): the same, and the fighters stop fighting too. Everyone comes back to you and holds formation: workers in their tight block behind you, then warriors and archers in their ranks behind.
  - The mode is saved with your game. Wounded beavers still limp home in any mode, and stepping into a dam still sends everyone in to sleep.
- You have 100 HP. Heal at any dam. Faint and you just wake up at the nearest dam.
- Outside the quiet woods (below), wasp nests hang in about 2% of trees. When one is chopped, a swarm comes out for 10s (5 a sting). Fighters swat them.
- There are **four jobs**, set in the 🦫 Family section (or Q / E / R / T): 🪓 **Workers**, two kinds of fighter, 🗡️ **Warriors** and 🏹 **Archers**, and 🧨 **Demolition** beavers, who blast cliffs. A big number shows your **free beavers** of the picked kind (resting at a dam), and a colour bar shows the split. **+ takes a free kit, − frees one.** 🏠 Everyone rests frees every kit at once.
- 🌱 **Growing up.** Four kits can grow into one **teen**, and four teens into one **adult** (🌱 Grow up, in the 🦫 Family section at a dam). It can't be undone. A teen has **3× a kit's health, damage and load**, and an adult 3× a teen's (9× a kit's): chopping, rock chipping, spear jabs and how much wood they carry all scale. They also **act faster**: a teen swings, jabs and shoots at **1.25×** a kit's rate and an adult at **1.5×** (a kit warrior jabs once a second, a teen every 0.8 s, an adult every 0.67 s; archers shoot every 1.5 / 1.2 / 1.0 s; chopping and rock chipping speed up the same way). So four kits into one teen keeps about 94% of their combined output, and sixteen kits into one adult about 84%, and it frees 3 places at the fish each time, so the same dams feed a much stronger family. Free beavers are used first, then workers, then fighters, and the grown one takes the job most of the four had. You can tell them apart at a glance: **kits** are small and light tan, **teens** are a true brown and about 25% bigger, and **adults** are a deep brownish gray and 25% bigger again (bigger than you).
- The 🦫 Family section has three tabs, **Kits / Teens / Adults**. The tab you pick is the kind that + and − (and Q / E) move, so you can put, say, adults on the spears and kits on the axes. Each job row lists how many of each kind it has.
- 🧺 The bar under your HP is the **field load**: all the wood your workers are carrying right now, against how much they can hold.
- 💨 **Everyone moves at one fixed pace.** There is no speed upgrade. You walk at 214 px a second (60% faster in water), and kits and fighters keep a set ratio to that.

## The upgrade tracks

Every track is a long row of small upgrades. **Ten upgrades make a tier**: nine small steps, and the tenth (the green button, 3× the price) unlocks the next tool. Inside a tier each step costs 10% more than the last. (Every upgrade in the game, tracks and dams, costs 25% more than it first did.) Upgrades are bought in the panel at a dam and apply to every kit in that job at once.

**🪓 Workers**

| Track | Per worker | First step of each tier costs 🪵 |
|---|---|---|
| 🪓 **Chop** (50 upgrades) | Teeth 1 damage a swing · Flint hatchet 3 · Iron axe 9 · Crosscut saw 25, 2 trees a swing · Chainsaw 70, 3 trees a swing and a faster swing. +7% a step. Each tier adds a 3% chance that a falling tree knocks the next one over. | 15 · 188 · 1,125 · 3,750 · 10,000 |
| 🧺 **Haul** (50 upgrades) | Cheek pouch 8 wood · Bark basket 28 · Pack frame 90 · Wheelbarrow 280 · Log cart 800. +8% a step. | 19 · 150 · 875 · 3,000 · 8,125 |
| ⛏️ **Rock** (50 upgrades) | Stone pick 0.5 cliff damage a second · Iron pick 0.9 · Sledgehammer 1.6 · Jackhammer 2.8 · Rock drill 5. +7% a step. | 75 · 375 · 1,875 · 6,250 · 17,500 |

**🗡️ Warriors** (tough, fight up close)

| Track | Tiers | First step of each tier costs 🪵 |
|---|---|---|
| 🗡️ **Arms** (30 upgrades) | Wooden spear, Flint spear, Iron pike. A jab does 7, +0.7 an upgrade, +3.5 a tier (34.3 at the top of the pike), once a second. | 75 · 313 · 1,875 |
| 🛡️ **Armor** (50 upgrades) | Fur, Hide vest, Bark plate, Iron scale, Steel plate. Warrior HP is 120, +9 an upgrade, +45 a tier (741 at the top; a wolf bites for 15). | 63 · 250 · 1,000 · 3,750 · 12,500 |

**🏹 Archers** (frail, shoot from range)

| Track | Tiers | First step of each tier costs 🪵 |
|---|---|---|
| 🏹 **Bows** (30 upgrades) | Sling, Short bow, Longbow. A shot does 20, +2 an upgrade, +10 a tier (98 at the top of the longbow), every 1.5 seconds, from up to 230 px away. | 75 · 313 · 1,875 |
| 🧣 **Garb** (50 upgrades) | Leaf cloak, Fur hood, Padded jerkin, Studded leather, Feather mantle. Archer HP is 40, +3 an upgrade, +15 a tier (247 at the top). | 63 · 250 · 1,000 · 3,750 · 12,500 |

The archers' two tracks have the same number of tiers and upgrades as the warriors' two, at the same prices.

**Demolition** (job: demolition beaver)

| Track | Tiers | First step of each tier costs |
|---|---|---|
| 🧨 **Blast** (50 upgrades) | Dynamite stick 20 cliff damage a throw · Twin sticks 36 · Dynamite bundle 65 · Powder keg 115 · Nitro barrel 200. +7% a step. A blast's leftover damage spills into the cliff blocks around it: 1 block out at first, +1 a tier (5 at the top). | 75 · 375 · 1,875 · 6,250 · 17,500 |

Blast costs the same as the workers' Rock track.

There are no machines: an older version had trucks, harvesters, grinders, war machines and an Earth Mover. A save from then keeps its tracks at their top hand tier and gets back the wood it spent on machine tiers and the Earth Mover.

Rough pace with no fights, leading the crew through fresh forest in short walks (measured before prices went up 25%): 2 workers with teeth bring in about 30–50 wood a minute; 6 with flint hatchets up to about 200; 16 with iron axes about 800–1,500; 30 with chainsaws about 7,000–20,000. How you lead matters a lot: the numbers swing by 2–3× with how often you move on.

## Workers

- 🪓 **Chopping: the fan.** Workers follow you in a **fan in front of you**: arcs of spots, ring after ring as the crew grows, each worker chopping the trees around its own spot. Walk and the fan sweeps a swath in the direction you're heading; turn and it swings round. **Stand still** and the fan stays where it is: each worker clears the trees farther out around its spot (up to about 175 px from it, including trees beside you and just behind you), comes back, and then stands and waits for you to lead on. While you walk they only take trees ahead of you, within about 100 px of their spots. They never go far (about 250–300 px from you at most), so you clear land by pointing them at it: walk nonstop with weak tools and they can't keep up with the chopping; pause and they finish what's in reach. Each worker goes for a tree nobody is on first; when there isn't one in reach it joins a tree that's already being chopped, and they stand evenly round the trunk. **The bigger the tree, the more can work on it at once**: 3 on a Sapling or Pine, 4 on a Birch, 5 on an Oak, 6 on a Redwood, 8 on an Ancient (it was 2 on any tree). With 10 kits, a lone Redwood now falls in about 20 s with teeth instead of 59 s. The wood goes into each worker's own load. When it's full they walk the load to the nearest dam themselves, stash it at that dam's bonus, and hurry back. Kits find their way around cliffs. A worker that dies loses what it was carrying.
- 🧺 **Hauling.** A worker with a full load runs it to the nearest dam and runs back to the crew at the same speed, faster than it normally walks, and faster the more grown it is: a **kit at 1.25×** a kit's normal pace, a **teen at 1.75×**, an **adult at 2.25×**. Over a 1,300 px trip a kit takes about 6 s each way, a teen a bit over 4 s, an adult a bit over 3 s. A load never slows a worker down.
- ⛏️ **Chipping rock on foot.** Cliffs have 100 HP a block. Walk up to a cliff and face it: up to **6 workers** line up and chip the block in front of you. With stone picks that's 33 seconds a block for a full crew of 6; with rock drills about 3. The block turns to rubble you can walk, swim and dig canals through, for good. A half-chipped block heals if you reload.

## Demolition beavers

- 🧨 A demolition beaver does one thing: it **throws dynamite at cliff blocks**. It can't chop, carry or fight, and it has a worker's health (45 as a kit).
- With nothing to blast it stands in the ranks behind you, after the archers. When a cliff block is within about **190 px of you** it walks to the open ground beside it and throws from up to **120 px** away, once every **3 seconds**. While you walk it only blasts what's ahead of you; while you stand it blasts all round.
- A cliff block has 100 HP and a stick does **20**, so a single kit with no upgrades clears a block in **5 throws** (about 13 seconds). For comparison, a full crew of 6 workers with stone picks takes 33 seconds a block, so one demolition kit is worth about 13 workers at rock, but it brings in no wood.
- It grows up like the others: a teen does 3× the damage and throws every 2.4 s (a block in 2 throws), an adult 9× every 2 s (a block a throw, with 80 left over).
- **Leftover damage spills**: whatever a blast has left after its block is gone goes into the cliff blocks around it, nearest first. An adult with a Nitro barrel can open about 14 blocks with one throw.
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

- **Grow your family.** Four female beavers wait out in the woods at any time, **around you**: each is about 9 to 18 cells away when she appears (the far limit grows a little over half a cell with every litter, up to about 28), and each new one goes on whichever side of you has the fewest, so they're spread north, south, east and west instead of bunched together. Walk more than about 5 cells past that limit from one (23 cells at first) and she turns up nearer, on an emptier side, so they keep up with you as you explore. None ever appears or vanishes on screen, and one that is following you or nesting is never moved. Faint pink arrows point to the ones off screen, and the nearest has a distance label. Touch one and she follows you; you can lead **up to 3 at once** in a line behind you. Inside any dam ring each takes her own nest; they're pregnant at the same time for **45 seconds**, and **each has one kit**, so bringing 3 home gives you 3 kits together. Then they wander off, and new females keep appearing.
- Kits need fish: you start with room for 2 kits, and every dam level at any dam adds room for 6 more (like houses in Age of Empires). Each nesting female needs fish for her own kit; if there isn't enough, the ones at the back of the line wait until you grow a dam.
- **Kits can die for good.** A kit hurt to half HP limps home to heal (and goes back to work once healed), but wolves and eagles can still catch it on the way; at 0 HP it dies, leaving a 🪦. Worker kits have 45 HP; warrior kits start at 120 and Armor raises it; archer kits start at 40 and Garb raises it. Teens have 3× that and adults 9×.
- 💤 **Home is nap time.** Walk into any dam's ring and the whole working family comes in after you and dozes there (workers stash what they're carrying on the way in, fighters break off and come too). Walk out and they go straight back to work. There are no buttons for it. You count as inside until you're 16 px past the ring, so they don't flip back and forth while you stand on the edge.
- The upgrades panel only opens inside a dam's safe ring: tap the 🛠️ UPGRADES button under any dam (or press U). It fills the screen, split into sections you can fold open or shut (🦫 Family, 🪓 Workers, 🗡️ Warriors, 🏹 Archers, 🏗️ This Dam); the game remembers which are open, and a green badge on each header counts what you can afford there. Close it with the ✕ at the top or the big Close bar at the bottom, or walk out of the ring.
- **Build menu** (🔨 bottom left): dig canals off the river (2 cells wide, 50 wood per step; switch digging ON and every cell you walk onto from the water becomes canal, until you switch it off or run out of wood; you can collapse the menu to see better and keep digging, and the Build button glows blue while it's on) and drop **new dams** on your canals (2,000 wood, ×1.8 for each one after; at least 12 cells from any other dam). Every dam works exactly like the home dam: it starts at Lv1, has its own Grow the Dam upgrade (buy it while standing in that dam's ring), grows its own pond and safe zone, takes wood at its own multiplier, heals you and your kits, and has SLEEP / WORK buttons. Every dam level anywhere adds fish for 6 more kits, the female nests at whichever dam you lead her to, and resting kits go home to the nearest dam. **A dam's circle is its pond and its safe zone at once**: the round pond you see is exactly the safe ring. It starts about 2.7 cells across in radius and grows only 10% of that per level (Lv10 is twice the size).
- 🛖 **Nursery** (Build menu, N): a beaver lodge built in a dam's pond where you're standing (not on the dam itself or its buttons). Each one raises a kit on its own every **5 minutes (1⅔ day/night cycles)**, as long as there's fish for it; a timer ring above it counts down. A dam holds **2 nurseries per level** (none at Lv0). They're pricey: 🪵5,000 for the first, ×1.35 for each one after. For comparison, a female brings 1 kit in 45 seconds but you have to find her and lead her home.
- Water is a beaver highway: you and your family swim 60% faster in the river and canals. Wolves slow down in water.

## What's out there

- 🌳 **The quiet woods.** Everything within about **40 cells of the home dam** (a bit over two phone screens up or down, about five sideways) is a safe place to learn and build. Nothing marks it on screen or on the map, but **no enemy ever spawns there**: no wasp nests in its trees, no eagles, no hunter camps, and while you're inside it no wolf pack, zombie horde or storm beast appears. Step outside at night and that night's wolves and zombies come then. Anything you pick up outside can still follow you back in, and storm weather (not its beasts) still reaches the outer part. The trees in here go up to Birch; the bigger ones are farther out.
- A day is **2 minutes** and a night **1 minute**. At night a pack of wolves (3, plus one per 6 family members; 120 HP, 15 a bite) hunts you and your family. A dam's ring is always a safe zone: no wolves, no wasps, no damage.
- 🦅 **Eagles** are out day and night. Each one circles its own territory (more of them the farther you go; none within about 46 cells of the home dam, and dams scare them off). Get too close and it screeches, hovers over you and dive-bombs for 25 damage, lands on its prey for a moment, then climbs and dives again until you leave its territory or reach a safe zone. 260 HP: fighters guard whoever it's hunting and can only spear it when it swoops low. A killed eagle's territory stays empty for 4 minutes.
- 🎯 **Hunters** are the toughest foes: humans with muskets, 2 to a camp (a tent and a campfire in a clearing), only far from home (about 50+ cells out, more of them farther away). They sit and stroll around their fire, sweeping a **vision cone** you can see on the ground (yellow = calm, orange = searching, red = after someone; shorter at night). Cliffs block their view, and anything right next to them gets heard. When one spots a beaver the whole camp aims: a red **danger lane** narrows from the musket onto its target while a reticle ring closes in (about 1.3s; 0.8s up close). Then the lane **locks**: it stops following, shrinks to the real hit width, flashes, and you get a "⚠️ DODGE!". You have 0.5s to step out of the lane sideways before the shot. Each shot does 40 (a worker dies in 2, you in 3), then a 2.6s reload while they chase. Lose them and they search where they last saw you, then go back to camp. 420 HP; up close they aim faster and club anything within reach (18). Fighters fight hunters that are after someone or close by. Kill both hunters and the camp burns down for good; about 5 minutes later hunters set up a brand-new camp somewhere else, in an empty patch of forest off-screen.
- 🌩️ **Storms** roll in at dawn on every 7th day (the night before, you get a warning) and last **60 seconds**. They're **regional**: the storm hits the biome you're standing in at dawn (by direction from home) and only that biome, strongest deep inside it. Home's core (about 10 cells) and the other three directions stay calm, so walking out of the biome gets you out of the storm. A badge under your HP shows the storm and time left (red while you're in it), and the 🗺️ map tints its region.
  - ❄️ **Blizzard** (snowy north): everyone moves 25% slower on land, rivers, canals and ponds freeze (no swimming speed bonus, wolves cross the ice at full speed), and a white haze shrinks what you can see. 🦡 **Wolverines** roam in packs of 3–6: 180 HP (1.5× a wolf), only 8 per bite but they bite every half second, and they're faster than you in snow.
  - ⛈️ **Thunderstorm** (eastern pines): lightning strikes around you every 2–4 s. A glowing circle gives 1 s of warning, then it hits for 40 (a musket shot); it hurts enemies too (60). A strike next to a tree sets it on fire; fire spreads to neighbours and burns trees down with no wood, and standing in it burns you. 🐻 **Bears** (1–3): 600 HP (the toughest foe, more than a hunter), 35 per swipe and a swipe knocks you back, but they're slow.
  - 🌫️ **Flood & Fog** (southern marsh): the river swells 2 cells wider on each side (trees there go under until it passes), thick fog hides anything not close, and dams heal at half speed. 🐊 **Gators** (3–7) lurk underwater as a pair of eyes and a wake and can't be hit there. When something swims close, one surfaces and grabs it: you take 30 and are held for 2 s; a kit takes 10 and then 6 a second, so it dies in about 6 s unless the gator takes 60 damage and lets go. After a grab the gator rests on the surface for a few seconds, where fighters can hit it (300 HP).
  - 🌬️ **Windstorm** (autumn west): the wind (shown by an arrow) pushes everyone about 80 px/s and shifts direction now and then, every worker's load leaks 1% a second, and trees blow over every few seconds (a red ⚠️ shadow shows where; 30 if it lands on you; no wood). 🦝 **Raccoon bandits** (3–6) don't fight: 90 HP, the fastest thing around. They snatch half of a worker's load or 3% of a dam's stash (up to 600) from the edge of its ring, then run for it. Kill one before it gets away and the wood goes back to your stash with 50% extra.
  - Storm foes don't follow you out of their storm, and they leave when it ends. A storm starts at dawn and is over well before nightfall, so it never overlaps the night's wolves and zombies.
- 🧟 **Zombies** come in hordes: undead beavers with a lot of HP (220, nearly twice a wolf) but weak bites (6, under half a wolf's) who shamble at well under half your speed and wade slowly through water. Two hordes rise each night, at dusk and at midnight (30 seconds later), a short way off-screen, and crumble to dust at dawn. A horde is 6 zombies, plus 1 for every 3 family members (at most 45). They can't enter a dam ring.
- The farther from the dam, the more cliffs you'll find (impassable, go around).
- The world slowly changes look as you travel: snowy north, pine forest east, marshy south, colorful autumn woods west.
- Progress saves in browser cookies and localStorage (the map of felled trees is stored as packed bitmaps, so the forest never grows back). Add `?reset` to the URL to start over; it clears only this version's save.
