STARSONG MAIDEN GDD (REVISED DRAFT)
Revised Dec 13, 2026 from the Dec 2, 2026 first draft · Kingsley

This draft applies the decisions recorded in reviews/DECISIONS.md and the Dec 13, 2026 review fixes. The original gdd.txt is unchanged. Items marked [open] are still undecided, [tool] means the planning tool decides it, and [suggested] marks wording the assistant added to fill a gap for you to confirm.

==================================================
OVERVIEW
==================================================

Starsong Maiden is an old-school Zelda-like action adventure: a magical girl frees the valley's elemental beasts, one outpost at a time, so her home's lantern festival can happen. The focus is satisfying combat, good-looking 3D anime art, and a simple story told through what the player can do.

Pitch: Rhea comes home for the lantern festival, but the storm stag never arrives and the river cuts off the only road out. Someone has restarted the valley's old Heart Observatory, and its six outposts are pulling storms in instead of guiding them past.

Pillars
1. Satisfying combat. Halberd, shield and bow, with every element ability usable in a fight.
2. Progress through ability. The story moves when Rhea can do something new. Each new ability's first use fixes something that changes the festival hub, so no authored scene is needed per ability. The Storm Stag is the one exception: its fix is the ending, when it lights the lanterns.
3. A valley worth saving. Each village has its own trouble, two characters worth revisiting, and a visible fix.
4. Readable anime style. Rhea's outfit color shows the active element at a glance. The outfit shader is proven in the 3D slice before it is relied on.

Protected features (never cut): the dungeon and boss loop, combat and abilities, the festival hub buildup, and the warden friendship.

| Item     | Target                                                                                          |
| Genre    | Top-down action adventure (Zelda-like), Mega Man X-style ability unlocks                         |
| Rating   | SFW                                                                                              |
| Platform | PC (Steam) first: controller-first input, Steam Deck support, a demo and wishlist plan, and a localization plan |
| Length   | 8 to 12 hours (estimate, to re-confirm after the map is placed in the planning tool) [open]      |
| Scope    | 6 beast outposts, the Heart Observatory and 1 required small dungeon, plus 2 optional armor dungeons: 10 dungeons, 8 required |
| Team     | Solo dev, plus a writing collaborator committed through the project                              |

Audience and positioning
A crossover audience of Zelda-like action fans and anime fans. The anime art and magic lead the trailer and store page, with the dungeon loop as the substance behind them.

==================================================
STORY
==================================================

The story is a friendship between Rhea and the valley's warden, told across one festival season. It ends at the lantern festival, with the roads open and the people Rhea helped able to attend.

Setting: a fantasy valley where magic exists but few people can cast. Beasts tied to the elements keep the weather in balance. The old Heart Observatory on the lake island once guided storms past the valley. Its builders set six outposts into the beasts' homes around the valley's edge, each catching its element's weather where it enters, and the Heart steered them all by reading the stars [suggested: this reading is the "starsong" of the title].

Premise: Rhea comes home for the lantern festival. Traditionally the storm stag's first lightning strike lights the lanterns, but this year it never comes. The storms cut the stag off, and then the river rises across the only road out. Rhea starts by fixing the nearest outpost to clear the way. The central lake and its lotus are visible from the first act, and villagers mention the guardian who sleeps there.

The conflict: the warden restarted the Heart Observatory, and its outposts woke with it. She grew up with Rhea and had good reason: another bad winter would cut off the outlying villages. She knows how to start the machines but cannot cast the spells needed to guide them. Rhea can. She does not know the beasts are suffering. Rhea tells her. Shutting the machines down frees the beasts but leaves the villages exposed, so Rhea sets out to put them right. The player learns the warden is behind it at the end of Act 2. Once she knows, she sides with Rhea and tries to shut the Heart down, but it rejects her signals: it was built to hold the weather back, and it will not stand down while it judges the valley still needs it. To force a shutdown she needs her tools, which are locked in her Workshop.

Characters
| Character          | Role                                                                                                         |
| Rhea               | Player character. A spellcaster who hasn't been open about it at home. Halberd, shield and bow.              |
| The warden         | Rhea's childhood friend who stayed. Knows what every village needs and how the machines work. Name TBD.      |
| Mother Flora       | The valley's oldest beast, a lotus guardian in the central lake. Final boss.                                 |
| Elemental beasts   | Ember Boar, Gale Falcon, Stone Tortoise, Frost Lynx, Tide Serpent, Storm Stag (placeholder names). Victims, not villains. In the boss fights the outpost's machine drives the beast, so the fight breaks the machine's hold. |
| Village characters | Two per village, who arrive at the hub as each guardian is freed, worth coming back to as the valley recovers. |

