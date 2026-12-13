# Player Psychologist — Round 1

## 1. The first hour is undefined, and the opening asks a lot of a new player. (MAJOR)
- Problem: Act 1 is a full observatory dungeon with a base kit of five verbs: halberd combo, block/parry, bow, dodge and element swap. The document never says how these are taught. It also says Act 1 ends with Rhea "uses her magic openly at home for the first time", but does not say what the player does in the first minutes. Shield, bow and dodge are all upgraded or transformed right after Act 1, so the player must learn a kit that is about to change.
- Source: "Rhea's base kit" table. Act beats, item 1. Act gating rule 1 ("the Storm Observatory has no ability prerequisites"). The Production Plan greyboxes only the Storm Observatory and describes it as a combat-feel test, not a teaching sequence. Nothing covers tutorial, pacing of verb introduction, or a first-session goal.
- Risk: Players quit in the first hour when they hit a dungeon with no ramp. Parry timing and dodge recovery frames are skill-based and need practice space.

## 2. The Act 3 branch lock is a high-regret choice made with no information. (MAJOR)
- Problem: Starting one branch locks the other until both of its dungeons are cleared. The player makes this choice on story grounds ("which region's villages to help first"). Nothing in the document gives them a basis to prefer one region. Players tend to read a lock as "I may be missing content" and may stop or look up a guide. Whether the lock can be undone is vague, since the other branch opens only after both dungeons are cleared. The document also leaves open whether the two dungeons inside a branch are fixed or free order.
- Source: Act gating rule 3. "The branch lock must be clearly signposted before the player commits". Open question: "Fixed or free order for the two dungeons inside each Act 3 branch". Act 3 beat 3.
- Risk: Signposting is listed as a requirement but has no content. The player does not yet know the two regions' villages, because only Act 2's villages have been met. The choice is therefore arbitrary at the point of commitment.

## 3. The Act 2 free-order choice has no guidance, and its payoff is delayed. (MAJOR)
- Problem: Three dungeons can be done in any order. The only incentive is a weakness chain that is "TBD". The document does not say how difficulty is balanced across the six orderings, or how the player is steered if they feel lost. Act 2 abilities "never" open another Act 2 dungeon. Their rewards are overworld areas and optional armor, so each new ability has no immediate use. The player gets a new tool but nothing to try it on, and the reward for exploring is optional. Players who do not backtrack may miss the payoff of the abilities they earned.
- Source: Act gating rule 2. "Weakness chain... The exact chain is TBD." The Optional armor section ("None are required to finish the game"). The Travel section, where backtracking depends on quick travel, which is still an open question ("relay towers or lantern shrines").

## 4. The critical path has unresolved holes that would leave players stuck. (MAJOR)
- Problem: Open questions admit the document does not say how the player reaches the Stone Observatory (an Act 2 dungeon), or how the highland lock affects the Old Mine path. No hint system, objective marker or in-world guidance appears anywhere. The map is described as "smaller than it suggests", but no landmarks or navigation aids are listed. The expected player experience is "where do I go?" with no way back to an answer.
- Source: Open design questions: "Where the Fallen Bridge leads, and how Rhea first reaches the Stone Observatory". "How the highland lock also blocks the Old Mine path near the Storm Observatory". "Quick travel method". The Planning tool validation section checks softlocks but says nothing about player-facing wayfinding.

## 5. Repetition fatigue is likely, and the emotional hook is thin. (MINOR)
- Problem: Seven observatories share one architectural family, tinted by element. All their mini-bosses are one Sentinel rig with palette swaps. Over an 8 to 12 hour game, the main dungeon beat repeats seven times with a recolor as the main variety. The "valley worth saving" pillar relies on "one or two" village characters "worth coming back to", but the document gives no reason or reward for returning, and no mechanic for the visible fix other than the world-fix column. The emotional pull toward the festival depends on the warden story, whose key facts are open ("Does the warden know the beasts are suffering?", "Why has Rhea kept her magic quiet?").
- Source: Production notes ("All observatory mini-bosses share one Sentinel rig with element palette variants"). Art section ("one architectural family... tinted by element"). Pillar 3. Open story questions.
- Mitigation noted: the unique small-dungeon mini-bosses and element abilities usable in puzzles offer some variety.

## Round 2 — Cross-examination

### 1. CONFLICTS

