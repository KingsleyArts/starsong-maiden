# Decisions — issue list resolution

Recorded from the multiple-choice session. Issue IDs refer to `reviews/ISSUE-LIST.md`. The GDD itself (`gdd.txt`) has not been edited.

## Decided

| Issue(s) | Decision |
|---|---|
| A1 | Stone Observatory gets a separate entry route that does not use the Fallen Bridge it rebuilds. |
| A6/A7 | Armor rewards must not sit on mandatory content. Upgraded armor is for exploration. |
| A8–A10 | Fix the Ferry Relay geography text, and state whether the ferry still works after Tide lowers the river. |
| A14 | In-world wayfinding (the warden or villagers point toward goals, plus landmarks and lantern-shrine quick travel). No UI markers. |
| A15/A16 | Close the gating graph first, then recount dungeons per act and re-estimate length. |
| A11–A13 | Act 2 soft-steered order. **Superseded by the fixed order below.** |
| B1/B2 | Define a minimal health, damage, ability cost and key model on paper first. |
| C1–C4 | Add a schedule only. The scope and cut list are otherwise unchanged for now. |
| C5/D13 | The Warden's Workshop becomes a required story dungeon and leaves the cut list. |
| C5/D13 (Workshop reward) | The Workshop gives the warden her tools back and a **new item for the player: an enchanted claw hand on a chain**, used for movement and to grab and attack enemies. It arrives in Act 4, so it cannot gate Act 4 progress. The Legs armor moves out of the Workshop. |
| A6/A7 (armor methods) | Armor pieces use a mix of methods: **optional dungeons** (Old Mine, Flooded Mill), **tanuki hide-and-seek** across the map, and **villager requests** that work like the trading game in Link's Awakening. Which piece uses which method is not yet assigned. Hub collectibles were not chosen. |
| B1/B2 (ability limit) | A single **energy meter that charges from successful hits** (Mega Man inspired). Whether it also refills slowly over time is open. The Helm's "lower cost" now means a smaller energy cost. |
| B3 | **Abilities are active-only.** Passive upgrades come only from the exploration set (armor and other exploration rewards). Element swap changes only the active ability. Gust Step becomes a pure active dash, and the permanent longer dodge stays the Legs armor buff. |
| B4 | Storm Ward becomes an **offensive lightning** ability, arriving in Act 4. The shield stays a base block and parry with no upgrade. |
| B5 | Puzzle-focused abilities get combat **status effects**. Rime Bolt freezes enemies so they can be shattered, and Current Call pushes or pulls enemies and creates wet ground. |
| A11 / B7 | **The general weakness chain is dropped.** With a fixed order the player always has the same powers, so weaknesses become inference or A/B testing. A beast can have a weakness only where a specific mechanic is required to beat it. Boss design follows from this. |
| B8 | Abilities gate the way **to** each dungeon. Inside a dungeon, a typical Zelda small-key system applies. Whether a dungeon key must be found before entering a dungeon is undecided. |
| Claw hand | A **free base tool**: it uses no energy, with a short cooldown, and is separate from the element abilities. |
| C7 | Phaser is used only for dungeon flow, ability gates and softlock checks. Combat feel and the first hour are tested in the 3D engine. |
| C8–C10 | **Engine: Unreal**, chosen before Rhea is redesigned. (The assistant had suggested Unity; the user chose Unreal.) |
| C13 | The step 5 3D slice must pass a **combat playtest** and an **art pipeline test** (Rhea, one beast and the outfit shader at the target look) before production continues. A time limit and writer availability were not chosen. |
| C14 / C10 | **All assets are treated as new.** The previous collaborator is not involved, so the GDD does not need to state ownership of the old collaboration, the Sera pipeline, Anamnesis cosmology or the Blessed Company dependency. The check on reusing 4-year-old assets is dropped. |
| C9 / C11 / C15 | Resolved or moot: the engine is chosen before Rhea is redesigned, the art pipeline test covers the outfit shader, and element swap changes only the active ability and outfit color, so no per-element animation set is needed. |
| B1/B2 (puzzle use) | **Puzzle and overworld use of abilities is free.** Only combat use draws on the energy meter, so nobody can be stranded. |
| B4 (puzzle use) | Storm Ward (lightning) **powers machines**: it charges conductors and machines and lights the festival lanterns. |
| Act 4 order | **Workshop first, then the Storm Stag, then Flora.** This is the assistant's recommendation after the user asked why the order should be a choice. The claw hand cannot gate Act 4 progress. |
| C4–C6 | The cut order is written after the schedule exists. |
| D4 | The player learns the warden restarted the observatories at the **end of Act 2**, as in the GDD's act beat. |
| D9 | The boss fights are against **machine-controlled beasts**: the observatory's machine drives the beast, and the fight breaks the machine's hold. This matches the GDD's line that Flora's corruption pulls the other beasts in. |
| D3 | **Two characters per village**, as in the GDD's "one or two per village". This adds writing content, so the writer's capacity and the schedule need to cover it. |
| D10 (Flora) | How Mother Flora is introduced is deferred. |
| D8 / D10 (Anamnesis) / D12 / E3 / E4 / E5 / E7 | Covered or moot after the fixed order and hub buildup: the festival has no separate clock, the Anamnesis cosmology is not stated in the GDD, there is no six-order reveal to land, the hub buildup gives a motivation hook, the branch signposting is gone, in-world wayfinding covers dead routes, and villager requests give a reason to revisit. |
| D6 | How the ending resolves the warden's worry about winter is deferred. |
| E6 | **Each observatory is built around its own puzzle or traversal mechanic** (the beast's element), so layout and palette are only part of what changes. |
| F3 | The platform plan covers **controller-first input, Steam Deck support, a demo and wishlist plan, and a localization plan**. |
| F1/F2 | **Crossover audience** (Zelda-like action fans and anime fans). The **anime art and magic leads** the trailer and store page, with the dungeon loop as the substance behind it. |
| F4 | **Protected features, never cut:** the dungeon and boss loop, combat and abilities, the festival hub buildup, and the warden friendship. The cut buffer is therefore optional content: the Old Mine and Flooded Mill, tanuki and villager extras, and hub detail. |
| C2 | The scope line reads **required plus optional**: 10 dungeons, of which 8 are required (six beast observatories, the Workshop and the final observatory) and 2 are optional armor dungeons. |
| A9 | **The ferry still works after Tide lowers the river**, and the road out opens beside it. |
| B8 (entry key) | **Each dungeon needs an entry key** found in the overworld, in addition to the ability gates on the way. Zelda-style small keys apply inside. The entry keys themselves can only be gated by previous-act abilities. |
| B1 (health and energy) | **Adopted, replacing the user's earlier tank and heart-piece idea.** *Energy:* one fixed bar with a few segments, each ability spending one or two. It fills only from landing halberd hits and successful parries, with no energy items. Helm armor makes each ability spend one fewer segment. *Health:* the bar grows by one segment per guardian freed, with optional collectibles adding a few extra segments. Body armor damage reduction stacks on top. *Healing:* festival snacks with a carry limit, refilled at hub stalls (the Ember Boar's guardian brings the cooking stalls back) and at lantern shrines, plus small heart drops from enemies. Villager requests and the trading game can raise the carry limit. Lantern shrines also give quick travel and respawn. Damage values are left for tuning. |
| Shrine offerings | **Added by the user.** Rhea can leave **one snack** as an offering at the shrine of **any freed guardian** for **one temporary blessing**. The blessing is temporary so permanent power still comes only from exploration. The player trades healing for the blessing. Which blessings exist is not yet defined. |
| F6 | **Vary the architecture:** each observatory gets a distinct look. This costs more art than the GDD's "one architectural family" and affects the schedule and cut buffer. Whether the mini-boss Sentinel rig is still shared is not decided. |
| Optional dungeons | **Spread across acts:** one of the Old Mine and Flooded Mill is reachable from Act 2 (it needs only Flame Arrow) and the other from Act 3. Which is which is not yet chosen. |
| F7 | Keep Pillar 4 (outfit color shows the active element), and **prove the outfit shader in the 3D slice's art pipeline test**. |
| C1 | The schedule takes the form of **milestones ending in the 3D slice gate**, with a stop-or-continue decision there, and time estimates for each remaining act after it. The schedule itself is not yet written. |
| Shrine blessings | The temporary blessings are **faster energy gain, damage reduction, and beast-specific blessings by element**. Faster dodge recovery was not chosen. |
| F6 (Sentinel rig) | **Shared Sentinel rig with distinct fights:** one rig with element palette variants, and each observatory's mini-boss gets its own attack pattern and mechanic. |
| Sentinel group fight | **New, added by the user.** All the Sentinel mini-bosses **return later as a group fight**. They share one health pool and tag in and out to fight Rhea directly, while the others give cover fire to support the active one. It takes the **Heart Observatory's mini-boss slot**, right before Flora, with **all six Sentinels**. |
| F5 | The cost of villagers, requests and armor is **priced after the 3D slice**, which shows how long a character and a request take. |
| D10 (Flora) | **Mother Flora is visible from Act 1:** the central lake and its lotus are visible from the first act, villagers mention the guardian, and each beast's fight shows her corruption pulling at it. |
| Ferry Relay | The ferry reopens after the **first dungeon is cleared, as a time-passage gate**, not as a causal fix by the fire beast. Clearing the dungeon is what marks time passing. |
| Stag before Flora | The **Heart Observatory's entry key drops from the Storm Observatory**, so the key enforces the order and no ability gates it. |
| Optional dungeon placement | The **Old Mine is reachable from Act 2** (Flame Arrow only, Legs armor) and the **Flooded Mill from Act 3** (Act 2 abilities, Body armor). |
| Planning tool | The user's Zelda-like planning tool handles dungeon mapping with small and boss keys, the overworld, the lock and key system for abilities and items, and collectible placement. So **entry key locations, dungeon layout, overworld placement and collectible placement are made and validated in the tool**, not decided here. |
| Boss key | **Classic boss key:** small keys open doors inside each observatory, and a boss key found in the dungeon opens the boss door. |
| Armor sources | **Revised by the user.** **Legs:** Old Mine. **Body:** Flooded Mill. **Arms:** the villager trading game. **Helm:** the tanuki hide-and-seek. This replaces the earlier assignment (Body from the Old Mine, Arms from the Flooded Mill, Legs from the trading game). |
| Tanuki | **Three finds**, one each in Acts 2, 3 and 4, with the last find giving the Helm. The Helm therefore arrives in Act 4, although the GDD put it in the Act 2 overworld. |
| Trading game | **One long chain**: Rhea trades an item from villager to villager as each arrives in the hub, and the final trade gives the Arms piece near the end of the game. |
| Gust Step and Quake Strike (combat) | **Dash attack and ground slam.** Gust Step is a dash that damages or staggers enemies it passes through, and Quake Strike is a ground slam with a stagger area. |
| Act weight | The acts carry 1, 2, 2 and 3 required dungeons. **Leave it, and test the balance in the 3D slice.** |
| HTML reports | **`review-board.html` and `review-viz.html` were deleted at the user's request.** The issue list, this file and the gating graph replace them. The supporting files (`viz-data.json`, `viz-spec.md`, `viz-audit.md`) were kept. |
| Gating graph check | The user asked to **move the armor locations** (see Armor sources) and didn't confirm the rest of the graph. It stays open until the planning tool validates the fixed path. |
| C1 (schedule inputs) | Development runs **in parallel** with Blessed Company, and **no set start date goes in the GDD**. Weekly hours **vary**, so the schedule uses ranges. It shows **milestone durations only**, with no release window, and a window is decided after the 3D slice gate. The **writing collaborator is committed through the project**. |
| Item timing | **Option 4, pure Mega Man timing.** Each ability arrives at the end of its observatory when the beast is freed, with no mid-dungeon tool, and the gating rule is unchanged. The assistant had recommended arriving at the Sentinel mini-boss for the combat focus. For the planning tool, each ability's location is the boss reward, and dungeon locks use only the base kit and previous-act abilities. |
| Claw hand timing | **Exception to Option 4:** the claw hand is a Zelda-style item found **mid-Workshop** and used in the rest of the Workshop. It still can't gate the Storm Observatory or the Heart Observatory. In the planning tool it is the only item whose lock is inside the dungeon that grants it. |
| D11 | Each new ability's first use fixes something that changes the hub, so the story moves through the festival buildup and no authored scene is needed per ability. |
| Act 1 hook | The storm cuts the stag off. Rhea starts by fixing the nearest observatory (the Ember Boar's) to clear the way. |
| D1 | The warden friendship is the protected spine. |
| D2 | The warden does not know the beasts are suffering, and Rhea tells her. |
| D5 | The warden's Phase 1 role is a tragic mistake. She believes the machine protects the villages, the overload is an accident, and they fix it together. |
| D7 | The festival payoff is built through the hub (see Festival buildup below). |
| E1 | Write a verb-introduction plan first, then test it in the step 5 3D vertical slice, with go/no-go criteria. |

## Festival buildup and fixed order

The river road reopens with the Tide fix, late Act 3. Freeing a guardian changes the Lantern Village hub in three ways: a festival element returns, villagers return, and new hub services open.

**Fixed order, no branching:** Ember Boar (Act 1), Gale Falcon, Stone Tortoise (Act 2), Frost Lynx, Tide Serpent (Act 3), Storm Stag (Act 4), then Mother Flora.

**Gating rule:** only abilities from a previous act can gate progress. An ability obtained in the current act cannot gate progress in that act.

| Step | Guardian | Act | Hub payoff |
|---|---|---|---|
| 1 | Ember Boar (Flame Arrow) | 1 | Hearths and cooking fires return and food stalls appear. A first villager returns, and a basic armor upgrade opens. |
| 2 | Gale Falcon (Gust Step) | 2 | Banners, wind chimes and music return, the Windmill Village mills restart, and flour reaches the hub. Windmill villagers arrive. |
| 3 | Stone Tortoise (Quake Strike) | 2 | The Fallen Bridge is rebuilt and a festival stage goes up in the village square. Southeast villagers arrive. |
| 4 | Frost Lynx (Rime Bolt) | 3 | Ice lanterns and sculptures appear and the highland villagers come down. A new armor upgrade tier opens. |
| 5 | Tide Serpent (Current Call) | 3 | The river drops and the road out reopens. Outside guests arrive and the hub is at its fullest. |
| 6 | Storm Stag (Storm Ward) | 4 | Lanterns are in place but dark. Only the stag's lightning can light them. |
| Finale | Mother Flora | 4 | Flora is restored, the beasts are free, and the stag lights the lanterns. |

The hub payoffs and the Act 1 hook are design suggestions for the writer to confirm. Only the fixed order, the gating rule and the three hub change types were chosen by the user.

## Knock-on effects (to apply to the issue list and GDD)

- **Branch lock removed.** A2–A5 are moot. The Old Mine bypass, "starting" a branch and the inner-branch order no longer apply. Act gating rules 3 and 4 and the validation text ("6 Act 2 orders times 2 branch orders") need rewriting.
- **Act 2 free order removed.** A12 and A13 are moot, and A11 is resolved by dropping the general weakness chain. The earlier "soft-steered order" decision is superseded.
- **Beast structure becomes 1/2/2/1,** replacing 1/3/2. Act 2's key ability becomes Flame Arrow instead of Storm Ward.
- **Cut 3 ("one beast per branch") no longer applies,** because branches are gone. The cut ladder (C4–C6) needs rewriting.
- **The Storm Observatory moves from Act 1 to Act 4** and stays sealed until step 6. The Act 1 hook ("follows the stag's tracks ... finds it trapped inside") needs a new opener from the writer.
- **Dungeon placement.** The map is not locked, so dungeons can move. Where Old Mine, Flooded Mill and the Workshop fit in the new order is open.
- **Resolved:** the Workshop's Legs armor reward is replaced by the claw hand item (see Decided). The Legs piece needs a new source.
- **New design work:** the claw hand needs a defined role in combat and movement, and a plan for how optional content uses it. The Helm piece, the Arms and Body dungeons, the tanuki finds and the villager trading game each need a place on the map.

## Still open or deferred

- Audience and positioning (F1/F2).
- Disagreement 2 (branch lock fix) is mostly moot, but the Old Mine and Flooded Mill need a new role.
- D6 (warden's worry resolution) deferred.
- The gating graph draft (`reviews/GATING-GRAPH.md`) is awaiting your check, with the Stone Observatory's entry route still to define. Key and collectible placement is made in the planning tool.
- C12 closes once the gating graph is rewritten for the fixed order.
- The cut order (written after the schedule), the schedule itself, and the optional dungeons' and armor pieces' placement on the map.
