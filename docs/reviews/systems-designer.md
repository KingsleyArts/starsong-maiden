# Systems Designer — Round 1

## 1. No resource, health or economy layer exists, yet the doc relies on one (BLOCKING)
**Problem:** The GDD never defines health, healing, damage values, an ability resource (mana, cooldown, ammo), keys or currency. Several systems already assume one. Without it, the "satisfying combat" pillar, the armor buffs and the element-swap loop can't be balanced or greyboxed.
**Source:** The Helm buff is "Longer ability duration or lower cost", which assumes abilities have a duration and a cost. Nothing defines either. Pillar 1 says "every element ability usable in a fight". The planning tool "tracks small keys", but no key economy appears in the dungeon table. The village "visible fix" and "worth revisiting" have no mechanical payoff, so there are no sinks or rewards outside dungeon unlocks. The first production step is a Phaser greybox for "combat feel", but the doc gives it no numbers to test.
**Severity:** BLOCKING

## 2. The weakness chain cannot reward Act 2 order as written (MAJOR)
**Problem:** The doc says free-order Act 2 rewards the player's chosen order via a weakness chain. In Act 2 the player holds only Storm Ward, which is a shield and redirect ability rather than an offensive element. The first Act 2 boss therefore cannot be hit with any weakness element. Only the second and third bosses can see the effect, and the third can't be "chosen" in any meaningful sense. The chain is also explicitly "TBD".
**Source:** "Weakness chain: each beast takes extra damage from one other element, so players are rewarded for choosing an order in Act 2. The exact chain is TBD." Act gating rule 2: "Each needs only Storm Ward". Base kit: the bow "carries element arrows once unlocked". The doc also says Act 2 abilities never open another Act 2 dungeon, so abilities earned mid-Act 2 have no dungeon-side use until Act 3. The order choice has little mechanical weight beyond the bosses.
**Severity:** MAJOR

## 3. The Act 3 branch lock is a sequencing rule, not a choice, and the geography contradicts the gating (MAJOR)
**Problem:** Act 4 requires both Act 3 abilities, and the lock only holds "until both of its dungeons are cleared". Every player therefore ends with an identical state, and the only variable is order. The doc pitches it as a story-significant choice ("Rhea must choose which region's villages to help first, which is the branch lock"). It then budgets for the choice and a validation matrix ("2 branch orders") without defining any differing consequence, reward or difficulty between A and B. The map text also conflicts with the gating. The Ferry Relay "connects the Flooded Mill and the Tide Observatory on opposite sides of the map", yet both sit in the South lowlands (Branch B), and a ferry route through Branch B could undermine the lock. The Old Mine is open-questioned as reachable "near the Storm Observatory", which implies a path into Branch A before the lock is chosen.
**Source:** Act gating rules 3 and 4; Act beat 3; Travel section; the valley table; the open questions "How the highland lock also blocks the Old Mine path near the Storm Observatory" and "Fixed or free order for the two dungeons inside each Act 3 branch".
**Severity:** MAJOR

## 4. Dungeon distribution is lopsided and the 8 to 12 hour length is unsupported (MAJOR)
**Problem:** The unlock cadence is Act 1 with 1 dungeon and 1 ability, Act 2 with 3 and 3, Act 3 with 4 dungeons but only 2 abilities, and Act 4 with 2 dungeons and 0 abilities. Act 3 holds 40 percent of the dungeons and yields the fewest new verbs per hour, since two of the four are small armor dungeons with no ability reward. The player is also in the opener with only the base kit, and no pacing target is set for the 7 full boss fights plus 7 mini-bosses plus 3 small-dungeon mini-bosses. The 8 to 12 hour figure is called an "estimate, to confirm in greybox", but the greybox covers only the Storm Observatory. That is a single dungeon that cannot validate the Act 3 and 4 balance.
**Source:** "Length: 8 to 12 hours (estimate, to confirm in greybox)"; the dungeon table, rows 1 to 10; Act 4 has no ability reward ("Ending"); the Heart Observatory has "None" for mini-boss.
**Severity:** MAJOR