Act beats
1. Act 1: Rhea frees the ember boar and uses her magic openly at home for the first time. Clearing the first dungeon marks time passing, and the ferry reopens.
2. Act 2: the gale falcon, then the stone tortoise. The act ends with the truth about the warden coming out.
3. Act 3: the frost lynx, then the tide serpent. Once the tide serpent is freed, Rhea's first Current Call lowers the river and reopens the road out.
4. Act 4: the Warden's Workshop, then the storm stag, then the Heart Observatory. In the final fight the warden works the Heart's controls to force the shutdown while Rhea fights. The Heart resists by drawing harder on Flora, the overload is an accident neither of them intended, and Rhea and the warden shut it down together and restore Mother Flora.

Ending: the freed storm stag lights the lanterns at the festival.

Open story questions
[ ] Why has Rhea kept her magic quiet at home?
[ ] How the ending answers the warden's worry about winter [open, deferred]
[ ] The warden's name and the valley's name

==================================================
CORE GAMEPLAY
==================================================

The core loop is: explore the valley, clear an outpost, free its beast, gain its element ability, then use that ability to fix the world, change the hub and reach new areas.

Rhea's base kit
| Input        | Action                            | Notes                                                              |
| Halberd      | Melee combo with reach            | Main damage source; final hit staggers; fills the energy bar       |
| Shield       | Block and parry                   | A successful parry fills the energy bar. It does not change later  |
| Bow          | Ranged shot                       | Carries Flame Arrow once unlocked                                  |
| Dodge        | Short dash with recovery frames   | The Legs armor lengthens it                                        |
| Element swap | Cycle the active element          | Changes outfit color and the active ability only                   |
| Claw hand    | Enchanted claw on a chain         | From the Workshop in Act 4. Movement, grabs and attacks. Free: no energy cost, short cooldown. Kept for good; gates only locks inside the Workshop |

Health, energy and healing
- Energy: one fixed bar of a few segments. Each element ability spends one or two segments in combat. The bar fills mainly from landing halberd hits and successful parries. Small energy drops come from enemies and breakables, like heart drops; the drop rate is a tuning value tested in the Ember Forge slice, and can go to zero if it undermines melee. There are no carryable energy refills: snacks are the only refill Rhea carries. Puzzle and overworld use of abilities is free, so an empty bar can never strand the player.
- Health: the bar grows by one segment each time a guardian is freed. Optional collectibles add a few extra segments. Armor damage reduction stacks on top.
- Healing: festival snacks with a carry limit. Hub stalls (the cooking stalls return with the first guardian) and lantern shrines refill them, and small heart drops come from enemies. Villager requests (from the first villager, after the Ember Boar) and the trading game can raise the carry limit.
- Shrine offerings: at the shrine of any freed guardian, Rhea can leave one snack as an offering for one temporary blessing. Blessings: faster energy gain, damage reduction, and a beast-specific blessing by element. The blessings are temporary, so permanent power comes only from freeing guardians (health segments) and from exploration (armor and health collectibles). Once the Frost Lynx is freed, a highland shrine keeper makes blessings last longer.
- Damage values: set in tuning.

Element abilities
Each beast grants one active ability that works in combat, in puzzles and in the overworld, in the style of Mega Man X weapon unlocks. Abilities are active-only: passive upgrades come only from the exploration set (armor and similar rewards).

| Beast          | Element   | Ability      | Combat use                                        | Puzzle and world use                                       |
| Ember Boar     | Fire      | Flame Arrow  | Fire arrows                                       | Burns brambles, lights braziers                            |
| Gale Falcon    | Wind      | Gust Step    | Dash attack that damages or staggers enemies      | Dashes across gaps, turns fans                             |
| Stone Tortoise | Earth     | Quake Strike | Ground slam with a stagger area                   | Breaks cracked walls, raises pillars                       |
| Frost Lynx     | Ice       | Rime Bolt    | Freezes enemies so they can be shattered          | Freezes water into platforms                               |
| Tide Serpent   | Water     | Current Call | Pushes or pulls enemies, makes wet ground         | Raises and lowers water, pushes floating objects           |
| Storm Stag     | Lightning | Storm Lance   | Offensive lightning                               | Powers machines, charges conductors, lights the lanterns   |