**Business Analyst Finding 3 (armor, village characters are "decorative") vs. my Findings 3 and 5.**
The analyst argues optional armor and village characters add cost without supporting the core, and implies they are cut candidates. I disagree on the player side. In my Finding 3, Act 2 abilities open only overworld areas and optional armor, so the armor and overworld rewards are the only place the player can use what they just earned. If armor is trimmed as decorative, Act 2's payoff drops to nothing. The same holds for the village characters in my Finding 5. They are the only emotional reason to care about an observatory in the middle of seven near-identical ones. I would not protect both at current scale. I would ask the board to cut armor variety (four buffs) before cutting the reason to revisit villages, and to say plainly which Act 2 rewards survive.

**Systems Designer Finding 3 (branch lock is a sequencing rule, not a choice) vs. my Finding 2.**
The systems designer says every player ends in an identical state, so the choice has no consequence. I agree on the mechanics but disagree on the fix. Making the branches differ in reward or difficulty would raise the stakes on a choice that, as I argued, the player cannot make on informed grounds. A meaningful choice with no information produces more regret, not less. If the branches stay equivalent, the cheaper fix is to frame the lock as an explicit order ("A then B") with clear in-world signposting, not a dilemma. The narrative critic reaches the same place from the story side (Finding 3, "hollow story justification"), so the board should settle whether this is a choice or a route.

### 2. CONNECTIONS

**Adversarial QA Finding 3 (the Old Mine is reachable early) plus my Finding 2.**
QA shows that a player can walk into the Old Mine in Act 1 or 2 and so bypass the branch decision. From the player side this is worse than a bug. A player who finds the Old Mine early gets Act 3 body armor with no signposting, and the "choice" is made by accident. They may then reach Act 3 believing Branch A is already "started" and locked against B. Neither of us sees this alone. It means the signposting requirement needs to cover the early-access path as well as the Act 3 gate.

**Adversarial QA Finding 2 (Ferry Relay and the lowered river) plus my Finding 4.**
QA finds that the ferry route may be dead after Current Call lowers the river, and the lowlands may strand the player. My Finding 4 says the doc has no wayfinding. Together they describe a player who cannot tell whether a route is dead or whether they are missing a tool. Because the ferry is the "main lowlands route", a player who lowers the river on a hunch can be stuck in a way that looks like a bug. The softlock validator cannot catch this, since it checks reachability, not whether the player understands the state. Wayfinding and state feedback need to be listed as validation targets.

**Narrative Critic Finding 4 (the festival deadline drains urgency) plus my Finding 1.**
The critic notes that the stag is freed in Act 1 but the festival payoff waits ten dungeons, with no clock. In the first hour, the player has met the motivating stakes and resolved them. After the Act 1 boss the player has no stated reason to continue other than the next gate. That makes the first-hour experience a motivation gap as well as a teaching gap. I had not framed Act 1's end as a lost hook until reading this.

**Feasibility Lead Finding 3 (Phaser greybox is throwaway) plus my Finding 1.**
The greybox is the only planned test of the opening, and it runs in a different technology from the shipped game. It tests combat feel in 2D, but my concern is the teaching of five verbs. Nothing in the plan tests whether a new player can learn them, and the Phaser build cannot test 3D camera and dodge timing. So the first-hour risk is not scheduled to be tested before the engine and art spend.

### 3. REVISIONS

- **Finding 1: keep MAJOR, but widen it.** The narrative critic's point about the stag shows the first hour also lacks a motivation hook, and the feasibility lead shows that the greybox cannot test teaching. I would add both to the finding.
- **Finding 4: upgrade to BLOCKING for the Stone Observatory part only.** QA's Finding 1 shows the Stone Observatory is possibly unreachable (the bridge it rebuilds is how you reach it). That is not a confusion risk but a hard stop for any player who picks it, and it is a hard stop on a path the doc calls free order. The rest of Finding 4 (no hints or landmarks) stays MAJOR.
- **Finding 3: keep MAJOR, and narrow the claim.** The systems designer's Finding 2 points out that the first Act 2 boss cannot use any weakness element at all, since the player holds only Storm Ward. So the reward for order is weaker than I said. My point that the player gets no feedback for their choice stands, and is stronger.
- **Finding 5: keep MINOR.** I am not upgrading it. The feasibility lead's count of roughly 11 bespoke rigs suggests the repetition risk is partly mitigated by variety in bosses, and the real risk is cost, which is not my lens.
