# Gating graph — draft for review

> **Superseded.** Kept as review history. The current rules, order and names are in [World and progression](../gdd_04_world_and_progression.md), which takes precedence over this draft.

A draft of the progression graph rewritten for the fixed order and the other decisions in `reviews/DECISIONS.md`. It is a proposal for you to check, not a decision. Items marked **[assistant]** are my suggestions to fill gaps, and items marked **[open]** need a decision. `gdd.txt` is unchanged.

## Rules (from your decisions)

1. **One main path, no branching.** The order is Ember Boar, Gale Falcon, Stone Tortoise, Frost Lynx, Tide Serpent, then the Workshop, the Storm Stag, the Heart Observatory and Flora.
2. **Only abilities from a previous act can gate progress.** An ability earned in the current act cannot gate anything in that act.
3. **Abilities gate the way to a dungeon.** Each dungeon also needs an **entry key** found in the overworld. Zelda-style small keys apply inside the dungeon.
4. **Puzzle and overworld use of abilities is free.** Only combat use draws on the energy meter, so nobody can be stranded.
5. **Armor rewards never sit on mandatory content.** Optional dungeons, the tanuki and villager requests give armor.
6. **A passive upgrade can't gate progress.** Passives come only from the exploration set, and abilities are active-only.

## Main path

| Step | Act | Dungeon (beast) | Region | Reward | Gated by | Hub payoff |
|---|---|---|---|---|---|---|
| 1 | 1 | Ember Observatory (Ember Boar) | West | Flame Arrow | Base kit only, plus the entry key | Hearths and cooking stalls |
| 2 | 2 | Gale Observatory (Gale Falcon) | East | Gust Step | Flame Arrow, plus the entry key | Banners, music, flour |
| 3 | 2 | Stone Observatory (Stone Tortoise) | Southeast | Quake Strike | Flame Arrow only, plus the entry key. **Gust Step can't gate it.** | Festival stage |
| 4 | 3 | Frost Observatory (Frost Lynx) | North highlands | Rime Bolt | Flame Arrow, Gust Step, Quake Strike, plus the entry key | Ice lanterns |
| 5 | 3 | Tide Observatory (Tide Serpent) | South lowlands | Current Call | The Act 2 abilities, plus the entry key. **Rime Bolt can't gate it.** | River drops, road reopens |
| 6 | 4 | Warden's Workshop (required, small) | Lake shore | Claw hand on a chain | The Act 3 abilities, plus the entry key | Warden's tools returned |
| 7 | 4 | Storm Observatory (Storm Stag) | Northwest hills | Storm Ward | The Act 3 abilities, plus the entry key. **The claw hand can't gate it.** | Lanterns in place, still dark |
| 8 | 4 | Heart Observatory (Mother Flora) | Lake island | The festival | Both Act 3 abilities, plus the entry key. **Storm Ward and the claw hand can't gate it.** | Lanterns lit |

The Heart Observatory's mini-boss slot holds the **Sentinel group fight**: all six Sentinels share one health pool, tag in and out, and give cover fire.

## Optional content (armor and exploration)

| Content | Reachable from | Gated by | Reward |
|---|---|---|---|
| Old Mine | Act 2 | Flame Arrow only | Legs armor |
| Flooded Mill | Act 3 | Act 2 abilities | Body armor |
| Tanuki hide-and-seek | Three finds, in Acts 2, 3 and 4 | Previous-act abilities, set in the planning tool | Helm armor, from the last find |
| Villager trading game | Hub, as villagers arrive | Hub arrivals | Arms armor, from the final trade in one long chain |

Armor sources are decided: Legs (Old Mine), Body (Flooded Mill), Arms (villager trading game) and Helm (tanuki). The Helm therefore arrives in Act 4, not the Act 2 overworld the GDD gave it.

## Item timing in the planning tool

- **Abilities** are boss rewards, placed at the end of their observatory. Locks use only the base kit and previous-act abilities, so a dungeon never uses its own ability.
- **The claw hand** is the one exception. It is placed mid-Workshop, and locks later in the Workshop may use it. It still can't gate the Storm Observatory or the Heart Observatory.
- **Watch item:** Act 1 puzzles can use only the base kit plus keys, so the Ember Observatory's variety has to come from the base actions. The first draft of this rule is in `reviews/DECISIONS.md` (Item timing).

## Checks the planning tool should run

With no branching there is one main path, so the "6 Act 2 orders times 2 branch orders" check is replaced by:

1. Every dungeon is reachable with only the base kit, previous-act abilities, and the entry keys the player can already hold.
2. No entry key sits behind the reward of its own dungeon, or behind a current-act ability.
3. **The Stone Observatory is reachable without the Fallen Bridge it rebuilds** (your decision for A1).
4. Each optional dungeon is reachable from the act it is placed in, and can be skipped without blocking the main path.
5. Armor, the claw hand and passive upgrades never appear as a requirement for the main path.
6. A player with an empty energy bar can still complete every puzzle and world fix (rule 4).
7. Quick travel (lantern shrines) is available wherever a path needs backtracking, and the ferry still works after Tide.

## Open points this draft depends on

- **Ferry Relay [decided]:** it reopens after the first dungeon is cleared, as a **time-passage gate** and not as a causal fix by the Ember Boar. The cleared dungeon marks time passing. It still works after Tide.
- **Stag before Flora [decided]:** the Heart Observatory's entry key drops from the Storm Observatory, so the key enforces the order and no ability gates it.
- **Optional dungeons [decided]:** the **Old Mine is reachable from Act 2** (Flame Arrow only) and the **Flooded Mill from Act 3** (Act 2 abilities).
- **Entry key locations and tanuki and villager placement:** these are made in your planning tool, which also runs the reachability checks above.
- **Stone Observatory entry route [open]:** the route that doesn't use the Fallen Bridge needs defining, and the planning tool's check 3 can confirm it.
- **Act 2 has two beasts:** the GDD's Act 2 had three. The act now has two observatories and one optional dungeon. Whether that feels like enough for the act is a pacing question for the 3D slice.