There is no general weakness chain. A beast has a weakness only where a specific mechanic is required to beat it, and boss design follows from that.

Outfit colors
Rhea's outfit changes color with the active element. It is built as a color mask or gradient map shader, so each element is a material setting, not a separate texture set.

Exploration set (armor)
Four armor pieces are exploration rewards. Each adds one passive buff. None are required to finish the game, and none gate progress.

| Piece | Buff (draft)                                | Source                                                   |
| Helm  | Each ability costs one fewer energy segment, to a minimum of one | Tanuki hide-and-seek: three finds in Acts 2, 3 and 4; the third gives the Helm |
| Legs  | Longer dodge                                | Old Mine (optional dungeon, from Act 2)                  |
| Body  | Damage reduction                            | Flooded Mill (optional dungeon, from Act 3)              |
| Arms  | Faster halberd combo                        | Villager trading game: one long chain, final trade       |

The armor pieces are modular meshes on Rhea's rig, built the same way as the avatar outfit pieces.

==================================================
WORLD AND PROGRESSION
==================================================

Progress is gated by act and follows one fixed order: no branching, no free-order dungeons.

Act gating rules
1. Only abilities from a previous act can gate progress. An ability earned in the current act cannot gate anything in that act.
2. Abilities gate the way to each dungeon. Each dungeon also needs an entry key found in the overworld, and Zelda-style small keys and a boss key apply inside.
3. The Heart Observatory's entry key drops from the Storm Spire, so the Stag is always freed before Flora.
4. Armor, the claw hand (outside the Workshop) and other passives never gate the main path.
5. Abilities arrive at the end of their outpost when the beast is freed, so a dungeon never uses its own ability. The one exception is the claw hand, a Zelda-style item found mid-Workshop. It can gate locks only in the rest of the Workshop. Rhea keeps it for combat and movement everywhere afterwards, but outside the Workshop it never gates anything.

Fixed order
| Act | Dungeon (beast)                          | Region          | Reward        | Gated by (previous acts only)      |
| 1   | Ember Forge (Ember Boar)           | West            | Flame Arrow   | Base kit, plus entry key           |
| 2   | Gale Tower (Gale Falcon)           | East            | Gust Step     | Flame Arrow, plus entry key        |
| 2   | Stone Quarry (Stone Tortoise)       | Southeast       | Quake Strike  | Flame Arrow only, plus entry key   |
| 3   | Frost Hall (Frost Lynx)           | North highlands | Rime Bolt     | Acts 1 and 2 abilities, plus key   |
| 3   | Tide Dam (Tide Serpent)          | South lowlands  | Current Call  | Acts 1 and 2 abilities, plus key   |
| 4   | Warden's Workshop (required, small)      | Lake shore      | Claw hand     | Act 3 abilities, plus entry key    |
| 4   | Storm Spire (Storm Stag)           | Northwest hills | Storm Lance    | Act 3 abilities, plus entry key    |
| 4   | Heart Observatory (Mother Flora)         | Lake island     | The festival  | Both Act 3 abilities, plus key from the Stag |

The Stone Quarry has an entry route that does not use the Fallen Bridge it rebuilds [open: route to define in the planning tool]. The Frost Hall has its own main route into the North highlands. The Old Mine opens the highland pass, an optional shortcut between the highlands and Lantern Village, so skipping it only costs travel time. The Storm Spire stays sealed until Act 4. The map is not locked, so regions can move.

The valley
The six outposts ring the valley's edge, each in the region its element's weather enters from, with the Heart Observatory at the centre on the lake island.

| Region                          | Contents                                                | Act                    |
| Lantern Village (south center)  | Home, festival hub, hub stalls, lantern shrines         | 1                      |
| Northwest hills                 | Storm Spire (sealed until Act 4)                  | 4                      |
| West                            | Thorn Orchard, Ember Forge                        | 1                      |
| East                            | Windmill Village, Gale Tower                      | 2                      |
| Southeast                       | Fallen Bridge, Stone Quarry                        | 2                      |
| North highlands                 | Old Mine (optional), Frost Hall                  | Old Mine 2, Frost 3    |
| South lowlands                  | Flooded Mill (optional), Tide Dam               | Mill 3, Tide 3         |
| Central lake                    | Warden's Workshop (shore), Heart Observatory (island)   | 4                      |

The map painting is a planning reference only. The playable overworld should be smaller than it suggests.

