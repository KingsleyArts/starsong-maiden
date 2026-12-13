# Adversarial QA — Round 1

## 1. BLOCKING — Stone Observatory access is circular, and it breaks the "free order" Act 2 promise
**Problem:** The dungeon table lists "Rebuilds the Fallen Bridge" as the world fix of the Stone Observatory (#4). The valley table puts both the Fallen Bridge and the Stone Observatory in the Southeast. The Open Questions admit nobody knows "Where the Fallen Bridge leads, and how Rhea first reaches the Stone Observatory." If the bridge must be crossed to reach the observatory, the dungeon's reward is its own prerequisite and the player is hard-blocked. If instead the player reaches it some other way, the bridge fix is cosmetic. Either way, the Act 2 gating rule is untestable. That rule says "Each needs only Storm Ward. Act 2 abilities can open overworld areas... but never another Act 2 dungeon." Any route to the Stone Observatory that uses Flame Arrow, Gust Step or Quake Strike breaks the rule. A route that uses only Storm Ward needs a path the document has not defined.
**Source:** Act gating rule 2; the Dungeons table, row 4; the Valley table, Southeast row; Open design question 4.
**Why it matters:** The planning tool's softlock check ("6 Act 2 orders") cannot pass while the entry route is undefined.

## 2. MAJOR — The Ferry Relay and the river contradict each other in geography and in time
**Problem:** The Travel section says the Ferry Relay "connects the Flooded Mill and the Tide Observatory on opposite sides of the map." The valley table puts both in the South lowlands, in the same region and the same Branch B. They cannot be on opposite sides. There is also a sequence conflict. The Ferry Relay is fixed in Act 1 and makes the river "the main lowlands route." But clearing the Tide Observatory (#8) "Lowers the river off the road out," and Current Call raises and lowers water. After Branch B, the river the ferry runs on is lowered, so the main route is possibly dead. Nothing says whether the ferry still works. A player who lowers the river while standing on or near the ferry route may be stranded. The document also never says whether the ferry requires a high river. Separately, the premise says the river "cuts off the only road out" in Act 1. Nothing says what reopens that road for the ending's "roads open" besides Tide.
**Source:** Travel bullet 2; the Valley table, South lowlands row; Dungeons table, row 8; Story ending.

## 3. MAJOR — The branch lock has holes, and the Old Mine can be reached out of sequence
**Problem:** Four defects.
- **Early access:** The open question "How the highland lock also blocks the Old Mine path near the Storm Observatory" shows that a path to the Old Mine (Branch A, Act 3) exists from the Act 1 area. Until it is blocked, a player can enter the Old Mine in Act 1 or 2. This skips the branch commitment and the "clearly signposted" choice. It also grants the body armor, which was designed as an Act 3 reward.
- **Lock release:** "Starting one branch locks the other until both of its dungeons are cleared." The order inside a branch is undecided (open question 3). Nothing says what "starting" means. Entering the small dungeon? Beating its mini-boss? Is the lock released if the player enters the Old Mine early (see above), then never returns?
- **Armor is no longer optional:** The armor section says "None are required to finish the game." But the Old Mine and Flooded Mill are required to clear a branch and unlock the other. Body and arms armor are the guaranteed rewards of required dungeons.
- **Missing reward logic:** The small dungeons have no beast and no ability. Yet the Act 3 beats and gating treat them as lock conditions.
**Source:** Act gating rule 3; the signposting line; Open questions 3 and 5; Optional armor section; Dungeons table, rows 5 and 7.

## 4. MAJOR — The scope cut list contradicts itself and the story's dependencies
**Problem:**
- **Cut 3 is a no-op:** Cut 3 is "Cut Act 3 to one beast per branch, keeping the small dungeons." Each branch already has exactly one beast (Frost Lynx in A, Tide Serpent in B). The cut removes nothing, or it silently deletes a beast. Deleting a beast would break the six-element kit, the Act 4 requirement of "both Act 3 abilities," and the Flora fight that "uses every element Rhea has." It would also conflict with the "6 beasts" scope row.
- **Cut 1 breaks the story:** Cut 1 drops the Warden's Workshop and moves the legs armor to the overworld. The Workshop's world fix is "Gives the warden her tools back," and Flora Phase 1 has the warden "run the machine." No text says what carries that story beat once the dungeon is gone.
- **Cut 2 vs "stays intact":** Cut 2 shrinks the small dungeons to mini-dungeons. The line "The act structure stays intact at every step" is not checked against the branch lock, which depends on those dungeons.
**Source:** Scope cuts, in order; Dungeons table, rows 5, 7, 9; Mother Flora section.

## 5. MAJOR — The ability and element-swap rules cannot all be true at once
**Problem:**
- **Gust Step has no swap rule:** Element swap "changes outfit color and ability set." Gust Step is a dodge upgrade, a permanent modification of a base input. If the player swaps off Wind, do they lose the upgraded dodge? Does the Legs armor ("Longer dodge") stack with it? Nothing says.
- **Storm Ward replaces the base shield:** The shield "becomes Storm Ward after Act 1." Is Storm Ward a base-kit change or a swappable ability? Parry and block would then change with the active element.
- **Pillar 1 does not hold:** Pillar 1 says "every element ability usable in a fight." Current Call ("Raises and lowers water, pushes floating objects") and Rime Bolt ("Freezes water into platforms") have no stated combat use. Weakness is "TBD," so the combat payoff is unspecified.
- **Helm buff is undefined:** The Helm buff is "Longer ability duration or lower cost." No ability has a duration or a cost anywhere in the document, so the buff has nothing to modify.
- **Weakness chain is undefined:** Act 2 order is meant to reward "choosing an order," but the chain is TBD. The player starts Act 2 with only lightning. Nothing says whether Act 2 bosses are tuned for the first-picked or the last-picked order.
**Source:** Base kit table; Element abilities table; Pillar 1; Weakness chain paragraph; Optional armor table.

## Round 2 — Cross-examination

### CONFLICTS

**Player Psychologist #2 (branch lock is a high-regret, no-information choice) vs. my #3.** The Psychologist treats the lock as a working but badly signposted mechanism: the player commits blind and may feel regret. I argue the problem comes earlier. The lock may not exist for the player at all. The Old Mine path is reachable "near the Storm Observatory" (open question 5), so a player can walk into Branch A during Act 1 or 2, before any commitment screen. Signposting cannot fix a lock that can be bypassed. The regret concern only applies once the entry is sealed. Fix the Old Mine hole before spending design time on signposting. I also dispute "Whether the lock can be undone is vague." The text is clear that the other branch opens only when both dungeons of the first are cleared. The real hole is the trigger: "starting" is never defined.

**Systems Designer #3 (the branch lock is a sequencing rule, not a choice) vs. my #3.** I mostly agree with the observation, but it cuts against the Psychologist's high-regret framing. If both branches are mandatory and the end state is identical, there is no regret to design for. The harm is lost player trust, not lost content. I disagree with the claim that the Ferry Relay "could undermine the lock." The Ferry Relay is documented as connecting the Flooded Mill and the Tide Observatory, both in Branch B. A ferry between two Branch B sites cannot reach Branch A. The documented defect is a geography contradiction ("opposite sides" vs. same region), which is my #2. It is not a gate leak. Calling it a lock exploit overstates it.

**Narrative Critic #5 (the Warden's Workshop is both an emotional beat and optional) vs. my #4.** The Critic says the friendship's one payoff dungeon is optional and first on the cut list. I agree on the contradiction. But the Critic's assumption that cutting it is safe for structure needs checking. The Workshop is a "small dungeon" and the other two small dungeons are lock conditions. If Cut 1 removes it, the Act 4 setup, where Flora Phase 1 has the warden "run the machine," loses its only setup. The cut is not cosmetic for the story. It is a continuity break.

### CONNECTIONS

**With Feasibility #5 and Systems #1 (no cost or resource model).** My #5 notes that the Helm buff modifies a "duration or cost" that does not exist. Combined with their points, the problem is bigger than balance. Without a resource model nobody can define Gust Step's swap behavior, whether Storm Ward persists after a swap, or what "lower cost" means. The ability-swap rules in my #5 cannot be settled until the Systems Designer's missing layer exists. That makes it a prerequisite for the combat greybox and for the planning tool's validation.

**With Systems #2 (weakness chain cannot reward Act 2 order) and Psychologist #3.** Each says that the Act 2 abilities have no immediate use, or that the first boss has no weakness. Combined with my #1, the problem gets worse. The Stone Observatory is the dungeon whose reachability is unresolved, and it is one of the three free-order options. If its entry needs another Act 2 ability, the "6 orders" claim is false. If it does not, nothing explains the bridge fix. So the free-order promise is only partly true even before balance is considered.

**With Business Analyst #1 and Feasibility #2 (scope row says "2 to 3 smaller dungeons" but the table lists 3).** The mismatch hides a risk. If the scope target of 2 holds, one small dungeon goes. Whichever one goes, the branch lock either loses a condition or the Workshop story beat goes (my #4). The scope number and the lock rule cannot both be right.

### REVISIONS

- **Upgrade my #3 from MAJOR to BLOCKING.** Four reviewers touch the Old Mine and the lock. A reachable Act 3 dungeon in Act 1 or 2 is a sequence break that bypasses the document's central progression rule, and the softlock validator cannot be written until "starting a branch" is defined. It is the same class of defect as #1.
- **Keep #2 at MAJOR, with a narrower claim.** I withdraw the speculation that a player "may be stranded." The document does not say the ferry needs a high river, so I cannot assert the failure. What stands is the "opposite sides" vs. same-region contradiction, plus the unanswered question of whether the ferry survives the Tide Observatory fix.
- **Downgrade nothing else.** Feasibility and the Business Analyst treat the cut list as a scope problem. I treat it as a logic problem, and the two readings are consistent. Cut 3 either does nothing or breaks Act 4.