## 5. The scope-cut ladder breaks the progression gates it claims to preserve (MAJOR)
**Problem:** Cut 3 ("Cut Act 3 to one beast per branch, keeping the small dungeons") is ambiguous. Each branch already has exactly one beast (Frost Lynx; Tide Serpent), so the cut is either a no-op or it removes an Act 3 observatory and its ability. Removing one would break gate 4 ("needs both Act 3 abilities") and the Flora fight ("uses every element Rhea has"). Cut 1 moves the Legs armor to the overworld, but the gating text doesn't say which ability would gate it. Cut 2 shrinks dungeons that are already "small". The statement "The act structure stays intact at every step" is not checked against these dependencies. Separately, the Stone Observatory is placed in the Southeast alongside the Fallen Bridge, but the bridge is rebuilt by clearing that observatory. The open question "Where the Fallen Bridge leads, and how Rhea first reaches the Stone Observatory" confirms the reachability loop is unresolved, so the softlock check the doc depends on cannot yet pass.
**Source:** Production plan "Scope cuts, in order"; Act gating rule 4; dungeon table row 4 ("Rebuilds the Fallen Bridge"); the valley table (Southeast); the open questions list.
**Severity:** MAJOR

## Round 2 — Cross-examination

### Conflicts

**Adversarial QA #1 (Stone Observatory circularity, BLOCKING) vs. my #5.** I folded the bridge loop into a MAJOR scope-cut finding. QA is right that it deserves its own slot, and I now think it is BLOCKING for systems reasons. Gating rule 2 is the only thing making Act 2 "free order". If the entry route to the Stone Observatory is undefined, the 6-order softlock matrix in the planning tool cannot be computed. That makes the whole Act 2 structure unverifiable, not just one dungeon. I concede the severity and argue it is a gating-graph defect rather than an edge case.

**Player Psychologist #3 (Act 2 order lacks guidance) vs. my #2.** The psychologist treats the weakness chain as a missing incentive that signposting could fix. I disagree that guidance is the main problem. Even with perfect signposting, the chain cannot reward order for the first Act 2 boss, because the player holds only Storm Ward and has no offensive element to exploit a weakness. It is a structural defect in the reward design, not a communication gap. Better wayfinding would only help players find a choice that has no payoff.

**Narrative Critic #3 (branch "choice" is hollow) vs. my #3.** We agree on the diagnosis, but the narrative critic proposes the story label as the weak part. I argue the mechanical side is where the fix has to land. If the lock is kept, the branches need an asymmetric consequence (reward timing, difficulty, or world state), or the lock should be dropped as a mechanic and the story reframed. Rewriting the justification alone leaves an empty system, and I would resist a fix that is only a narrative patch.

### Connections

**Resource model (my #1) + Feasibility #3 (Phaser greybox then 3D rebuild).** Together these are worse than either alone. The greybox exists to validate combat feel, but it has no cost, cooldown, health or damage model to validate. It is then rebuilt in a different engine. The throwaway prototype is therefore also content-free on the systems that matter. The Phaser step is only useful if it is the place where the economy numbers are decided, and the document should say so.

**Business Analyst #3 (decorative features) + my #1 and #4.** The analyst calls optional armor decorative. In systems terms it is worse, because the Helm, Body, Arms and Legs buffs modify things that do not exist (duration, cost, dodge length). Armor is also not truly optional. QA #3 notes that the Old Mine and Flooded Mill are required to clear a branch, so the guaranteed armor rewards sit on the critical path. Combined, armor is a half-defined system on the required path. It is neither a cuttable extra nor a balanced one.

**Feasibility #5 (validator cannot be computed) + my #4 (8 to 12 hours unsupported).** The length estimate rests on the dungeon count and order structure, and that structure has open holes: branch inner order, the Old Mine path, and the bridge. No playtime estimate can be trusted until the gating graph is closed. I would sequence these before any content volume discussion.

### Revisions

- **Upgrade #5's bridge component to a standalone BLOCKING item**, per QA #1. The scope-cut ambiguity (cut 3 as a no-op or a gate-breaker) stays MAJOR and is independently confirmed by QA #4, Feasibility #2 and the Business Analyst #2.
- **Downgrade #4 to MINOR-to-MAJOR borderline.** The Act 3 verb-density complaint is a pacing opinion with no hard numbers behind it. The Act 3 dungeons also contain small dungeons with unique mini-bosses and armor, so the claim that they yield the fewest new verbs is true but not necessarily a problem. I keep it MAJOR only for the unsupported 8 to 12 hour claim, because the greybox covers a single dungeon.
- **Withdraw nothing**, and #1 stays BLOCKING. QA #5 independently shows that Helm "duration or cost", Gust Step swap behavior and Storm Ward status all depend on an ability model that is not written. That corroborates the missing economy layer.
