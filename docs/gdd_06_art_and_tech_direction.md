# Art and tech direction

The game is built in 3D with a modern 3D anime look, seen from a top-down camera with gentle perspective. The engine is Unreal. Combat feel and the first hour are tested there. Phaser is used only for dungeon flow, ability gates and softlock checks.

## Art
- Rhea and Flora are redesigned as new assets for current 3D anime quality. The previous collaborator is not involved, and no old assets or pipelines are assumed.
- Element colors: lightning yellow, fire orange, wind pale green, earth brown, ice blue, water teal. These drive Rhea's outfit, the Sentinels and the outpost tints.
- Outposts: each takes its look from its beast's home, with shared Heart-machine parts and element tints. The Heart Observatory is the one true observatory and has its own look.

## Tech
| Stage      | Tool                                              | Purpose                                                  |
| --- | --- | --- |
| Planning   | Zelda-like planning tool                          | Room layouts, keys, element gates, softlock checks       |
| Greybox    | Phaser                                            | Dungeon flow, ability gates, softlock checks only        |
| Production | Unreal                                            | 3D characters, shaders, combat feel, final dungeons      |
| Characters | Blender with Auto-Rig Pro, Maya for weight paint  | Rhea, beasts, Sentinels, armor pieces                    |
| Shaders    | Color mask or gradient map                        | Element outfit colors and palette variants               |
