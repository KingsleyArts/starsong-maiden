# Core gameplay

The core loop is: explore the valley, clear an outpost, free its beast, gain its element ability, then use that ability to fix the world, change the hub and reach new areas.

## Rhea's base kit
| Input        | Action                            | Notes                                                              |
| --- | --- | --- |
| Halberd      | Melee combo with reach            | Main damage source; final hit staggers; fills the energy bar       |
| Shield       | Block and parry                   | A successful parry fills the energy bar. It does not change later  |
| Bow          | Ranged shot                       | Carries Flame Arrow once unlocked                                  |
| Dodge        | Short dash with recovery frames   | The Legs armor lengthens it                                        |
| Element swap | Cycle the active element          | Changes outfit color and the active ability only                   |
| Claw hand    | Enchanted claw on a chain         | From the Workshop in Act 4. Movement, grabs and attacks. Free: no energy cost, short cooldown. Kept for good; gates only locks inside the Workshop |

## Health, energy and healing
- Energy: one fixed bar of a few segments. Each element ability spends one or two segments in combat. The bar fills mainly from landing halberd hits and successful parries. Small energy drops come from enemies and breakables, like heart drops; the drop rate is a tuning value tested in the Ember Forge slice, and can go to zero if it undermines melee. There are no carryable energy refills: snacks are the only refill Rhea carries. Puzzle and overworld use of abilities is free, so an empty bar can never strand the player.
- Health: the bar grows by one segment each time a guardian is freed. Optional collectibles add a few extra segments. Armor damage reduction stacks on top.
- Healing: festival snacks with a carry limit. Hub stalls (the cooking stalls return with the first guardian) and lantern shrines refill them, and small heart drops come from enemies. Villager requests (from the first villager, after the Ember Boar) and the trading game can raise the carry limit.
- Shrine offerings: at the shrine of any freed guardian, Rhea can leave one snack as an offering for one temporary blessing. Blessings: faster energy gain, damage reduction, and a beast-specific blessing by element. The blessings are temporary, so permanent power comes only from freeing guardians (health segments) and from exploration (armor and health collectibles). Once the Frost Lynx is freed, a highland shrine keeper makes blessings last longer.
- Damage values: set in tuning.

## Element abilities
Each beast grants one active ability that works in combat, in puzzles and in the overworld, in the style of Mega Man X weapon unlocks. Abilities are active-only: passive upgrades come only from the exploration set (armor and similar rewards).

| Beast          | Element   | Ability      | Combat use                                        | Puzzle and world use                                       |
| --- | --- | --- | --- | --- |
| Ember Boar     | Fire      | Flame Arrow  | Fire arrows                                       | Burns brambles, lights braziers                            |
| Gale Falcon    | Wind      | Gust Step    | Dash attack that damages or staggers enemies      | Dashes across gaps, turns fans                             |
| Stone Tortoise | Earth     | Quake Strike | Ground slam with a stagger area                   | Breaks cracked walls, raises pillars                       |
| Frost Lynx     | Ice       | Rime Bolt    | Freezes enemies so they can be shattered          | Freezes water into platforms                               |
| Tide Serpent   | Water     | Current Call | Pushes or pulls enemies, makes wet ground         | Raises and lowers water, pushes floating objects           |
| Storm Stag     | Lightning | Storm Lance   | Offensive lightning                               | Powers machines, charges conductors, lights the lanterns   |

There is no general weakness chain. A beast has a weakness only where a specific mechanic is required to beat it, and boss design follows from that.

## Outfit colors
Rhea's outfit changes color with the active element. It is built as a color mask or gradient map shader, so each element is a material setting, not a separate texture set.

## Exploration set (armor)
Four armor pieces are exploration rewards. Each adds one passive buff. None are required to finish the game, and none gate progress.

| Piece | Buff (draft)                                | Source                                                   |
| --- | --- | --- |
| Helm  | Each ability costs one fewer energy segment, to a minimum of one | Tanuki hide-and-seek: three finds in Acts 2, 3 and 4; the third gives the Helm |
| Legs  | Longer dodge                                | Old Mine (optional dungeon, from Act 2)                  |
| Body  | Damage reduction                            | Flooded Mill (optional dungeon, from Act 3)              |
| Arms  | Faster halberd combo                        | Villager trading game: one long chain, final trade       |

The armor pieces are modular meshes on Rhea's rig, built the same way as the avatar outfit pieces.