Travel and wayfinding
- Lantern shrines give quick travel and respawn, so backtracking with new abilities stays fun.
- Wayfinding is in-world: the warden or villagers point toward the next goal, and landmarks mark the way. There are no UI objective markers.
- The Ferry Relay reopens after the first dungeon is cleared, as a time-passage gate and not as a fix by the Ember Boar. It connects the Flooded Mill and the Tide Dam within the South lowlands, and it still works after Current Call lowers the river, because the road out opens beside it.

Festival hub buildup
Freeing a guardian changes Lantern Village: a festival element returns, villagers arrive, and new hub services open. [suggested] payoffs:
| Step | Guardian       | Hub payoff                                                                                           |
| 1    | Ember Boar     | Hearths and cooking stalls return, a first villager arrives and villager requests begin             |
| 2    | Gale Falcon    | Banners, wind chimes and music return, the mills restart and flour reaches the hub, Windmill villagers arrive |
| 3    | Stone Tortoise | A festival stage goes up, the Fallen Bridge is rebuilt, Southeast villagers arrive                   |
| 4    | Frost Lynx     | Ice lanterns and sculptures appear, highland villagers come down with a shrine keeper, and shrine blessings last longer     |
| 5    | Tide Serpent   | The river drops and the road out reopens, outside guests arrive, the hub is at its fullest           |
| 6    | Storm Stag     | Lanterns are in place but dark, then lit by the stag's lightning at the ending                       |

Planning tool
The Zelda-like planning tool handles dungeon layouts with small and boss keys, the overworld, the lock and key system for abilities and items, and collectible placement. It checks the fixed path for softlocks:
1. Every dungeon is reachable with only the base kit, previous-act abilities and entry keys the player can already hold.
2. No key is behind the reward of its own dungeon, or behind a current-act ability.
3. The Stone Quarry is reachable without the Fallen Bridge.
4. Optional dungeons are reachable from their act and can be skipped. The Frost Hall is reachable without the Old Mine's highland pass.
5. Armor, the claw hand (outside the Workshop) and passives never gate the main path.
6. Every puzzle can be solved with an empty energy bar.
7. Quick travel exists wherever backtracking is needed.

==================================================
DUNGEONS AND BOSSES
==================================================

The game has 10 dungeons: 6 beast outposts and the Heart Observatory with full boss fights, the required Warden's Workshop, and 2 optional armor dungeons with mini-bosses. All names are placeholders.

