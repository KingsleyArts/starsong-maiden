# Consolidated Issue List — Starsong Maiden GDD Review

Compiled from all six Round 1 reports and their Round 2 cross-examinations, with the SYNTHESIS.md ranking applied.

Reviewer codes: **SD** systems-designer · **NC** narrative-critic · **PP** player-psychologist · **FL** feasibility-lead · **QA** adversarial-qa · **BA** business-analyst. "F" means Round 1 finding number, "R2" means Round 2.

Severity shown is the highest rating any reviewer gave, after Round 2 upgrades. Items marked **[TOP 5 #n]** are in SYNTHESIS.md's Top 5.

---

## Resolution status (updated from the decisions session)

Full reasoning is in `reviews/DECISIONS.md`. Severities and issue text in the tables below are as originally compiled. They have not been rewritten for the fixed-order design. **Resolved** means a decision settles it, **Moot** means the fixed order or another decision removes it, **Partly** means a decision covers part of it, **Deferred** means you deferred it, and **Open** means it still needs work or hasn't been asked.

| Status | Count | Issue IDs |
|---|---|---|
| Resolved | 43 | A1, A6, A8, A9, A10, A11, A14, B1, B2, B3, B4, B5, B6, B8, C2, C5, C8, C9, C11, C13, C14, D1, D2, D3, D4, D5, D7, D8, D9, D10, D11, D13, E1, E3, E5, E6, E7, F1, F2, F3, F4, F6, F7 |
| Moot | 15 | A2, A3, A4, A5, A7, A12, A13, B7, C4, C7, C10, C15, D12, E2, E4 |
| Partly | 0 | None |
| Deferred | 4 | C3, C6 (cut list order, written after the schedule), D6 (warden's worry resolution), F5 (priced after the 3D slice) |
| Open | 4 | A15, A16 (recount dungeons and re-estimate length once the map is placed), C1 (schedule form and inputs chosen: milestones ending in the gate, durations as ranges, no start date or release window in the GDD; a skeleton is in `reviews/SCHEDULE.md` with blank duration ranges to fill in), C12 (gating graph drafted in `reviews/GATING-GRAPH.md`, awaiting your check) |

**Disagreements:** 1 resolved (friendship protected), 2 moot (branch lock removed), 3 resolved (armor off mandatory content, small dungeons optional), 4 moot (fixed order), 5 resolved (minimal model), 6 resolved (plan first, then the 3D slice).

**Visualization audit (section H):** no longer applies. `review-board.html` and `review-viz.html` were deleted at the user's request. The audit file `reviews/viz-audit.md` and the data files were kept.

## A. Progression, gating and map (16 issues)

| ID | Sev | Issue | Reported by |
|---|---|---|---|
| A1 | BLOCKING | **[TOP 5 #2]** Stone Observatory's reward is "Rebuilds the Fallen Bridge", and both sit in the Southeast. How Rhea first reaches it is an open question. The route is either a hard block or it breaks the "Act 2 abilities never open another Act 2 dungeon" rule. The softlock validator cannot pass. | QA F1, SD F5/R2, FL F5/R2, PP F4/R2 |
| A2 | BLOCKING | **[TOP 5 #3]** The Old Mine (Branch A) is reachable from the Storm Observatory area in Act 1 or 2, bypassing the lock, and grants Act 3 body armor early. | QA F3/R2, SD F3, FL F5, PP R2 |
| A3 | BLOCKING | **[TOP 5 #3]** "Starting" a branch is never defined (entering? beating the mini-boss?), so the lock-release trigger is undefined. | QA F3/R2 |
| A4 | MAJOR | The branch lock is a sequencing rule, not a choice. Act 4 needs both Act 3 abilities, so every player ends in the same state, and the "choice" has no emotional cost. | SD F3, NC F3, PP F2, BA R2 |
| A5 | MAJOR | Order of the two dungeons inside each Act 3 branch is undecided, which also blocks the validation matrix. | PP F2, FL F5, QA F3 |
| A6 | MAJOR | Armor is not optional. The Old Mine and Flooded Mill are required to clear a branch, so body and arms armor are guaranteed rewards of required dungeons, contradicting "None are required". | QA F3, SD R2, FL R2, BA R2 |
| A7 | MAJOR | The small dungeons have no beast and no ability, yet serve as lock conditions, with no reward logic of their own. | QA F3, BA R2 |
| A8 | MAJOR | The Ferry Relay "connects the Flooded Mill and the Tide Observatory on opposite sides of the map", but both are in the South lowlands (Branch B). | QA F2, SD F3, FL F5 |
| A9 | MAJOR | Clearing the Tide Observatory lowers the river the ferry runs on. The GDD does not say whether the ferry still works. | QA F2/R2 |
| A10 | MAJOR | The premise's "river cuts off the only road out" crisis is resolved only by a Branch B dungeon, and the Ending does not say which fix opens the road. The festival has two undeclared payoffs (stag and road) with no ordering. | QA F2, NC R2 |
| A11 | MAJOR | The Act 2 weakness chain is "TBD" and cannot reward order. The player holds only Storm Ward, so the first Act 2 boss cannot be hit with any weakness element. | SD F2, PP F3, QA F5, FL F5 |
| A12 | MAJOR | Act 2 abilities never open another Act 2 dungeon, so each new ability has no immediate use and its payoff is delayed or optional. | PP F3, SD F2 |
| A13 | MAJOR | Act 2 free order has no guidance, no balancing across six orderings, and no steering if the player feels lost. | PP F3, BA R2 |
| A14 | MAJOR | No wayfinding is specified: no hints, objective markers, landmarks or navigation aids. Quick travel (relay towers or lantern shrines) is undecided. | PP F4 |
| A15 | MAJOR | Dungeon distribution is lopsided: Act 3 holds 4 of 10 dungeons but yields only 2 abilities, and Act 4 yields none. | SD F4 |
| A16 | MAJOR | The 8 to 12 hour length is unsupported. The greybox covers only the Storm Observatory. | SD F4/R2, BA F1 |

## B. Systems and ability model (8 issues)

| ID | Sev | Issue | Reported by |
|---|---|---|---|
| B1 | BLOCKING | **[TOP 5 #5]** No resource, health, damage, ability cost, key or currency layer exists, yet the armor buffs, element-swap loop and combat pillar assume one. | SD F1/R2, QA R2, FL R2 |
| B2 | MAJOR | The Helm buff ("Longer ability duration or lower cost") modifies a duration and cost that no ability has. | SD F1, QA F5, BA R2 |
| B3 | MAJOR | Gust Step is a dodge upgrade, and the element-swap rules do not say whether swapping off Wind removes it or how it stacks with the Legs armor ("Longer dodge"). | QA F5, FL R2 |
| B4 | MAJOR | It is unclear whether Storm Ward replacing the base shield is a base-kit change or a swappable ability, which would change parry and block with the active element. | QA F5 |
| B5 | MAJOR | Pillar 1 ("every element ability usable in a fight") fails for Current Call and Rime Bolt, which have no stated combat use. | QA F5 |
| B6 | MAJOR | Armor buffs modify things that do not exist (duration, cost, dodge length), and armor is on the required path. | SD R2, QA F5 |
| B7 | MAJOR | It is unspecified whether Act 2 bosses are tuned for the first-picked or last-picked order. | QA F5 |
| B8 | MAJOR | The planning tool "tracks small keys", but no key economy appears in the dungeon table. | SD F1 |

## C. Scope, schedule and feasibility (15 issues)

| ID | Sev | Issue | Reported by |
|---|---|---|---|
| C1 | BLOCKING | **[TOP 5 #1]** Scope is sized for a studio, not a solo dev plus a writer: 10 dungeons, roughly 11 bespoke boss and mini-boss rigs, a 2-phase final boss, 3D anime characters, and no schedule, person-month estimate or budget. | BA F1, FL F1 |
| C2 | MAJOR | Scope is stated two ways ("2 to 3 smaller dungeons" in the header versus 3 small dungeons in the table), and neither is priced. | BA F1, FL R2, QA R2 |
| C3 | BLOCKING | The cut list removes only optional or small content. No cut touches art, rigs, the shader pipeline or the engine rebuild, and 8 to 9 dungeons remain. | FL F2, BA F2 |
| C4 | MAJOR | **[TOP 5 #4]** Cut 3 ("one beast per branch") is a no-op, since each branch already has one beast, or it breaks the "both Act 3 abilities" gate and the Flora fight. | SD F5, QA F4, FL F2, BA F2 |
| C5 | MAJOR | Cut 1 drops the Warden's Workshop and its "gives the warden her tools back" beat, while Flora Phase 1 has the warden run the machine. | QA F4/R2, NC F5/R2, FL R2 |
| C6 | MAJOR | Cut 2 shrinks dungeons that are already small. "The act structure stays intact at every step" is not checked against the branch lock. | QA F4, SD F5 |
| C7 | MAJOR | Cut 1 moves the Legs armor to the overworld, but the gating text does not say which ability would gate it. | SD F5 |
| C8 | MAJOR | The Phaser greybox is throwaway work. Combat feel is validated in 2D while the game ships in an undecided 3D engine (Unity or Unreal), and nothing says what carries over. | FL F3, BA F5, SD R2 |
| C9 | MAJOR | Art dependencies run in the wrong order. Rhea is redesigned (step 3) before the engine lock (step 4), invalidating weight paint, armor fit and mask UVs. | FL F4 |
| C10 | MAJOR | Reuse of 4-year-old assets and the Sera pipeline is marked "To be tested" with no deadline, so the test cannot change the redesign. | FL F4/R2, BA F5 |
| C11 | MAJOR | The outfit mask shader and four layered armor pieces are untested, including the pale green and yellow tones on an anime shading model. | FL F4, BA R2 |
| C12 | MAJOR | Open questions (Fallen Bridge, branch inner order, weakness chain, ability cost system) block the softlock validator and boss tuning, which the plan makes step 1. | FL F5/R2 |
| C13 | MAJOR | The vertical slice (step 5) has no go/no-go criteria, so nothing proves 3D camera, combat and art together before the art spend. | BA F5/R2, FL R2 |
| C14 | MAJOR | The plan starts only "after Blessed Company ships" with no date, and inherited assets (the original collaboration, the Sera pipeline, Anamnesis cosmology) have no stated ownership or reuse risk. | BA F1/F5 |
| C15 | MAJOR | The Wind-off-state animation set implied by element swap is a hidden asset cost. | FL R2 |

## D. Narrative (13 issues)

| ID | Sev | Issue | Reported by |
|---|---|---|---|
| D1 | BLOCKING | The story promises a friendship with the warden, but she is "Name TBD" and appears in only two act beats. Acts 1 and 3 have no warden beat. | NC F1 |
| D2 | MAJOR | Open questions leave out the facts her arc depends on: whether she knows the beasts suffer, and why Rhea hides her magic. | NC F1, PP F5 |
| D3 | MAJOR | Village characters ("a few worth revisiting") are promised but none are listed or budgeted. | NC F1, BA F3 |
| D4 | MAJOR | The Conflict paragraph states that the warden restarted the observatories, so the Act 2 reveal has no stated content. | NC F2/R2 |
| D5 | MAJOR | Act 4 has Rhea and the warden fix the heart observatory "together", but Flora Phase 1 has the warden run the machine that causes the overload. | NC F2 |
| D6 | MAJOR | The warden's motive ("another bad winter would cut off the outlying villages") is never resolved, since the Resolution addresses the beasts only. | NC F2 |
| D7 | MAJOR | The stag is freed in Act 1, but the festival payoff is deferred through nine more dungeons with no stated reason. | NC F4, PP R2 |
| D8 | MINOR | "Told across one festival season" implies a clock, but nothing applies time pressure. NC downgraded this in Round 2. | NC F4/R2 |
| D9 | MAJOR | Beasts are "victims, not villains", yet six of seven observatory boss fights are fights against them, with no framing. | NC F4 |
| D10 | MAJOR | Mother Flora is not foreshadowed before Act 4, and the "wider Anamnesis cosmology" is left open. The "simple" story carries a cosmology question, a hidden secret and a moral conflict. | NC F4, BA F4 |
| D11 | MAJOR | Pillar 2 is unsupported: no ability maps to a story beat, and the "World fix" column is plot-neutral. | NC F5, SD R2 |
| D12 | MAJOR | The Act 2 reveal has to land in all six orders, and no section says how. | NC F5/R2 |
| D13 | MAJOR | The Warden's Workshop, the one dungeon that pays off the friendship, is optional and first on the cut list. | NC F5, QA R2 |

## E. Player experience (7 issues)

| ID | Sev | Issue | Reported by |
|---|---|---|---|
| E1 | MAJOR | The first hour and tutorial are undefined: five verbs (halberd combo, block/parry, bow, dodge, element swap) with no stated teaching. | PP F1 |
| E2 | MAJOR | Shield, bow and dodge change right after Act 1, so players learn a kit that is about to shift. | PP F1 |
| E3 | MAJOR | After the Act 1 boss the player has no stated reason to continue, so the first hour also lacks a motivation hook. | PP R2 (from NC F4) |
| E4 | MAJOR | Branch lock signposting is required but has no content, and the player has met only Act 2's villages. | PP F2 |
| E5 | MAJOR | Players cannot tell a dead route from a missing tool, and the softlock validator checks reachability, not whether the player understands the state. | PP R2, QA F2 |
| E6 | MINOR | Seven observatories share one architectural family and one Sentinel rig with palette swaps, so repetition fatigue is likely. | PP F5, BA R2 |
| E7 | MINOR | The GDD gives no reason or reward for revisiting villages beyond the "World fix" column. | PP F5, BA F3 |

## F. Market and business (7 issues)

| ID | Sev | Issue | Reported by |
|---|---|---|---|
| F1 | MAJOR | There is no target audience, comparables, price, differentiator or release window. | BA F4 |
| F2 | MAJOR | Positioning is internally contradicted: "old-school Zelda-like" is paired with "modern 3D anime look" and "magical girl", with no lead audience. | BA F4 |
| F3 | MAJOR | "PC (Steam) first" gives no input scheme (controller or Steam Deck), demo or wishlist plan, or localization plan. | BA F4 |
| F4 | MAJOR | The pitch tries to be several games at once (Zelda-like, Mega Man X unlocks, dress-up, gear collection, village relationships), and no feature is ranked as protected. | BA F3 |
| F5 | MAJOR | Armor and village characters add cost without supporting the core loop. This is disputed by PP, FL and QA (see disagreements). | BA F3 |
| F6 | MAJOR | Repeated environments mean trailers and screenshots will look the same, weakening the "3D anime" hook. | BA R2 |
| F7 | MAJOR | Pillar 4 (outfit shader) is unproven, not "earns its place", because the layered-mesh approach is untested. | BA R2, FL F4 |

---

## G. Unresolved disagreements (decisions to escalate)

1. **Is the friendship story protected scope or secondary?** (NC vs BA)
2. **How should the Act 3 lock be fixed?** (SD asymmetric consequence, NC story first, PP explicit route, QA seal the bypass first, BA cut or make linear)
3. **Armor and small dungeons: cuttable or load-bearing?** (BA vs FL, QA, PP, SD)
4. **Act 2 free order: add guidance or constrain it?** (PP, SD vs BA)
5. **How much systems design before the greybox?** (SD vs BA)
6. **Where should onboarding be tested?** (PP greybox vs FL step 5 slice)

## H. Visualization audit issues (Round 5, `review-viz.html`)

Full detail is in `reviews/viz-audit.md`: 4 accuracy errors, 14 usability issues (1 MUST-FIX, 11 SHOULD-FIX, 2 NICE-TO-FIX).

- **MUST-FIX:** The six unresolved disagreements are hidden behind unlabeled numbered buttons under the engagement matrix, and the masthead stat is not a link.
- **Accuracy:** PP-4 is shown as a full upgrade to BLOCKING (should be partial); the engagement headline says "16 conflicts, 30 connections" (source: 17 and 22); the review date is hard-coded; an extractor note leaks into the Disagreement 2 panel.
- **Self-reported and confirmed:** matrix column headers click only on the glyph; two no-op `if` statements; `role="list"` on a container of buttons.

---

**Totals:** 66 issues across sections A to F (7 BLOCKING, 56 MAJOR, 3 MINOR), plus 6 unresolved disagreements and 18 visualization audit items. The 30 Round 1 findings, plus the issues raised only in Round 2, map into these 66 items. Section headings above list counts of 16, 8, 15, 13, 7 and 7.
