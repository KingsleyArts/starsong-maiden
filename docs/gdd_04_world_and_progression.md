# World and progression

Progress is gated by act and follows one fixed order: no branching, no free-order dungeons.

## Act gating rules
1. Only abilities from a previous act can gate progress. An ability earned in the current act cannot gate anything in that act.
2. Abilities gate the way to each dungeon. Each dungeon also needs an entry key found in the overworld, and Zelda-style small keys and a boss key apply inside.
3. The Heart Observatory's entry key drops from the Storm Spire, so the Stag is always freed before Flora.
4. Armor, the claw hand (outside the Workshop) and other passives never gate the main path.
5. Abilities arrive at the end of their outpost when the beast is freed, so a dungeon never uses its own ability. The one exception is the claw hand, a Zelda-style item found mid-Workshop. It can gate locks only in the rest of the Workshop. Rhea keeps it for combat and movement everywhere afterwards, but outside the Workshop it never gates anything.

## Fixed order
| Act | Dungeon (beast)                          | Region          | Reward        | Gated by (previous acts only)      |
| --- | --- | --- | --- | --- |
| 1   | Ember Forge (Ember Boar)           | West            | Flame Arrow   | Base kit, plus entry key           |
| 2   | Gale Tower (Gale Falcon)           | East            | Gust Step     | Flame Arrow, plus entry key        |
| 2   | Stone Quarry (Stone Tortoise)       | Southeast       | Quake Strike  | Flame Arrow only, plus entry key   |
| 3   | Frost Hall (Frost Lynx)           | North highlands | Rime Bolt     | Acts 1 and 2 abilities, plus key   |
| 3   | Tide Dam (Tide Serpent)          | South lowlands  | Current Call  | Acts 1 and 2 abilities, plus key   |
| 4   | Warden's Workshop (required, small)      | Lake shore      | Claw hand     | Act 3 abilities, plus entry key    |
| 4   | Storm Spire (Storm Stag)           | Northwest hills | Storm Lance    | Act 3 abilities, plus entry key    |
| 4   | Heart Observatory (Mother Flora)         | Lake island     | The festival  | Both Act 3 abilities, plus key from the Stag |

The Stone Quarry has an entry route that does not use the Fallen Bridge it rebuilds [open: route to define in the planning tool]. The Frost Hall has its own main route into the North highlands. The Old Mine opens the highland pass, an optional shortcut between the highlands and Lantern Village, so skipping it only costs travel time. The Storm Spire stays sealed until Act 4. The map is not locked, so regions can move.

## The valley
The six outposts ring the valley's edge, each in the region its element's weather enters from, with the Heart Observatory at the centre on the lake island.

| Region                          | Contents                                                | Act                    |
| --- | --- | --- |
| Lantern Village (south center)  | Home, festival hub, hub stalls, lantern shrines         | 1                      |
| Northwest hills                 | Storm Spire (sealed until Act 4)                  | 4                      |
| West                            | Thorn Orchard, Ember Forge                        | 1                      |
| East                            | Windmill Village, Gale Tower                      | 2                      |
| Southeast                       | Fallen Bridge, Stone Quarry                        | 2                      |
| North highlands                 | Old Mine (optional), Frost Hall                  | Old Mine 2, Frost 3    |
| South lowlands                  | Flooded Mill (optional), Tide Dam               | Mill 3, Tide 3         |
| Central lake                    | Warden's Workshop (shore), Heart Observatory (island)   | 4                      |

The map painting is a planning reference only. The playable overworld should be smaller than it suggests.

## Travel and wayfinding
- Lantern shrines give quick travel and respawn, so backtracking with new abilities stays fun.
- Wayfinding is in-world: the warden or villagers point toward the next goal, and landmarks mark the way. There are no UI objective markers.
- The Ferry Relay reopens after the first dungeon is cleared, as a time-passage gate and not as a fix by the Ember Boar. It connects the Flooded Mill and the Tide Dam within the South lowlands, and it still works after Current Call lowers the river, because the road out opens beside it.

## Festival hub buildup
Freeing a guardian changes Lantern Village: a festival element returns, villagers arrive, and new hub services open. [suggested] payoffs:
| Step | Guardian       | Hub payoff                                                                                           |
| --- | --- | --- |
| 1    | Ember Boar     | Hearths and cooking stalls return, a first villager arrives and villager requests begin             |
| 2    | Gale Falcon    | Banners, wind chimes and music return, the mills restart and flour reaches the hub, Windmill villagers arrive |
| 3    | Stone Tortoise | A festival stage goes up, the Fallen Bridge is rebuilt, Southeast villagers arrive                   |
| 4    | Frost Lynx     | Ice lanterns and sculptures appear, highland villagers come down with a shrine keeper, and shrine blessings last longer     |
| 5    | Tide Serpent   | The river drops and the road out reopens, outside guests arrive, the hub is at its fullest           |
| 6    | Storm Stag     | Lanterns are in place but dark, then lit by the stag's lightning at the ending                       |

## Planning tool
The Zelda-like planning tool handles dungeon layouts with small and boss keys, the overworld, the lock and key system for abilities and items, and collectible placement. It checks the fixed path for softlocks:
1. Every dungeon is reachable with only the base kit, previous-act abilities and entry keys the player can already hold.
2. No key is behind the reward of its own dungeon, or behind a current-act ability.
3. The Stone Quarry is reachable without the Fallen Bridge.
4. Optional dungeons are reachable from their act and can be skipped. The Frost Hall is reachable without the Old Mine's highland pass.
5. Armor, the claw hand (outside the Workshop) and passives never gate the main path.
6. Every puzzle can be solved with an empty energy bar.
7. Quick travel exists wherever backtracking is needed.