| #  | Act | Dungeon                             | Mini-boss                | Boss           | Reward       | World fix                                   |
| 1  | 1   | Ember Forge                   | Sentinel (fire)          | Ember Boar     | Flame Arrow  | First Flame Arrow burns the Thorn Orchard brambles and relights the hearths |
| 2  | 2   | Gale Tower                    | Sentinel (wind)          | Gale Falcon    | Gust Step    | First Gust Step turns the mill fans and restarts the Windmill Village mills         |
| 3  | 2   | Old Mine (optional, small)          | Crystal Golem            | None           | Legs armor   | Opens the highland pass, a shortcut to the hub |
| 4  | 2   | Stone Quarry                   | Sentinel (earth)         | Stone Tortoise | Quake Strike | First Quake Strike raises the pillars that rebuild the Fallen Bridge                  |
| 5  | 3   | Frost Hall                   | Sentinel (ice)           | Frost Lynx     | Rime Bolt    | First Rime Bolt freezes the highland falls into an ice path, so the highland villagers can come down                 |
| 6  | 3   | Flooded Mill (optional, small)      | Mudshell Crab            | None           | Body armor   | Drains the paper mill: extra paper lanterns line the river and the hub (the main lanterns don't depend on it) |
| 7  | 3   | Tide Dam                    | Sentinel (water)         | Tide Serpent   | Current Call | First Current Call lowers the river and reopens the road out   |
| 8  | 4   | Warden's Workshop (required, small) | Runaway machine guardian | None           | Claw hand    | Gives the warden her tools back             |
| 9  | 4   | Storm Spire                   | Sentinel (lightning)     | Storm Stag     | Storm Lance   | None: the stag lights the lanterns at the ending          |
| 10 | 4   | Heart Observatory                   | Sentinel group fight     | Mother Flora   | Ending       | The festival                                |

Only the Heart Observatory is a true observatory. The six outposts are its machines, built into each beast's home, so they share its parts and its Sentinels. Each outpost is built around its own puzzle or traversal mechanic, tied to its beast's element.

World fixes follow Pillar 2. For the six outposts, the fix is Rhea's first use of the new ability, just after the beast is freed, so each ability is taught where it matters. The Storm Stag is the exception: its fix is the ending. The optional dungeons, the Workshop and the Heart Observatory apply their fix when cleared.

Sentinel group fight
All six Sentinels return as the Heart Observatory's mini-boss. They share one health pool and tag in and out to fight Rhea directly, while the others give cover fire to support the active one.

Mother Flora
Flora is the valley's oldest beast, a lotus guardian sleeping in the central lake who keeps the other beasts in balance. The Heart Observatory was first built to work alongside her. When the warden restarted it, the Heart began drawing its power through Flora, and through the outposts that corruption pulls the other beasts in.
- Phase 1: Rhea fights corrupted Flora, who moves on tentacles, while the warden works the Heart's controls to force a shutdown. The Heart rejects the signal and drives Flora harder.
- Phase 2: the Heart overloads as it fights the shutdown, an accident neither Rhea nor the warden intended, and Flora takes her giant form. The fight uses every element Rhea has, and Rhea and the warden fix it together.
- Resolution: Flora is restored and the beasts are free.

Production notes
- All outpost mini-bosses share one Sentinel rig with element palette variants, using the same mask shader as Rhea's outfit. Each gets its own attack pattern and mechanic.
- Small dungeons get unique mini-bosses so they don't feel repetitive.
- Each outpost takes its look from its beast's home (forge, windmill tower, quarry, glacier hall, dam, storm peak), with shared Heart-machine parts so all six read as one system. Dungeons are built from a modular kit per element so rooms snap together.

==================================================
ART AND TECH DIRECTION
==================================================

The game is built in 3D with a modern 3D anime look, seen from a top-down camera with gentle perspective. The engine is Unreal. Combat feel and the first hour are tested there. Phaser is used only for dungeon flow, ability gates and softlock checks.

Art
- Rhea and Flora are redesigned as new assets for current 3D anime quality. The previous collaborator is not involved, and no old assets or pipelines are assumed.
- Element colors: lightning yellow, fire orange, wind pale green, earth brown, ice blue, water teal. These drive Rhea's outfit, the Sentinels and the outpost tints.
- Outposts: each takes its look from its beast's home, with shared Heart-machine parts and element tints. The Heart Observatory is the one true observatory and has its own look.

Tech
| Stage      | Tool                                              | Purpose                                                  |
| Planning   | Zelda-like planning tool                          | Room layouts, keys, element gates, softlock checks       |
| Greybox    | Phaser                                            | Dungeon flow, ability gates, softlock checks only        |
| Production | Unreal                                            | 3D characters, shaders, combat feel, final dungeons      |
| Characters | Blender with Auto-Rig Pro, Maya for weight paint  | Rhea, beasts, Sentinels, armor pieces                    |
| Shaders    | Color mask or gradient map                        | Element outfit colors and palette variants               |

==================================================
PRODUCTION PLAN
==================================================

No start date is set in this document. Weekly hours vary, so estimates use ranges. The writing collaborator is committed through the project.

Order of work
1. Update and test the planning tool for the fixed-order path, entry keys and boss keys.
2. Greybox dungeon flow and ability gates in Phaser, with the softlock checks.
3. Set up the Unreal project (the engine is decided), then redesign Rhea.
4. Write the verb-introduction plan for the five opening actions.
5. Build the Ember Forge as a vertical slice in Unreal.
6. Go/no-go gate: the slice passes a combat playtest and an art pipeline test (Rhea, one beast and the outfit shader at the target look).
7. Produce the remaining dungeons in act order.

Schedule: milestones ending in the gate, with duration ranges for each remaining act after it [open: to be written]. The release window is decided after the gate.

The writing collaborator can work on the story and each village's two characters during steps 1 to 4.

Scope cuts
The cut order is written after the schedule exists [open]. The protected features above are never cut. The cut buffer is optional content: the two optional dungeons, the tanuki and villager extras, and hub detail. The villager and armor content cost is priced after the slice.

Open design questions
Story questions are tracked only in the Story section.

[ ] The route into the Stone Quarry that does not use the Fallen Bridge
[ ] Whether Act 2, with two beasts and one optional dungeon, feels long enough (test in the slice)
[ ] Length re-estimate once the map is placed in the planning tool
[ ] The schedule and the cut order
