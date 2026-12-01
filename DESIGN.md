# imok 1v1 – Design memory

**Read this before any design change.** It is the single record of what the owner has decided the game should look and play like, so new chats don't drift from it or bring back things he's removed.

- **Part 1 – Current design rules**: the decisions in force today, by area. Where a later decision replaced an earlier one, only the latest is kept.
- **Part 2 – Never add back**: things that were removed on purpose.
- **Part 3 – Daily log**: what changed in the design each day, newest first, built from the commit history.

How to use it:
1. Before designing or changing anything, read Parts 1 and 2 for the area you're touching.
2. If a request contradicts a rule here, follow the new request (the owner's latest word wins), then update the rule here in the same push so it doesn't drift back.
3. README.md describes how things work in detail; this file records *what was decided and why it must stay that way*. If they disagree, ask the owner.

Updating: a scheduled task adds the day's entry to Part 3 (and adjusts Parts 1–2) at the end of each day, from that day's commits. Chats that make a design decision can also update it in the same commit. Pushing only this file does not redeploy the game.

Last updated: 2026-12-01

---

## Part 1 – Current design rules

### General look and feel
- What you can see is what stops a shot: no invisible blockers. Stairs walk as solid blocks, but bullets, throws and sight only meet the visible treads.
- Premium, realistic, not cartoony or toy-like. No confetti, no over-the-top sparks, no coloured particle squares/blocks on anything (hits, punches, respawns, double jumps, breaks). Shots hitting walls, floors, rock or terrain give only a faint soft puff of pale dust, never flying blocks (1 Dec); props keep their own chips.
- Nothing trails behind a runner in normal movement. A speed boost (shop Speed or the Neon Runners shoes) shows only as small, soft white smoke at the back of the heels while you're boosted, on the ground and running fast; nothing when standing still, in the air or once the boost has run out; never coloured, never blocks (1 Dec). Same for bots and other players, on every map.
- Picking up any collectable (Neon Runners, armour plate, the Swarm, anything from the shop) gives a small burst of tiny four-point stars coloured by what you picked up (cyan shoes, blue armour, gold Gold Grenade, orange Swarm and Speed, red-orange Flamethrower), a few of them white, gone in under a second; never blocks (1 Dec: "tiny stars instead of the annoying blocks... for any collectables, coloured based on what you pick up"). This is the one place coloured particles are wanted; a new collectable gets the same stars in its own colour.
- Breakables are everywhere: all upright glass (windows, glass walls, railings) breaks with one bullet, punch or blade hit and shatters into lots of tiny shards that fall and lie on the surface. All glass, floor and roof glass included (Railed roofs), breaks with a single shot, punch, bat swing or any hit (1 Dec; it used to be tougher). Jumping or falling onto any glass smashes it and you drop straight through (1 Dec), roof glass included; walking onto it at the same level doesn't break it. Bots too. Broken glass repairs itself a minute later on every map (1 Dec), growing back in place (it waits if someone is standing where it goes); everything else broken still comes back between rounds. Glass is thin (3 cm), very see-through, no tint, no outline.
- Explosive barrels go off from a single hit; explosive drums come in five colours (red, blue, green, yellow, white) on every map (26 Nov); cars blow up on the 3rd shot; shooting a mine sets it off for real. Every weapon (melee and crossbow included) breaks glass, barrels, mines and props. Throwables smash any glass they hit and carry straight on through it (no bounce, no blast). A thrown grenade sets off every barrel and mine inside its whole blast.
- Damaged buildings never show black zig-zag crack lines and never smoke.
- Stairs on every map: clear to go up and down, nothing near the top or bottom, small low guardrails, room at the foot.
- Climbing aids are white ladders (no stacked crates/boxes as hop-ups). Exceptions: Lagoon uses creative hop-ups, no ladders; Railed uses fast vertical zip lines, no ladders (30 Nov); Rooftop Run uses zip lines only, no ladders, stairs or walkways (1 Dec).
- A downed, crawling player must never visibly pass through solid blocks; thrown bodies never pass through solid objects.
- Show new maps (4 preview images), new characters and major visual changes to the owner before publishing.

### Maps
- Map size: every map is **70 × 50 m** (26 Nov 2026; there used to be three sizes, 120 × 90, 70 × 50 and 40 × 30). Each map's size shows with its picture. (A new map may be bigger only when the owner asks for it.)
- Every map is available in every mode. Arena is always the last map. Street Life is selected when the game opens.
- One shop per map, near the middle (except Arena: against the middle of one end wall, 24 Nov).
- Spawns: on land (never in the sea), different each round, never the same spot twice in a row; in 1v1 nobody starts facing their opponent; nobody starts or respawns in plain sight of another player when the map has any hidden spot (25 Nov).
- Stairs on Street Life, Railed and Lagoon are open underneath (each step its own slab): you can walk under them wherever there's headroom.
- Menu map pictures are HQ renders that always match the real map (bump the map's MAP_LOOK number in index.html whenever its layout or look changes, so the old picture is never shown after a publish); map names in cinematic type; the map name shows as the match loads, before the countdown.
- New maps need creative navigation, platforms and height, not flat layouts.
- **Street Life** (Big, 70 × 50 m, downsized 24 Nov): only the 2 big buildings, turned sideways (fronts along the street) and bigger: the ARCADE (was the hospital; no hospital things; black roof (no star on the ridge), the home's black for its outside frames, loud dark colours inside: plain electric-blue middle wall (no pattern), purple, teal, magenta, a plain purple tiled ceiling, white stairs (steel nosings with grip strips, warm LED under each step, a white side panel with a pink light line), no stars anywhere, detailed machines (black cabinets with side art, lit name marquees, bezels, control panels, coin doors; glass-case claw machines with plush toys; pinball on legs; framed posters), plain dark tiled floors (graphite downstairs, plum upstairs and on the terrace) with floor lights (colour-drifting LED strips and pulsing uplights in soft pools; 1 Dec); game machines round the walls on both floors; quiet trap music inside only, no machine sounds); a two-way, very fast zipline from the top of one roof to the top of the other, over the road (small deck on each ridge; 2.8 m square pads, doubled 26 Nov; stand on the pad for 0.5 s to ride (was 1 s; 30 Nov)) and the home (black frame and roof, yellow board cladding on every wall; homely moveable/destructible furniture), either side of the road; each has 2 floors only (glass ground floor, then the loft room + open terrace straight on top); white picket fence; Tripo trees outside the fence only; two box trucks only, parked and static (never drive), in two styles: SCOOPS pink ice-cream truck and GAME TRUCK black neon retro-gaming truck; white Victorian lantern street lights with smashable bulbs; no rooftop boxes/brown walls; small buildings' rooftop walls have glass middles.
- **Railed**: small and bare-bones: one live line with the Tripo train out of a lit tunnel (blinking front lights), two sheds at the two far ends of a yard that is long across the line (with room to walk round behind each, 4-6 m from the fence), a steel balcony on the front of each shed (4.6 m and 5 m), neither with steps (engine shed 30 Nov, goods shed 1 Dec): you drop onto them from the roof; big ~4.4 m glass panes in the shed fronts (one break gets you through) (70 × 50 m, turned round 25 Nov: the train crosses the short middle), loading dock by the line; the footbridge a plain grey walkover (4 m wide, 7.6 m up) with a straight flight of wide, gentle steps down from each end along the fence side, no zip lines and no yellow (1 Dec); one stacked perch (25 Nov; a walk-through container with a covered nest on top: blue with a green nest) in the north-east corner, a plain green container in the south-east (the red-and-yellow perch in the south-west removed, 1 Dec); behind the goods shed the yellow container stacked on a long grey one, a way up to the shed roof: ground to grey (2.6 m), grey to yellow (5.2 m), then a double jump over the north parapet onto a solid strip along the north end of the roof (the glass is the middle stretch, so you don't smash through) (1 Dec); no ladders (30 Nov): fast vertical zip lines like the Valley's lift ziplines (pad at the foot, steel post and jib on top; stand on the pad 0.5 s, shoot straight up, cross in over the parapet, drop onto the top pad; up only (30 Nov: every vertical zip goes up only, its top pad is just a landing); bots ride them up) up the goods shed's west wall, the engine shed's east wall and the perch; no swung container door leaves (people got stuck on them). Half-glass roofs you can fall through; the train runs at 22 m/s (doubled 24 Nov, so there's a real chance of getting hit); nothing hangs in mid-air (no strip light in the goods shed's roof hatch); chain-link + barbed wire fence; trees well outside the fence; illuminated signs. Goods Shed: one straight stair to the top, high tool shelves, glass front. Engine Shed: train waiting room (benches, departure boards, newspaper), glass front. Train head-on = blown to pieces.
- **Beach Please** (Big, 70 × 50 m, downsized 24 Nov): simple, modern, expensive. No grey blocks, logs, boats, picnic benches or boxes. Big classy Tiki Bar (glass, smashable bottles, roof reachable by ladder, shop inside in a corner); small hut at each end; colourful lookout stairs; no walkway or jetties (the sand runs straight into the sea); halved deck chairs/parasols along the shore; waves; two red-and-white striped 1.8 m barriers in the shallows as cover for fighting in the water (25 Nov). Single-shot glass panels along the top (ridge) of the Tiki Bar roof, with a gap in the middle (26 Nov). Three see-through glass strips run down each thatch slope (eave to ridge) so you can see people under the roof from up top; you can still stand on them (26 Nov).
- **Arena**: floodlit night stadium with crowd; 4 evenly spaced pillars of the same size, one in the middle of each quarter of the floor (cut from 6, 24 Nov); wide double-height ramps on 2 sides; no red/blue on floor or pillars; floor and walkway decks in 5 m slabs (24 Nov, were 2 m tiles); trapdoors (24 Nov): any floor or walkway slab (never the ramps or the middle cross) can flash amber 3 times over 3 s and drop open (red square outline round the open hole, the only red allowed on the floor; the hole is real: the slab is removed, two door leaves hang down and a concrete shaft fades to black, never a flat black square), and whoever is on it falls and is out; no marked hazard panels, so nobody can tell where the next one will be; breakable glass along walkways; shootable lamps/poles; 2 straight-edged portals in the pillars; the shop stands against the middle of the south end wall (not on the ramp in the middle).
- **Rooftop Run** (1 Dec; replaced the Sky High pool terrace, which the owner found boring and avoided: one flat level, the same at both ends, nothing to climb): a city block of nine rooftops at dusk with neon, 3 m gaps between them; heights 4.5 m (middle roof with the shop, two warehouses), 8.5 m (two offices, two side roofs), 12 m (two towers); point-symmetric. Ways round: six zips only, no stairs and no walkways between the roofs (1 Dec: more fun jumping and zipping; then 'way too many zips'): a lift (up only) from each warehouse to its office roof and from the middle roof up each tower, and a long zip across the block from each tower (either way); players jump any gap level or down. Glass bannisters (1.1 m, one hit smashes a pane) along part of a few higher roof edges (1 Dec). Light floors, each roof its own texture, trim and LED colour, with an LED strip inside the trim and corner uplights (1 Dec; never the old dark grey roofs). An IMOK billboard with a 2.2 m catwalk on each office roof, stairwell huts, air-con, skylights that smash, explosive drums, neon signs. 1.1 m parapet round the outside. Falling into a gap or off the outside = Man Down (in a gap the camera looks straight down it). Bots use the zips and gap jumps (only with a metre of roof either side, taking off at the edge, straight across), never drift off an edge, and play reckless half as often as elsewhere. No helipad, no chopper (never add them back).
- **Lagoon** (Big, 70 × 50 m): one big rectangular deck over the lagoon, no water in the middle; the main deck is pale bleached driftwood, the stairs, high boardwalks and bridges warm brown wood (25 Nov: it was all brown and looked too brown) (rebuilt 24 Nov: the two-pavilion version felt small and tricky). High level at 4.6 m: a 5 m wide boardwalk along each short end, two 4 m wide straight flights of stairs up to each (low guardrails), and a 4 m wide high bridge (widened 25 Nov from 4 / 3 / 3 m) from each boardwalk onto the walkable thatch canopy in the middle; all high-level railings and stair guardrails are polished shiny silver (classy promenade look). 1 tiki bar per long side with drum + barrel hop-ups to its roof; no ladders on Lagoon. Rope rails round the outer edge snap; lights and torches, Tripo boats; rogue waves. You can walk under the high end of every staircase (open steps). Boats and the seaplane always stay out on the water, never on the deck. (26 Nov) The shop stands against the back wall of the north tiki bar; the middle canopy stands on one central bamboo trunk; no tiki totems and no stilts under the high bridges, so the middle is clear to run round.
- **The House**: rooms with distinct colours/textures, brick outside, straight wide stairs, destructible furniture, shop against a wall. Open flow for speed (24 Nov): 4.4 m doorways, no inside glass partitions or hop walls (open archways instead), nothing standing in or beside any opening, straight runs through several rooms. (26 Nov) The house (30 × 48 m, no longer squeezed) stands in a garden out to a white picket fence at 50 × 70 m, with a door out in each long side, hedges and trees for cover. (1 Dec) Big windows out of every room, easy to jump in and out of: 2.7 to 3.6 m wide, a 0.55 m sill you can step over once the glass is shot out, 3.3 m tall; nothing stands in front of or behind a window inside or out (no furniture, crates or drums).

### Modes
- Duels (1v1, 2v2, Free for all), Rumble. 1v1 and 2v2 always use your own loadout (the Simple rules were removed on 24 Nov).
- Free for all: 4, 6 or 8 players (no 2: that's just a 1v1, 26 Nov); timed 2/4/6 min (25 Nov), most kills wins; leaderboard shows top 3; bot falls off get no Man Down cinematic.
- Rumble: bats only, no armour; Speed Shoes pickup appears 10 s into each round.
- Free for all: straight kills, no downed state (1v1/2v2 keep downs and revives).
- Every gun is allowed on every map (no small-map weapon limits). The Reaper, Titan .50 and Phantom snipers stay in the code but aren't offered anywhere until the owner picks which, if any, to bring in.
- Collection is not part of this game: it was taken out on 24 Nov 2026 to be rebuilt as its own project in a separate folder and GitHub repo. Its last version here is tagged `collection-v1` (rules then: The Mansion, 8 players, start with fists, find SMGs/pistols/bats, 10 stars to win, cash in at the shop, going down costs 2 stars, dying loses all, 8+ stars outlined through walls and marked on minimaps). Don't add it back to imok 1v1.
- Planned: Basic 1v1 (guns only, no shop/lethals, same fixed loadout both sides); online play is peer-to-peer (host + 1 friend, rest bots).

### Weapons
- Style: realistic, detailed, premium finish with shine, trims and glow, never toy-like. Weapon previews/pictures always match the latest models.
- One gun and the bat (24 Nov): you carry a single gun, picked from one list of 11, plus the bat. There is no secondary slot. The list, in order: M4 (all-round rifle), AKM (long-range rifle), Crossbow, SPAS-12, MP5 (all-round SMG), Vector (point-blank SMG), UMP (longer-range SMG), Dual Pistols, Rocket Launcher, HDR (long-range sniper), Vanguard (semi-auto marksman sniper, replaced the Kar98). The Swarm (2 shots, each a burst of 4 micro-missiles) is bought from the shop since 27 Nov (no longer lying on the map), and the shop Flamethrower is still sold. A shop gun takes the bat's slot, never your own gun's (30 Nov): you keep your gun on 1 and the shop gun is on 2 until it's out of ammo, then the bat is back on 2 and you're holding your gun. One shop gun at a time.
- M4 is first in the gun list; snipers sit at the end; Random is the default for gun and lethal and sits at the end of each row, jiggling slightly. On phones there is no Random anywhere (map, character, gun, lethal; 26 Nov): any Random pick becomes a real one, and phone gun/lethal tiles are all picture (no names or tags), four across.
- Loadout is one page, no tabs: the showcase (whatever you last picked, big, with its stats) on the left; the gun grid on the right, then a clear empty row's worth of space, then the lethals.
- The game is hard, fast and simple, not a realistic sim (24 Nov): every gun aims down sights as fast as the quickest SMG (0.07 s, snipers included); there's no reload button, a gun reloads only once its mag is empty (bots too, no topping up), and no gun takes longer than 1.5 s to reload; hip fire is half as wide as it was on the ARs and SMGs; weapon swaps are instant; no stamina (double jump is free).
- Controls are kept few: E throws a shop grenade if you have one, otherwise uses your lethal (no separate T key); the phone's single Item button does the same and shows the picture and count of whatever it will use next (Gold Grenade, grenade, mine, stun, molotov) (26 Nov); no wall building and no Sentry.
- The barbed-wire bat is always the 2nd slot (except while a shop gun is in it, see above): 1 = gun, 2 = bat (3 also works), and the wheel or the phone Swap button flips between them. You're 40% faster with the bat out (not in Rumble) and it swings twice as quick (every 0.275 s); ADS with the bat does nothing; it downs in 3 hits (34 a hit, Rumble too). No fists anywhere.
- Bat colours: every spawn you get one of six bats at random, same shape: classic white and red, Gold, Toxic (neon green and purple), Candy (pink, yellow, cyan), Galaxy (starry purple) and Lava (black with glowing cracks). The Gold Bat is the lucky one and must look it: bright polished gold with glitter flecks, a warm glow, little stars twinkling all over it, a gold swing arc with glitter and a shower of gold on every hit; its name glows gold on the HUD. 50 a hit, downs in 2. Your bat's colour shows on the HUD.
- No overpowered outliers; headshots do extra damage on all guns. ARs/SMGs: faster fire, lighter hits, bigger mags. AKM is the long-range AR. ARs fire faster with lighter hits (26 Nov: they felt sluggish): AKM 22 damage every 0.1 s, M4 20 every 0.085 s. Each gun wins its own range (30 Nov, the M4 was beating everything): SMGs win inside about 10 m (MP5 20 a hit, Vector 17, spread while firing 0.45; Dual Pistols 0.5), the M4 is the all-rounder with full damage to 25 m (falling to 45% by 70 m), the AKM owns long range (full damage to 55 m). Shotguns only one-shot at point blank, otherwise max 75%.
- Sights (24 Nov): two designs only. ARs (AKM, M4) use the twin steel-blade sight; SMGs (MP5, Vector, UMP) and the Dual Pistols use the round ring sight. SMG dots are blue; AR and pistol dots red. No other red dots/holos on those guns. Small aiming dots, no glow ring round red dots; shiny triggers and mirror scopes.
- No aim button (24 Nov): holding Fire aims down sights while shooting (left click or touch Fire); snipers, the Rocket Launcher, the Swarm and the SPAS-12 (26 Nov) hold Fire to aim and fire on release. Right click is the throwable (26 Nov): hold to aim it, let go to throw, same as G; while a hold-to-aim gun is held aimed, right click cancels the aim instead. No touch Aim button, no right-click aim, no "Aim when firing" setting.
- Sniper scopes zoom in hard (24 Nov): HDR 12° field of view, Vanguard 27° (about 1.6x closer than before); look speed through a scope scales with the zoom. Letting go of Fire always drops the scope; nothing can leave you stuck aiming.
- Weapon previews (cards and showcase) are drawn live from the real gun models under one shared studio, so any gun change shows identically in both.
- Default gun finishes: HDR "Op Art" (zebra chassis, white barrel, red parts), AKM "Graffiti" (spray tags, splattered white furniture, no gold trim), Crossbow "Apex" (gloss black skeleton stock, silver limbs, neon-orange accents), Dual Pistols "Cosmic" (nebula slides, crystal grips, planet ring) (all picked 25 Nov); Vanguard shiny mirror chrome with a satin silver front grip (the M4 is the gold gun); Vector black.
- Rocket Launcher is "Hellfire" (the owner picked it, 24 Nov): black chrome tube with glowing molten cracks, bone rings and spikes, a demon skull round the muzzle (burning eyes, fangs, fire in its throat) with black-and-red ram horns; its rockets match (cracked body, bone fins, red-hot nose).
- Lethals are "Neon Arcade" (the owner picked it, 24 Nov): gloss black bodies with glowing neon in each lethal's colour (Grenade lime, Mine red with a glowing hex top, Stun cyan with a lightning bolt). The Gold Grenade still turns fully gold. The Molotov is "Hellfire" instead (the owner picked it, 25 Nov): black-chrome bottle with glowing molten cracks, skull stopper with burning eyes, black-and-red horns, chain and burning wick.
- Weapon skins (the owner picked them, 25 Nov): every gun keeps its default finish plus 3 wild, high-contrast skins (4 options at most including Default; MP5 Royal Amethyst and Vector Black Gold Circuit are upgrades of their own colours). Synthwave, Oil Slick and Sky Pulse were removed on 26 Nov; M4 Lime Rush was replaced by Cosmic on 27 Nov; on 1 Dec the owner replaced the ones he called rubbish (see the log). A skin can colour the sight and the pistol grip on their own (`sight`, `grip`), and `vivid` keeps a neon colour from going dull under the lighting. A skin never touches the red-dot reticle: it keeps its own colour (red, blue on the SMGs) and still fades in as you aim. Picked in a row of tiles above the weapon preview on the Loadout screen (Default first, the selected one outlined pink); saved per gun (a saved skin that has since been removed shows as Default); shows in the preview, first person, on your character and to other players; bots often use a random skin. Skins per gun: M4 Midnight Deco/Neon Strike/Damascus; AKM Arctic White/Hazard/Clash; Crossbow Viper/Koi/Blood Diamond; SPAS-12 Inferno/Biohazard/Op Art; MP5 Tiger/Liquid Chrome/Royal Amethyst; Vector Slime/Blood Diamond/Black Gold Circuit; UMP Tie-Dye/Rainbow Drip/Watermelon; Dual Pistols Blood Diamond/Voltage/Peacock; Rocket Launcher Glacier/Acid Camo/Pop Art; HDR Acid Camo/Royal Dragon/Carbon Lime; Vanguard Blood Diamond/Riptide/Inferno. Gun cards in the grid keep the default look. Hovering a skin tile (mouse) shows it in the preview without picking it. The skin row keeps the same height for every gun and lethal (hidden space for lethals/Random) so the preview never jumps.
- Molotov (replaced the Cluster Grenade, 25 Nov): 2 per round; smashes on whatever it hits first (no bounce, no fuse) into a pool of fire about 3.5 m across that burns for 5 s; anyone in it (the thrower too) takes about 20 a second and keeps burning 1 s after stepping out; it sets off barrels and mines; it fizzles in water; it smashes through glass like the other throwables.
- Your crosshair style, colour and size apply to every gun when not scoped, snipers and the Rocket Launcher included (26 Nov).
- Throwables land where the crosshair points, all the same speed; aim trail ends in a small solid dot with a dark outline. Grenade is the first lethal. Stun lasts 1 s. No Flash Bang. Mines always sit on a surface; mines you laid before dying vanish 3 s after you respawn (ones laid after respawning stay).
- Shop: vending machine with a glowing SHOP sign, lucky-dip (stand at it, bing, random pickup); Gold Grenade first; no Health/Stamina; shop reach 3.6 m. Shop items (27 Nov): Gold Grenade, Armour (fills you to full, 100), Swarm, Flamethrower, Speed (+50% for 30 s, sold in every mode that has a shop); no Grenades 3-pack. Pickups (armour plates, speed shoes) grab from 1.75 m and mines go off from 2.2 m (26 Nov: made easier). Gold Grenade: double damage, an explosion twice the size of a normal one, and a slight shake of your screen wherever you are. Flamethrower: 16 m wide jet, 6 a tick (downs someone up close in about a second), 3 s of fuel, harder burn.

### Sound
- Top quality, never cheesy or harsh; preview new sounds before publishing. Sources: CC0 Freesound/Pixabay/Kenney etc. (ElevenLabs is unreliable).
- Volume: Sound (master), SFX, Weapons, Music; Weapons controls only weapon sounds.
- Near-miss puff only on extremely close misses. Round start = gong. Menu sounds are the arcade set from Bomber Fan (28 Nov; was the subtle Kenney Interface pack): cursor tick (also on hover), confirm, back, coin-arpeggio start, lock-in stab and the VS slam.
- Man Down has its own sound: a rush of wind with a falling whistle and low rumble (the owner picked A, 25 Nov).
- When you get killed: body-fall sound (not the kill sound) and the 'Tunnel' darkening (the owner picked E, 25 Nov): since 26 Nov much darker, covering most of the screen (only a small dim window in the middle), held 2.2 s.
- Music: dark, bass-led trap on menus/between rounds/end of game. The menu song rotates between 3 tracks (Dark Trap, Dark Trap 2, Dark - Dark Beat), a different one each time the game opens.

### Characters
- Current roster (10): Wednesday, Lil Pink, then North West, Johnny Rotten, Emo Bunny, Glitch, Kitty, Puffa, Raven, Toxic (added 24 Nov from the owner's picked concepts, Puffa with black hair; Glitch's trim is neon orange, not cyan; Raven keeps black hair). Shadow is dev-only (Test Arena) for now. New characters share Lil Pink's and Wednesday's look and movement: Tripo image-to-3D models on the same six-part rig.
- Movement (24 Nov): everyone, players and bots, runs about 9.5 m/s with a gun out (25% slower than before); the bat adds 40%. Strafing (side-stepping) is 82% of running speed (26 Nov).
- Strafing (the owner, 24-25 Nov): small, quick side steps, never a wide stance or a crossover. The hips turn only a little (up to about 20°) towards where you're going, with the upper body twisting back to keep the aim. Side steps are shorter, quicker and lower, and a planted foot only trails a short way behind the hip before it slides along. The feet never cross. Shoes stay level and on top of the floor: the bottom of each shin bends at the ankle, and a stretched leg lifts its foot, so shoes never dip through the floor.
- All roughly the same height, same speed, no abilities; differ only in look. Pickers show no speed/health.
- Characters visibly hold their real gun; crouch is a ready-to-fire kneel.
- Held gun size (28 Nov: guns looked way too big): every gun a character holds is drawn at 75% of its old size (picked from 100/85/75/65%). Your own first-person gun is unchanged.
- Gun carry (27 Nov: the AKM was held "all over the place"): rifles, SMGs, shotguns, snipers and the crossbow sit in front of the chest with the stock tucked into the body, like a stock in the shoulder; a stock must never come out of the back (26 Nov, Johnny Rotten's M4). To hide it the gun only ever eases forward, never sideways, and only the torso and head count (not the swinging legs), so it stays steady while you walk, run or strafe. Shoulder launchers ride on the shoulder and only ease outward.
- Downed: faint dark-red smoke. Revive: no effect. Respawn: no burst.

### Finishers
- Removed completely (24 Nov): no finishing moves. A downed player is eliminated by being shot out or bleeding out; bots shoot downed players instead of walking up to them.

### Bots
- Levels Easy, Normal, Hard (Easy is much gentler, no revenge); Easy is the default (26 Nov). 10 hidden random play styles. Bot teammates no better than enemies.
- A bot you kill hunts you until its next kill but doesn't ignore others; slight pull towards whoever's winning. Bots shoot through glass, can fall off things, go for nearby explosives, and shoot away breakable cover (crates, furniture, bushes, loungers, tool boards) that someone has just ducked behind.
- Bots can get everywhere a player can on every map: ladders, stairs, portals, launch pads, the zipline, ledges and container tops (single and double jumps), hopping counters and low walls, jumping in and out of windows (The House, 1 Dec: a bot whose route goes through a window shoots the glass out on the way, or with the bat knocks the whole window out at the sill, then jumps through; a bot going through any window opening always jumps it), and long routes (a roof reached only by a ladder on the far side of the house). Spots no player can reach (pillar tops, backdrop rocks, wall tops) are left out. Any new map element must keep this true.

### Menus and HUD
- Front end is a 90s arcade at today's quality (28 Nov: "so much more fun", copied from Bomber Fan): an animated backdrop behind every menu screen (turning light burst, moving stripes, scrolling neon grid floor) tinted pink, with nothing laid over the top (no scanlines or vignette glaze since 1 Dec: the owner wants the menu sharp, clear and easy to read), or the fighter's own colour on the fighter and loadout steps; Russo One and Press Start 2P type; slanted buttons with a raised lip, white edge and coloured glow under the pointer. The menu accent stays neon pink (PLAY, Character / Loadout / Start, the 1V1 slab); the main menu also uses lime (Quick start), cyan (Play a friend) and navy (Options). Red stays only for in-game danger/enemy cues (HUD enemy score, damage, Man Down, countdown) and the VS screen's opponent half.
- Flow: the game opens straight on the main menu (no title screen; 1 Dec) → main menu (PLAY, QUICK START, PLAY A FRIEND, OPTIONS; your fighter on a lit plinth; a ticker of your settings) → Choose your battle → Select your fighter → Choose your loadout → VS screen → map name → 3, 2, 1. After a match, Menu lands on the main menu. Fighter step: the hovered fighter stands big on a lit plinth and tints the backdrop until you click one; after that the stage stays on your pick and hovering others doesn't swap it (1 Dec; coming back to the step lets you browse again), no countdown (29 Nov: removed; take as long as you like), locking in stamps READY!; nothing on the fighter step may make the screen scroll or jolt (1 Dec). VS screen only when starting from the menu (not rematches, not online), shows the real opponents of the match, about 3 s, tap/Enter/Esc skips.
- The pause menu, settings and controls match the arcade front end (29 Nov): the game blurred behind a navy wash with moving stripes, square cut-corner panels, slanted buttons with a raised lip, pink for the picked option and the selected tab, Russo One and Press Start 2P type. The in-game HUD, results and shop panels keep the navy-and-white look (navy instead of black since 24 Nov) with pink accents; tools/navy-theme.py and tools/pink-menus.py convert anything new there.
- Every menu word fits: nothing cut short with "…" or sliced by a panel edge at any screen size. Long names wrap onto a second line (map and gun tiles), the map's blurb always shows in full, panels have cut corners rather than slanted sides, and a tag that can't fit on a phone (a gun's class) is hidden there rather than cut.
- Fits a laptop screen without scrolling. Back and forward buttons the same size side by side, centred.
- VS screen shows every fighter clearly (1 Dec): they may stand behind one another but each head and body stays in view (the leader next to the VS, the rest stepping outward, smaller and raised, never under the VS letters), up to four a side plus "+N", and each has a name tag over their head when a side has more than one.
- Map pictures in the map picker are always 4 per row, whatever the mode or screen (1 Dec; the five-across tiles for short screens are gone): with 8 tiles that's 2 rows, each picture as big as the room allows up to 150 px, without squeezing the big preview.
- Picking or hovering never moves anything (1 Dec): on the loadout the text under the weapon picture always takes the height of the longest one, so Back / Start and the tiles stay put and no scrollbar comes and goes. Hovering a gun changes the preview only once the pointer rests on it, and it goes back to your pick a moment after you leave, so sweeping across the tiles doesn't flicker. Every weapon's 3D preview and skin picture is ready before you get to it (built in the background while you're idle; skin pictures saved for next time), so nothing freezes on a hover or click.
- Map and character pickers: one box of small pictures plus Random (character pictures are high-res with transparent backgrounds, never on black squares; on the fighter step each has its fighter's colour along the bottom, and on screens taller than 520 px the box sits on the right with the fighter big on the left, sized to the window's height so all three rows always fit above the buttons without scrolling); selection shown by a white edge; Random spins only when you move on. Mode & map screen: options in one row across the top (Quick start first), map picker below: small square map pictures on the left (always 4 per row, see above), a big preview of the picked map filling the space beside them (a wide 16:9 shot of each map when the box is wide, the square shot when it's nearer square, so it shows the map not the sky) (map size tagged in its top-right corner), the map name with its description directly below on the right, and the mode summary (e.g. Duels · 1v1) as a pink label after the Bots buttons; hovering a small picture shows it in the big preview (no pop-up); no scrolling; on the Loadout screen hovering a gun shows it in the existing showcase panel (no pop-up); lethals have no hover. After every match, win or lose, the results offer only Rematch, Next map (the map to the right in the picker, same rules) and Menu; with no choice it goes home after 60 s. Quick start = Free for all, 4 players, 4 min, random map and weapons; hover shows what it includes.
- Sliders: sensitivities 0–10 whole steps; volumes in 10% steps. Countdown small and red, the 1 dissolves. The last 10 seconds of a round or match (1 Dec): the clock shows 0:00 and a big 10, 9 ... 1 pops in at the top of the screen, just under the top HUD panels wherever the layout puts them (never over them), white, red for the last 3.
- High alert (30 Nov): a setting (Crosshair & hits, on by default) that softly lights the screen edge yellow, on the side the aimer is on (right edge if they're to your right, bottom if behind, top if ahead), while an enemy aims at you from further than 12 m with a clear line to you; never at close range, where you can see them anyway. Subtle, not a flashing warning.
- Minimap is a plain circle. No permanent in-game Home icon. No clips button on the results. The owner's phone HUD layout is the default mobile layout.

---

## Part 2 – Never add back

- Maps: Sky High helipad and rescue chopper (removed 24 Nov 2026). Sky Islands (never mention), Toy Town/Playtime, Small Arena, Baseplate Arena, Club Night (removed 24 Nov 2026, with its deep house music), Backyard (removed 24 Nov 2026), The Mansion (removed 26 Nov 2026). (Old names Maple Street, Wreck Cove and Rail Yard are now Street Life, Beach Please and Railed.)
- Characters: Volt, Zip, Hook, Xero, Pyro, Blaze, Thor, Blocky, Blink, Angel, Ice Maiden, Gorillaz, Jet, Murda Medic, Spacebot, Crusty, Dracz, Starscreen, Anti Hero (the last eight removed 24 Nov). Character abilities.
- Weapons/items: the Cluster Grenade and its bomblets (replaced by the Molotov, 25 Nov), the Flash Bang (removed 24 Nov), FAMAS, AUG, SCAR-H, Shotty Horror, Uzi, P90, Sting and Kar98 (cut on 24 Nov), the Simple rules (Normal/Simple row), the secondary weapon slot and two-gun loadouts, the Knife, loadout tabs (Primary/Secondary/Lethal), Snipers only mode, small-map weapon limits, building walls (Q), the Sentry (V), the separate shop-grenade key (T), stamina, the weapon-swap delay, fists (and boxing gloves, punch poses, first-person fists, the bat pickup), the reload button/R key, slower per-gun ADS times, .44 Magnum, Thumper, Ninja Stars, Stim, HeartBeat, Gold Armour (the always-on 30-armour lethal), auto weapon switch, Extreme bots, Health/Stamina in the shop, Tripo market-stall shop, grab/carry mechanic.
- Finishers: all finishing moves (removed 24 Nov: Pancake, Heartbreaker, Roast, Combat, the F key and the Finish button), Knockout, Piledriver, Clear!, Overcharge, Dog pile, Sky drop, Hot potato, Ice sculpture, Sawn in half, Shadow grab, Blur rush, Overgrown, Gone fishing, signature finishers.
- Weapon skins: M4 Voltage, Crossbow Acid Camo and Vector Acid Camo (replaced by the lime skins, 25 Nov); M4 Lime Rush (replaced by Cosmic, 27 Nov). The owner called these rubbish on 1 Dec: Cosmic and Candy (gone from every gun), M4 and HDR Tiger, AKM Glacier and Pop Art, Crossbow Glacier, SPAS-12 Pop Art, UMP Hazard and Glacier.
- Results: the Change map, Change loadout and Clips buttons (removed 25 Nov).
- Menus: the scanline-and-vignette glaze over the menu, pause and VS screens (removed 1 Dec); the PRESS START title screen (removed 1 Dec); the fighter select 30 s countdown (removed 29 Nov); slanted panel sides that slice text, and names cut short with "…" (replaced by cut corners and wrapping, 29 Nov).
- Effects: the yellow halo/light above shops (removed 25 Nov), stun stars over the head (removed 24 Nov), floating yellow/pink butterflies, confetti, coloured particle squares, the coloured block trail behind a speed-boosted runner (orange for shop Speed, cyan for the Neon Runners; replaced by white heel smoke, 1 Dec), the bursts of coloured blocks when you grab a pickup or the shop hands you an item (replaced by tiny stars in the pickup's colour, 1 Dec), the little grey blocks that flew off walls, floors and rocks when shot (replaced by a faint soft dust puff, 1 Dec), black zig-zag cracks, building smoke, green downed smoke, revive glow, respawn burst, white finisher flash, cartoon outlines, clouds.
- Beach Please: the jetties and glass promenade walkway (removed 24 Nov).
- Sky High: the infinity-pool roof terrace (pool, sun decks, teak walls, sculptures, glass balustrade; replaced by Rooftop Run, 1 Dec).
- Valley: the whole map (moved to the Collection game, 1 Dec; its last version here is git tag `valley-v1`).
- Rooftop Run: steel stairs and landings, walkways/bridges between the roofs, water towers, more than six zips (all 1 Dec).
- Railed: the pale grey roof-light block beside the goods shed hatch's yellow rail (removed 1 Dec, it was in the way); the ground-level walk-through containers (replaced by stacked perches, 25 Nov); ladders (replaced by fast vertical zip lines, 30 Nov); the steps up to the engine shed's front balcony (removed 30 Nov); the grey steps up to the goods shed's front balcony, the footbridge's zip lines and its yellow rail tops, the red-and-yellow stacked perch in the south-west corner (all removed 1 Dec).
- Ziplines everywhere (1 Dec): ZIP signs or boards on the posts, yellow-and-black hazard-striped pads (plain dark steel on Railed and Street Life), yellow pulleys and yellow trolley wheels (steel).
- Valley: black-and-yellow hazard-striped zip kit (replaced by timber and brass, 30 Nov); the long east crag–south crags and NE rocks–lakeside diagonal ziplines (removed 29 Nov).
- Arena: the live floor's marked hazard panels that shocked (replaced by unmarked trapdoors, 24 Nov) and the 6-pillar layout.
- Street Life arcade: the neon-shape carpets and other busy patterned floors (removed 1 Dec; plain tiles with floor lights instead).
- The House: small, high-silled windows, and furniture, crates or drums under or outside a window (removed 1 Dec).
- Street Life arcade: stars of any kind (wall plaques, terrace star, starry ceiling, the star on the board), the zigzag memphis wall pattern and the dark purple stairs with yellow edges (removed 1 Dec).
- Street Life: the 4 smaller side buildings, the big buildings' middle floor, the hospital theme (red, crosses, medical kit, helipad) and the home's brown cedar (all removed 24 Nov).
- Other: the separate aim control (touch Aim button, right-click aim, Aim-when-firing setting), the UMP's micro red dot and the Vector's holo box, throne-room crown scene, laser/flashlight on the M4, sprinting, bells in finishers, the red barn on Street Life.

---

## Part 3 – Daily log (newest first)

### 2026-12-01
- Bots jump in and out of The House windows (by request): every window is now a route for bots both ways; with glass in, a bot shoots it out as it comes up (or bat-swings the whole window out at the sill), then jumps through. They now take a window about as often as a door when chasing someone in or out. Also fixed: a new round put back broken glass but the bots' map still treated it as open, so from round 2 bots walked into regrown glass on any map. Checked all 11 windows both ways over three rounds (66 runs, every one through with a jump, 1.6 s on average from 4.5 m away), and in chases 14 of 16 bots went in or out by a window.
- Fighter select holds your pick (request: "once you've selected a player it should only show that player"): after you click a fighter, hovering the others no longer swaps the big fighter or the backdrop colour; leaving and coming back to the step lets you browse by hovering again until you click.
- Red dots back on skinned guns (request: no red dot on the AKM): a skin used to repaint the sight's reticle in its own glow colour (blue on Arctic White, yellow on Hazard) and stopped it fading in as you aim; the reticle is now left alone by every skin.
- The House windows much bigger (request: easier to jump in and out): 2.7 to 3.6 m wide (were 1.6 to 2.4), sill 0.55 m (was 1 to 1.6 m) so you step straight over it once the glass is shot, 3.3 m tall. The washing machines moved to the laundry's side wall, the kitchen worktop shortened beside the fridge, the garage crate made smaller in the corner, the living-room picture moved along, and no drums in front of or behind any window. Checked: nothing blocks any window, and running at a broken one carries you straight out to the garden.
- Weapon skins reworked (by request): M4 Tiger became Neon Strike (neon yellow, black slashes) and Cosmic became Midnight Deco (navy with subtle gold art-deco fans and a faint iridescent sheen, gold sight and trim); AKM Glacier became Arctic White (all white, blue sight and grip) and Pop Art became Clash (neon zigzags in clashing colours); Crossbow Glacier became Koi; SPAS-12 Pop Art became Biohazard (black with glowing lime trefoils and drips); MP5 Candy became Liquid Chrome; UMP Hazard, Cosmic and Glacier became Tie-Dye, Rainbow Drip and Watermelon; Dual Pistols Candy became Peacock; HDR Tiger became Royal Dragon (purple-magenta scales, gold edges); Vanguard Cosmic became Riptide (aqua with white waves). The MP5 keeps Tiger. A saved skin that was removed shows as Default.
- Street Life arcade (by request): white stairs with detail (steel nosings and grip strips, warm LEDs under the steps, steel side edges, a white side panel with a pink light line); every star removed (wall plaques, terrace star, ceiling dots, the board's seam star); the zigzag middle wall plain blue; machines rebuilt with better textures and detail (black cabinets with side art and neon edging, lit marquees with game names, bezels, printed control panels, coin doors; claw machines as glass cases of plush toys under a lit CLAW header; pinball on chrome legs with a real playfield; bucket-seat racers; a lit dance stage; hoop games with backboard, score display and net; air hockey with a lit table top); posters framed. Shown to the owner before publishing.
- Street Life arcade floors (request: way too crazy): the neon-shape carpets (red downstairs, purple upstairs) and the starry terrace floor replaced by plain dark tiles (graphite downstairs, plum upstairs and on the terrace); floor lights added: LED strips set into the floor drifting slowly through pink, cyan, yellow and purple, and nine round uplights in soft pools that swell and fade in turn.
- Fixed (by request): the phone Item button did nothing. It now aims while held and throws on release, like E.
- Shots hitting solid surfaces (walls, floors, rock, terrain) no longer throw little blocks (by request): just a faint soft puff of pale dust that swells and fades in about a third of a second. Props keep their own chips.
- Rooftop Run (by request): the steel walkways between the roofs removed; every way between roofs is now a jump or a zip (bots jump the gaps too).
- Rooftop Run (by request): stairs and water towers removed, zips cut from twelve to six (warehouse to office, middle roof to tower, the long one across, each half), glass bannisters along part of a few higher roof edges; every roof a lighter floor with its own texture, trim and LED colour, LED strips round the rims and corner uplights. Bots now only take gap jumps with a metre of roof either side, from the edge, straight across.
- Valley removed from imok 1v1 (by request): it lives on in the Collection game; the last version here is tagged `valley-v1`.
- Sky High replaced by **Rooftop Run** (the owner picked it from four ideas: Rooftop Run, The Crane, Twin Towers, The Revolve): nine rooftops at dusk at 4.5, 8.5 and 12 m with 3 m gaps, bridges, steel stairs, lift zips and two long zips, water towers, billboard catwalks, neon; falling into a gap is Man Down with a camera looking down the gap. Bots plan gap jumps (taking off at the edge), never drift off an edge, and play reckless half as often here.
- Railed (by request): the pale grey roof-light block beside the goods shed hatch's yellow rail removed (it was right in the way).
- Glass repairs itself a minute after it breaks, on every map (by request); it grows back in place and waits if someone is standing in its spot.
- Railed (by request): the grey steps up to the goods shed's front balcony removed (you drop onto it from the roof, like the engine shed's); the yellow container behind the goods shed now sits on a long grey one, and from its top a double jump clears the north parapet onto a new solid strip along the north end of the roof (the roof glass is the middle stretch now). Footbridge a plain grey walkover, 4 m wide, with a flight of wide steps down from each end, no zip lines, no yellow. The red-and-yellow stacked perch removed completely (its zip line too).
- Last 10 seconds (by request): the clock shows 0:00 and a big countdown from 10 pops in at the top of the screen, under the score panel (or whatever HUD panels are up there), red for the last 3.
- Glass rules (by request): land on top of any glass from a jump or a fall and it smashes and you fall through (Railed roof glass too); walking onto it doesn't. One hit of anything breaks all glass, including the Railed roof glass (was 50 hp).
- Pickup stars (request: "tiny stars instead of the annoying blocks", for any collectable, coloured by what you pick up): the bursts of coloured blocks on grabbing the Neon Runners, an armour plate or the Swarm, and when the shop hands you an item, are now small bursts of tiny four-point stars in the pickup's colour, with a few white ones.
- Ziplines (by request): ZIP signs and boards removed on every map; Railed and Street Life pads plain dark steel instead of yellow-and-black stripes; the Railed lift pulleys and the trolley wheels steel instead of yellow.
- Speed boost trail (the owner, seen on the Valley: "remove the trail of coloured blocks that follows you, unless you pick up speed things then it should be small white smoke at the back of your feet"): the orange blocks behind shop Speed and the cyan blocks behind the Neon Runners are gone on every map; a boosted runner on the ground leaves small soft white smoke at the heels instead, and nothing when still, in the air or unboosted. Bots and other players the same.
- PRESS START title screen removed (by request): the game opens straight on the main menu; Esc on the main menu no longer goes anywhere.
- Picking a fighter no longer jolts the screen (by request): the pick ripple under the plinth grew a few px past the bottom of the fighter panel and flashed a scrollbar; that panel now never scrolls on desktop (it already fits the window).
- VS screen clearer (request: "can't see their pictures very clearly"): the fighters used to be pulled 15% of the screen under the one in front and the inner ones sat under the VS letters; now each stands clear (only an arm tucked behind), up to four a side, with a name tag over each head; checked 1v1, 2v2, Free for all of 8 on desktop and phones.
- Menu glaze removed (request: "sharper, clear and easier to read"): the layer of dark scanlines every 3 px and the darkened edges that sat over the whole front end, the pause menu and the VS screen is gone; the animated backdrop behind stays.
- Map picker 4 per row everywhere (by request): Free for all's extra options row made the box short enough for the old five-across mode; that mode is gone, and the tiles now size to 2 rows of 4 when that fits.
- Loadout smoother and quicker (request: "jumping around all over the place on gun select, previews slow"): the AKM's two-line description pushed Start down and brought in a scrollbar (the page slid 14 px sideways) and Random's missing stats lifted Back / Start 107 px; now the text box always has the longest item's height and the picture gives up the room. Opening a gun the first time froze the menu 230-530 ms while its skin pictures were drawn with a new 3D renderer each time; now one shared renderer draws them in the background (saved for next visit) and every gun's and lethal's 3D model is built ahead, so a pick stalls 16-32 ms at most. Hovering waits for the pointer to rest on a tile, so sweeping across them no longer flickers the preview.
- High alert glows on the side you're being aimed from (by request), not round the whole edge: right edge for someone to your right, bottom for behind, top for ahead, and it slides as you turn; with several aimers it follows the most direct one.

### 2026-11-30
- High alert setting (by request): a soft yellow glow round the screen edge when someone further than 12 m away aims at you with a clear line to you; off at close range, through walls, for bat holders and while you're down. On by default; Settings → Crosshair & hits.
- Shop guns replace the bat, not your gun (by request): buying the Swarm or Flamethrower puts it on slot 2 in place of the bat; your own gun stays on 1. When it's out of ammo the bat comes back on 2 and you're switched to your gun. Bots work the same way.
- Railed (by request): the steps up to the engine shed's front balcony removed (you drop onto it from the roof); every ladder replaced by a fast vertical zip line, like the Valley's: up the goods shed's west wall, the engine shed's east wall, each end of the footbridge and both stacked perches. Bots ride them both ways.
- Valley (request: bigger rocks for a sense of exploring, less dull grey, zip kit looked like a building site): taller cliff ring, the meadow rock groups now 5-7 m outcrops plus a new south-east one, towers on the south crags, NE, west and lakeside rocks; cliffs in alternating colour bands with grassy, pine-topped caps, patchy scree at the foot and 11 wooden lookout platforms on stilts (looks only); three more lift ziplines up the highest points (six in all, bots too); zip kit now timber and brass instead of black-and-yellow.
- Gun balance (the owner agreed after a review showed the M4 out-killing the SMGs up close and out-ranging the AKM in practice): M4 full damage to 25 m (was 45), 45% by 70 m (was 110); MP5 20 a hit (was 16), Vector 17 (was 14); spread while firing MP5 and Vector 0.45 (were 0.9 / 0.8), Dual Pistols 0.5 (was 0.9).

### 2026-11-29
- Fighter select countdown removed (request: no 30 s timer).
- Menu text fits everywhere (request: Lagoon's map profile was clipped): the slanted sides of the map preview and gun showcase panels sliced the end tiles' names and the map's name and blurb, so they get cut corners instead; the map blurb is never clipped (its own full-width line under the name on narrower screens); map names (Beach Please, Street Life, The House) and gun names (Dual Pistols, Rocket Launcher) wrap instead of ending in "…"; gun class tags stay inside their tiles and are hidden on phones.
- Pause menu, settings and controls restyled to match the arcade front end (request: "the in game options and menu should also match our new style"), with the cursor tick on hover there too.
- Fighter pictures fit without scrolling on desktop (by request): the box of fighter pictures shrinks with the window's height, so on laptop-height windows (about 730 px) the bottom row no longer slides under Back / Loadout.

### 2026-11-28
- Guns held by the characters drawn at 75% of their old size (request: way too big); first-person gun unchanged.
- 90s-arcade front end (request: Bomber Fan's menu is "so much more fun"; picked from a clickable concept): title screen with PRESS START, an arcade main menu (Play, Quick start, Play a friend, Options), an animated tinted backdrop behind every menu screen, Russo One / Press Start 2P type, slanted buttons and chips, the three steps renamed Choose your battle / Select your fighter / Choose your loadout, the fighter big on a lit plinth with a 30 s countdown and READY!, and a VS screen with the real opponents before each match started from the menu. Menu sounds swapped from the Kenney clicks to Bomber Fan's arcade set, plus a VS slam.

### 2026-11-27
- Gun carry steadied (request: Lil Pink's AKM was all over the place): the 26 Nov fix held every rifle out at the side and slid it in and out by up to 30 cm with each step while moving. Now the gun stays in front of the chest with the stock tucked in and only eases forward as far as needed to keep the stock from coming out of the back; the legs no longer push it about.
- Valley: every building's doors made bigger so every character walks straight in: cabin and mill doors 3 m × 2.8 m (were 1.8 × 2.3), barn west door 3.8 × 3.2 m (was 2 × 2.6) with a white frame, hayloft door 2.6 × 2.6 m, boathouse doors 3-3.2 × 3 m (were 2.2-2.4 × 2.4); cabin porches widened, tables, stools, the millstone and a crate moved out of the doorways.
- Weapon skins: every gun now has 4 options. M4: Lime Rush swapped for Cosmic, plus the new Damascus (folded silver steel, lime accents); Crossbow gets Blood Diamond; HDR gets the new Carbon Lime (carbon fibre, glowing lime stripes).
- New map: the Valley (120 × 100 m), built from concept A after an AAA review pass: real terrain that blocks shots and sight, heaped cliffs, rock masses with leaning-slab ramps, waterfall, mill, rapids, rock arch, lake island, rope bridges, four ziplines (bots too), village, barn with loft, boathouse on stilts, river cave, grass tufts, flowers and pebbles.
- Shop: Grenades 3-pack removed; Armour now gives full armour (100); Speed +50% (was +25%) and sold in every mode with a shop; the Swarm moved from a random map pickup into the shop (and onto the vending machine shelf where the grenades were).

### 2026-11-26
- Street Life: about 5 m of lawn round the back of each building by the fence (buildings scaled 2.0 to 1.85 and moved in to x 18.6, road a lane narrower: asphalt ±4.5 m, pavements to 6.5 m); the home's outside chimney stack removed; home furniture pushed back against walls and into corners (coffee table, kitchen island).
- Strafing (side-stepping) at 82% of running speed for players.
- Explosive drums in five colours (red, blue, green, yellow, white) on every map, Sky High, Lagoon and The House included; the Railed drums cycle the colours too.
- Easier pickups: armour, Swarm and speed shoes grab from 1.75 m (was 1.1-1.2 m); mines go off from 2.2 m (was 1.7 m); shop reach 3.6 m (was 3.1 m).
- Held guns never pass through the body (request: the M4 came out through Johnny Rotten's back): every frame the third-person gun is tested against a depth map of the torso and head and slides clear (beside the body or forward, whichever is shorter); running carry is higher and less tilted so the gun stays off the legs. Checked for every gun on every character, verified by a separate agent.
- ARs faster: AKM 22 dmg / 0.1 s (was 30 / 0.14), M4 20 / 0.085 s (was 28 / 0.13).
- Right click throws your lethal (hold to aim, let go to throw); still cancels a held scope.
- Zipline pads twice as big (2.8 m square, bigger deck, post moved behind the pad).
- SPAS-12 is hold Fire to aim, let go to fire, like the snipers.
- Death darkness ('Tunnel'): much darker and covers most of the screen (only a small dim window in the middle), held a bit longer (2.2 s, was 1.45 s).
- Weapon skins: hover a tile to preview it; skin row fixed height so the preview doesn't jump; removed Synthwave, Oil Slick and Sky Pulse (max 4 options per gun).
- Maps: every map is now 70 x 50 m. Sky High enlarged (50 x 70 m roof, bigger pool, full-width sun decks, more teak walls and planters); The House unsqueezed (30 x 48 m) in a garden with a door out each long side, hedges and trees; The Mansion removed.
- Lagoon: shop moved against the back wall of the north tiki bar; middle canopy on one central trunk; tiki totems and bridge stilts gone so the middle is clear.
- Beach Please: single-shot glass along the Tiki Bar ridge (gap in the middle), plus three see-through glass strips down each thatch slope so you can see people under the roof.
- Railed: a steel balcony with steps on each shed front to double-jump onto the roof; shed-front glass in big 4.4 m panes.
- Phones: no Random in any picker; gun and lethal tiles are picture-only, four across; the Item button shows the picture and count of what it will use next.
- Crosshair style, colour and size apply to every gun when not scoped (snipers and Rocket Launcher too).
- Free for all is 4, 6 or 8 players (no 2); bots default to Easy.

### 2026-11-25
- Lime green (the owner's favourite colour) skins: Lime Rush (M4, black and white chevrons on lime), Viper (Crossbow, lime snake scales with black diamonds), Slime (Vector, dripping lime goo and bubbles), replacing M4 Voltage, Crossbow Acid Camo and Vector Acid Camo; lime skins use a matte deep finish so they stay vivid.
- Weapon skins: 3 per gun (4 for the SMGs) in a skin row above the weapon preview, saved per gun, shown everywhere including online and on bots.
- Results bar: Rematch, Next map and Menu only, win or lose (Change map, Change loadout and clips gone); Next map = the map to the right in the menu, same rules; auto-home after 60 s (was 10 s, 20 s after a win).
- Spawns: nobody starts or respawns in plain sight of another player (head/chest line of sight checked) when the map has any hidden spot.
- Cluster Grenade replaced by the Molotov "Hellfire" (picked from 4 concepts): smashes into a 3.5 m pool of fire for 5 s (about 20 a second, 1 s afterburn, thrower included), sets off barrels and mines, fizzles in water; burning wick trails fire puffs in flight; red pool glow and rising embers.
- Strafing toned down: small, quick side steps with the feet close together (hips turn only about 20°, not 60°), instead of running sideways with wide legs.
- Man Down has its own sound (sfx/mandown.mp3): a rush of wind with a falling whistle and low rumble, about 3 s (option A of 3, wind a little quieter); replaces the slowed whiz. Glass boom kept.
- Gun finishes picked from concepts: HDR "Op Art" (wavy black-and-white zebra chassis and stock, gloss white barrel, black scope and action, blood-red riser, rings and small parts; no steel trim or engraving, keeps the hot muzzle). Crossbow "Apex" (new refined model: gloss black skeleton thumbhole stock and sculpted body, polished silver split limbs, riser, cams and hardware, neon-orange pinstripes, cam rings, cables, fletching and nocks; no textured/pixel finishes). Dual Pistols "Cosmic" (nebula slides with stars, black-chrome frames, gold fittings, violet crystal grips, gold planet ring and moon round each barrel, star sight). Crosshairs: Crossbow orange, Dual Pistols pink.
- Free-for-all match length: 2, 4 or 6 minutes (was 3, 5 or 10); 4 by default, Quick start uses 4.
- AKM is "Graffiti" (the owner picked from 4 concepts): spray-tagged receiver, dust cover and mag (BANG / RAW / AK!), white paint-splattered furniture with paint drips and LOL stickers, black optic riser, sights and barrel, chrome bolt, yellow sight ring; pink crosshair and card glow. Keeps the live round counter and the muzzle that glows hot; no gold trim or engraving on it.
- Armour plate pickups: smaller ceramic trauma plate (option 1 of 4): curved shooter's-cut, charcoal face, blue kevlar-weave edge, two glowing chevrons, LVL IV stamp; about 0.36 x 0.46 m (was a 0.62 x 0.78 blue slab); smaller floor ring.
- Weapon previews: the loadout cards and the big spinning showcase now share one photo studio, so a gun always looks the same in both (the chrome Vanguard showed silver on its card but black in the showcase). Vanguard's front grip is satin silver.
- Man Down: banner animation smoothed (vignette just fades; the words punch in once, no blur, shake or flicker); the body is pushed clear of the tower face so it doesn't scrape through it.
- Shops: no yellow halo glow or yellow light above the shop; just the lit SHOP sign.
- When you get killed: a body-fall sound instead of the kill sound, and a brief 'Tunnel' darkening of the screen edges (option E).
- Railed turned round (70 m across the line, 50 m along it): goods shed at the west end, engine shed at the east end, the train crosses the short middle; stacked perches (walk-through container with a covered nest on top, white ladder) in two corners, plain cover containers in the other two. Later the sheds moved in from the fence so you can get round behind them.
- Arena trapdoors: 3 s warning (three slow amber flashes, was 1.5 s), a glowing red square outline round each open hole, and the holes are now real (floor in 5 m slabs; an open slab is removed, two door leaves swing down and a concrete shaft fades to black).
- Lagoon: main deck pale bleached driftwood (stairs, boardwalks and bridges stay warm brown); high level wider (boardwalks 5 m, stairs and bridges 4 m) with inner rails stopping short of the stair tops; stilt tops no longer flicker through the deck.
- Street Life: you can walk under the stair flights in both buildings.
- Beach Please: two red-and-white striped 1.8 m barriers in the shallows, cover for fighting in the water.
- Menu map pictures: a map whose look changed is never shown with its old picture after a publish. Map picker tightened (layout B): a wide 16:9 shot of each map for the big preview, five-across tiles on short screens.

### 2026-11-24
- Mines laid before you die disappear 3 s after you respawn (mines laid after respawning stay).
- Smoother strafing: hips turn towards the way you're going and the legs run that way with the chest still on aim, so legs no longer cross and wobble; shoes stay level on the floor instead of dipping through it (forward running too).
- Ziplines: 1 s on the pad to grab (was 1.5 s), with a small "Zipline in 0.6s" countdown pop-up while you wait. Pads are 2.8 m square (26 Nov: twice as big), on a bigger deck with the post just behind the pad.
- Map picker: small square pictures on the left and a big preview of the picked map beside them (follows hover, no pop-up; map size tagged in its corner), name and description stacked on the right, the mode summary as a pink label by the Bots buttons; it shrinks to fit when the options row wraps so nothing overlaps.
- Character menu pictures re-rendered for all 10 at high res (picker tile 512 px, full body 960 x 1216, face 360 px) with transparent backgrounds: no black squares behind the characters on the dark blue tiles or scoreboard avatars.
- Glitch's cyan trim (zip, socks, trainers) changed to neon orange, menu colour too; Raven keeps her black hair (blonde tried, the owner chose to keep black).
- Bot navigation checked on every map: bots now use the Arena portals, double-jump onto container tops and the Street Life ledge, hop counters, railings and low walls, get into both Street Life under-stair nooks and up the arcade stairs, find the Mansion roof from anywhere inside (route planned on a coarse map when it's far), and shoot away breakable cover a player hides behind. Sky High cabana doorways widened to fit a body; one Street Life arcade machine by the stairs removed (it blocked the way).
- Ziplines: 3 s cooldown after any ride (players and bots). Riders can be shot; a downing hit on the zipline kills outright and the body tumbles off, falls all the way and explodes where it lands.
- Fixed invisible walls under staircases (Street Life's house and hospital, The Mansion, The House): stairs keep their solid blocks for walking, but shots, throws and sight now only meet the visible steps, so you can shoot under and between them.
- Fixed getting stuck aiming down a sniper scope (pressing Fire again before the last shot had gone, or a held aim carried into the next round). Sniper scopes zoom further: HDR 20° to 12°, Vanguard 44° to 27°, with look speed scaled to the zoom.
- Ziplines: stand on the pad at either end for 1.5 s to grab the handle (no jump); after a ride you step off the pad before it can take you back.
- Rocket Launcher re-skinned as "Hellfire" (black-and-red horns) with matching rockets; lethals re-skinned as "Neon Arcade". Picked from four concepts each.
- Arena: the floor and walkways became 5 m slabs and any of them (not the ramps or middle cross) can flash amber 3 times and drop open as a trapdoor, replacing the earlier same-day live floor of marked shock panels; pillars cut from 6 to 4, evenly spaced, with the portals moved onto them.
- Vanguard re-finished in shiny mirror chrome (was gold, which clashed with the gold M4).
- Loadout: hovering a gun shows it in the showcase panel on the left (picture, name, stats), and your pick comes back when you move off; lethals have no hover.
- Stun stars removed completely (no stars, halo ring or sparks over a stunned or dazed player's head).
- Street Life: a zipline from roof top to roof top (small deck on each ridge; stand on the pad for 1 s to grab, with a small countdown pop-up (step off before you can ride back; 3 s cooldown after any ride, players and bots), can be shot while riding (killed outright: the body tumbles off along the cable, falls all the way and explodes where it lands), about 1.7 s across, jump to let go; bots use it both ways); quiet original trap loop playing inside the arcade.
- Street Life: the arcade's two corner blade signs removed; the ARCADE board scrolls slowly left; arcade carpet, starry ceiling, memphis blue wall, posters, a HIGH SCORES board and a GAME ON sign inside; the two lorries restyled (SCOOPS ice-cream truck, GAME TRUCK).
- Gold Bat made the obvious special one: brighter polished gold with glitter, a glow, twinkling stars, a gold swing arc and gold sparks on hits; gold name on the HUD.
- Street Life arcade: the star on the ridge removed and the roof made black.
- Lagoon: open steps (you can walk under the high end of every staircase); boats, jet skis and the seaplane stay out on the water. Railed: the strip light hanging in the goods shed's roof hatch removed, train twice as fast (22 m/s). Arena shop moved against the middle of the south end wall.
- Backyard removed from the game completely (map, code, menu and ticker mentions).
- Vanguard shot is now a real rifle recording (CC0) instead of the pitched-up Kar98 shot.
- Bat: 40% speed boost while held (was 20%) and swings twice as quick. Six bat colours at random each spawn; the Gold Bat downs in 2, the rest in 3.
- Throwables smash through any glass without bouncing or going off; thrown grenades set off barrels and mines anywhere in their blast; Gold Grenade blast twice as big with a slight screen shake; Flamethrower more powerful (6 a tick, 16 m, wider jet, 3 s fuel, harder burn).
- Stun stars half the size (and a little lower). Watching someone after you're out no longer judders/looks fuzzy (the camera now moves with their smoothed position).
- Sharp loading picture, shown straight away (no low-res menu picture first); after every match (win or lose) the results offer Rematch, Next map (same rules on the map to the right in the menu's map picker, wrapping round) and Menu, nothing else; with no choice it goes home after 60 s.
- Mansion: the side hedges (out of bounds) raised to the full height of the house (11 m), and the roof's side parapets to 2.6 m, so both are obvious.
- Street Life: the home all yellow (black frame kept); the arcade's outside frames black like the home's, and loud dark clashing colours inside (red floor, electric-blue wall, deep purple ceiling/upstairs floor, loft lined blue/purple/teal/magenta).
- 8 new characters added (North West, Johnny Rotten, Emo Bunny, Glitch, Kitty, Puffa, Raven, Toxic), and Crusty, Dracz, Starscreen and Anti Hero removed completely; roster is now 10 (Wednesday, Lil Pink and the 8).
- Bat now takes 3 hits to down (34 a hit, was 50), Rumble included.
- Swarm pickup cut to 2 shots (one mag, two bursts of 4) and switched to hold Fire to aim, release to fire.
- Gorillaz, Jet, Murda Medic and Spacebot removed completely (characters, skins, models, menu pictures, glows, faces, Jet's jetpack flames); the roster is Wednesday, Anti Hero, Lil Pink, Starscreen, Crusty and Dracz.
- Rocket Launcher joins the snipers on hold Fire to aim, release to fire (desktop and phone).
- Player speed cut by 25% for everyone, players and bots (running about 9.5 m/s, was 12.7).
- Sky High middle cover raised to 1.8 m (hidden crouched, shoot over standing); sculpture plinths 1.4 m.
- SMG sights (MP5, Vector, UMP) get a blue dot.
- Sky High rebuilt as an infinity-pool roof terrace: helipad, chopper (model and rotor sound), stairwell buildings, tanks and skylights removed; wooden-ended glass pool, raised sun decks with solid cover, teak cover walls.
- Mode & map screen: options in one row across the top with Quick start first (Free for all, 4 players, 4 min, random map and weapons), map picker full width below.
- Flash Bang removed completely (lethal, projectile, model, icon, bot use); lethals are Grenade, Cluster, Mine and Stun (Cluster replaced by the Molotov on 25 Nov).
- Finishing moves removed completely: no F key, binding or phone Finish button, no finisher camera, sounds or effects; downed players are shot out or bleed out, and bots shoot downed players.
- Street Life: the hospital became the yellow ARCADE (game machines on both floors, star signs, a star on the ridge); both buildings turned sideways and made bigger; the home's brown wood replaced by bright boards (a colour per wall, black frame kept); fewer, bigger glass panes; deep green plain ground outside the fence; the shop moved to the south end of the road against the fence.
- Street Life home: plain floors downstairs (flat stone-beige living room, plain pale stone kitchen/dining; the patterned carpet, rugs and chequered tiles are gone).
- Street Life's vans made static: they stay parked (still damageable, burn out, back next round).
- Sights: ARs (AKM, M4) both get the twin steel-blade sight; MP5, Vector, UMP and Dual Pistols get the round ring sight (UMP micro dot and Vector holo removed).
- Aim button removed: holding Fire aims down sights; snipers hold Fire to scope, release to fire, on desktop too. Touch Aim button, right-click aim and the Aim-when-firing setting removed.
- Simple rules (Normal/Simple row for 1v1 and 2v2) removed.
- Hospital lighting thinned out (it was too much): ceiling panels about a third as many with softer glows, fewer and dimmer real lights.
- Street Life downsized to Big (70 × 50 m): the 4 side buildings removed, and the hospital and home cut to 2 floors (middle floor removed; the loft room and terrace sit on the ground floor); buildings scaled to fit, narrower road, trees, lamps and spawns moved in.
- One gun and the bat: the secondary slot is gone. All 11 guns are in one list (the MP5, Vector, UMP, Dual Pistols and Rocket Launcher joined it), the Knife was removed completely, and the bat moved to key 2. The loadout is back on one page: guns on top, a clear gap, then the lethals, no tabs. Swarm and Flamethrower now stand in for your gun.
- Beach Please downsized to Big (70 × 50 m) and its walkway removed (both jetties, the glass promenade, its lamps, ladders and promenade waves); huts, loungers, palms, sandcastles and spawns moved in to fit.
- The House open flow: doorways widened to 4.4 m, glass partitions and low hop walls replaced by open archways, furniture cleared from every opening (kitchen island, dining table, armchair, hop sideboards removed).
- Menus: red accent becomes neon pink everywhere in the menus (in-game danger reds stay red). Menu music rotates between 3 dark trap tracks, a different one each time the game opens.
- Gun list cut to 12: FAMAS, AUG, SCAR-H, Shotty Horror, Uzi, P90 and Sting removed completely, and the Kar98 swapped for the Vanguard.
- Simpler still: reloads capped at 1.5 s (only the Rocket Launcher and Swarm were longer), hip fire halved on ARs/SMGs, instant swaps; shop grenades moved onto E, wall building and the Sentry removed, stamina removed (free double jump); free for all is straight kills; small-map weapon limits and Snipers only mode removed (the four extra snipers kept in code, unused).
- The Mansion opened up for fast movement: every inside glass wall replaced by an open archway, inside doorways widened to 4.4 m, furniture and wall decor cleared from every doorway (master bed, guest room and dressing room re-laid out), hall of mirrors' mirrors moved from the floor onto the walls.
- Navy theme: every near-black background, border and shade in menus and HUD panels becomes navy.
- Back to hard and fast: all guns get the quickest SMG's ADS speed; reload button (R key, phone button, key binding) removed, guns reload only when empty; fists removed completely and replaced by the barbed-wire bat as the permanent 3rd slot (Rumble is bats only; the bat pickup is gone).
- Lagoon rebuilt as a Big (70 × 50 m) single rectangular deck with high boardwalks, stairs and bridges to the shop canopy.
- Club Night removed from the game completely (map, code, music, README).
- Collection mode removed from imok 1v1 (menu, code, README) to be rebuilt as a separate project; last version tagged `collection-v1`.

### 2026-11-23
- Gold Armour lethal removed from the game (shop armour, plates and Gold Grenade unchanged).
- New Collection mode on The Mansion (8 players, start with fists, collect stars, cash in at the shop); later the same day: 10 stars to win, going down costs 2, dying loses all, stars respawn 12+ m away, bots search only for what they've seen.
- Collection: 10 stars to win confirmed; the through-walls outline and minimap marker now start at 8 stars (was 4).

### 2026-11-22
- Bug fixes only: bot grenade aim, sentry splash through walls, bloom, melee on finishers, flamer accuracy, online sync.

### 2026-11-21
- Shadow pulled from the game (dev-only) and a Test Arena (`?test`) added for working on characters.
- Mansion: nothing over windows or glass ceilings.
- Sting aims straight through its iron sights; crossbow bolt small, thin, visible and sticks in what it hits.

### 2026-11-20
- Mansion: ball pit, jump-through windows, one-shot roof skylights, hot tubs, refurnished bedrooms, dirt bikes on garage racks with black walls, side lawns closed, porch pillars/fountain/hot tub tidy-ups, review fixes (bots use portals, one shop in the grand hall).
- Railed train head-on and Sky High chopper crush now blow the body to pieces.
- Weapon weight sets move speed. Low guardrails on every staircase.
- Ninja Stars removed. Clouds removed from every sky. Butterflies removed from every map.
- Knife (Arctic Chrome) replaces the sword; Swarm becomes a random pickup.
- New rifles SCAR-H "Crimson" and AUG "Shadow"; new finishes for SPAS-12, Shotty Horror, P90; polished triggers on all ARs.
- SMGs: iron sights only, fastest ADS. Pancake loses dust/rubble; finishers evenly split; Roast gets the Inferno fire; no white flash/sparks on finishers. Respawn block burst removed.
- Menu sounds (Kenney CC0). Boxing gloves on fists. Built walls 3 bricks high.
- Shadow character added (later pulled on the 21st). Lagoon sea fixed, all roofs walkable, ladders replaced by hop-ups.

### 2026-11-19
- Finishers cut to four (Pancake, Heartbreaker, Roast, Combat); finisher polish; harsh finisher sounds removed.
- Melee: fists 3 punches to down, bat/sword 2, speed boost with melee out; new fist swing/land and bat swing sounds; first-person fists.
- Snipers only mode, then 4 new snipers (Reaper, Titan .50, Vanguard, Phantom) exclusive to it; small-map weapon limits.
- New SFX volume slider; Weapons volume only for weapons.
- Railed: Goods Shed single stair, glass front, tool shelves; Engine Shed becomes a waiting room; locomotive removed.
- Club Night deep house music. No repeat spawns. Bot cover/peek tactics.
- Glass: thin, very see-through, no outline. Live TVs and departure boards.
- Street Life small houses get interiors. The House study desk removed, bath, race car.
- New map: The Mansion (Biggest). Throne-room crown scene removed; results screen becomes a scorecard. First-person camera option. No glass in red-dot/holo sights.

### 2026-11-18
- Menu: map size groups, Random last, Quick start; pickers become one box of small pictures with Random; Street Life selected on open; character box matches map box.
- Street Life clean-up (2 vans, picket fence), then facing buildings, four roof-deck houses, white lantern lamps.
- Characters removed: Angel, Ice Maiden, Xero, Pyro, Blaze, Thor, Blocky, Blink. All character abilities removed; all same speed.
- Crossbow fast and accurate; every weapon breaks things. Hot potato and Ice sculpture removed; finisher throws never pass through solid things; finishers can't be interrupted.
- 2v2 gets Normal/Simple rules. Fists always the 3rd slot. Weapon balance pass (AKM long-range).
- The House rebuilt (glass partitions, colour-themed rooms, straight wide stairs, destructible furniture). Backyard rebuilt (sunken pool, sunken trampolines, picket fence).
- Shop becomes a lucky dip. Standard map sizes. Sky High tweaks. Beach Please huts, classy Tiki Bar, shop inside it.
- Free for all: 8 players back; timed matches. In-game look goes monochrome. Home icon removed. Throws land on the crosshair.
- Crusty recoloured (purple hair, green suit). Easy bots much gentler. Arena portals. Remastered gun sounds. Bat pickup for Rumble; Neon Runners speed shoes; pickups wait 10 s.

### 2026-11-17
- Menus go monochrome (copied from the Unity version). Kar98 black-frame model back.
- New options: Weapons volume, key rebinding, FOV, brightness, crosshair, hit sound/hitmarker toggles, kill commentary toggle, reset; Auto frame rate.
- Every map available in every mode. Revenge-hunting bots no longer blind to others.
- New map: Club Night.

### 2026-11-11
- Character motion upgrade; Beach Please single straight walkway, waves; Lagoon rogue waves, rope rails, Man Down into the water.
- Downed smoke faint dark red; no revive effects. M4 laser and light removed. Near-miss sound only on very close misses.
- Sky High: buildings with opening glass doors, chopper landing crush, chopper sound. Bots see through glass and play more human.
- Realistic finish rolled out to all guns; Kar98 black frame (reverted, then back on the 17th). Stim removed.
- Run speed +25% then -10%; players and bots share one speed. Loadout preview bigger and studio-lit with 1–10 ratings.
- Extreme bots added (later removed). Cars blow up on 3rd shot. Gong round start. Minimap zoomed out. Different spawns each round. Bots pick range-appropriate guns.

### 2026-11-10
- 1v1 map list trimmed, then Small Arena removed. 1v1 spawns face away from the opponent.
- Realistic gun models; M4 premium finish. Sky High glass balustrade is the only edge barrier. Arena colours toned down.

### 2026-11-09
- Each secondary gets its own ADS view. Auto weapon switch removed.
- Beach Please: fishing boat gone, jetties become a long glass promenade.
- New AKM, M4 and FAMAS sounds. Explosive barrels go off from one hit. Mines never float.
- Arena always last in the map list. Back/forward buttons same size side by side. LMG renamed Fireblade; class tags on gun cards. Menu fits the screen.

### 2026-11-08
- Shooting a mine sets it off. Beach Please made simple and premium (glass pavilions, big Tiki Bar). Cinematic map titles.
- Red spray hit effect replaces coloured blocks. Shop grenades show a throw arc.
- Glass shatters into tiny shards; upright glass breaks with one bullet, roof glass stays tougher.
- Railed Engine Shed glass front and lit signs. Loadout preview spins in 3D.
- New secondaries: UMP, Sting, Swarm.

### 2026-11-07
- Arena becomes a floodlit night stadium; ramps doubled in height.
- Throw arc ends in a small landing dot. Visible sword swing. Character pictures rendered from the in-game models. HQ menu map pictures.
- Lagoon rebuilt clean (decks cleared, 2 crossovers). Loadout Showcase layout.

### 2026-11-06
- Lagoon Tripo models. Railed container glass. Map title card before round 1.
- Xero red with eye flames; glow features for other characters (Xero later removed).
- FAMAS full-auto. Toy Town removed. Bots hold a grudge; kill call-outs.
- Street Life trees outside the fence.

### 2026-11-05
- Shotty Horror (double barrel) replaces AA-12; Thumper out. Vector and P90 added. Sentry and Flamethrower shop items.
- Railed: half-glass roofs, trees outside the fence, real lit tunnels, chain-link fence.
- Menu becomes 3 full-width screens. Characters hold their real guns. Keyboard E = lethal.
- New explosions; damage numbers halved; no in-game health bars. Character menu order set. Lagoon split into 2 pavilions with evening lights.
- New characters: Dracula (later Dracz), Spaceman (later Spacebot), Lil Pink.

### 2026-11-04
- Clips only at game end. New M4 sound. Random default for all weapons; lethals under secondaries; flash/stun 1 s.
- Street Life simplified to 2 buildings (hospital and home), white ladders replace hop-ups, Tripo trees, cars and furniture; black Lambo.
- Countdown smaller and red. Characters levelled to the same height. Crouch is a ready-to-fire kneel.
- Railed rebuilt small with the Tripo train. Vending machine shop with Gold Grenade first; Health/Stamina out. Pancake weighted double (since reversed).

### 2026-11-03
- ARs/SMGs faster with lighter hits and bigger mags. 1v1 moves into Players. Shootable mines. Brick walls easy to shoot down; bot teammates same level as enemies.

### 2026-11-02
- Aiming dots halved; red-dot glow ring removed.

### 2026-11-01
- 1v1 mode (Simple/Normal); Sky High and Lagoon added. Map tiles below the option rows. Sky Islands removed.

### 2026-10-31
- Safety checks and GitHub Actions publishing added. Snipers to the bottom of primaries, M4 first. Dragon Sword model.
- Sliders 0–10 / 10% steps. One shop per map near the middle. Simple 1v1s. The owner's phone HUD becomes the default. Boxing-guard fists.

### 2026-10-30
- Shotguns only one-shot at point blank (else max 75%). Arena added. Snipers fire from the hip. Random character tile. "Eliminated" shows as soon as a finisher starts. Rumble fists only.

### 2026-10-29
- Detailed real-gun models (MP5 style on every gun); .44 Magnum removed; red dot designs per gun. Playtime map added (later removed).

### 2026-10-28
- Tripo models for all characters. Volt, Zip, Hook removed; Angel, Crusty, Wednesday, Anti Hero, Thor added; six renamed. Full-screen white menu (since monochrome).

### 2026-10-25 to 10-27
- FAMAS, SPAS-12, AA-12, Crossbow and others added. Fixed 60 Hz clock and peer-to-peer "Play a friend" online play.
- Beach Please opened up; ladder climbing animation; bots reach everywhere; explosive drums on every map; character models rebuilt.
- Menu split into Lobby and Loadout.

### 2026-10-18 to 10-23
- Game created as Block Rush, renamed imok 1v1. Duels, Rumble, 2v2, free for all; 10 hidden bot styles.
- Finishers, characters and skins; shops; stamina; ElevenLabs sounds; dark trap menu music.
- Maps renamed Street Life, Railed and Beach Please; Rail Yard and Wreck Cove built. Phone controls, HUD editor, performance modes. Sprinting removed.
