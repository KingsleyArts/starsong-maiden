# SYNTHESIS — Round 3 Moderator Report

Everything below traces to the six review files in `reviews/`. Reviewer shorthand: SD systems-designer, NC narrative-critic, PP player-psychologist, FL feasibility-lead, QA adversarial-qa, BA business-analyst. Numbers refer to each reviewer's own Round 1 finding numbers.

## 1. TOP 5 ISSUES (ranked by severity x confidence)

### 1. Scope is sized for a studio, not a solo developer plus a writer, and there is no schedule or budget
- **Severity:** BLOCKING
- **Flagged by:** BA 1, FL 1 (independently), supported by FL 3/4 and BA 5.
- **Detail:** 10 dungeons, roughly 11 bespoke boss and mini-boss rigs, a 2-phase final boss, 3D anime characters and a Phaser-then-Unity/Unreal double build, with no milestone, duration or budget. The scope is also stated two ways ("2 to 3 smaller dungeons" in the header versus 7 observatories plus 3 small dungeons in the table), and neither is priced.
- **Cross-examination:** SURVIVED INTACT. Both reviewers reached it independently and no reviewer disputed it. BA added that no go/no-go gate exists before the 3D art spend, and FL connected this to the unvalidated Phaser greybox.

### 2. Stone Observatory reachability is circular with the Fallen Bridge it rebuilds
- **Severity:** BLOCKING
- **Flagged by:** QA 1, SD 5, FL 5, PP 4.
- **Detail:** The Stone Observatory's reward is "Rebuilds the Fallen Bridge", and both sit in the Southeast. The GDD's own open question admits nobody knows how Rhea first reaches it. The route is either a hard block or it breaks the rule that Act 2 abilities never open another Act 2 dungeon. The planning tool's softlock validator (production step 1) cannot pass while this is open.
- **Cross-examination:** STRENGTHENED. It began as one BLOCKING finding (QA) and one sub-point inside other findings. In Round 2, SD, FL and PP each upgraded their related items to BLOCKING or standalone status.

### 3. The Act 3 branch lock is bypassable, undefined, and not a real choice
- **Severity:** BLOCKING (upgraded in Round 2)
- **Flagged by:** QA 3, SD 3, NC 3, PP 2, with BA connecting it to cost.
- **Detail:** The Old Mine can be reached from the Storm Observatory area before the lock applies. "Starting" a branch is never defined. Act 4 requires both branches, so every player ends in the same state and only order varies. Branch armor from required dungeons contradicts "None are required."
- **Cross-examination:** STRENGTHENED. QA upgraded it from MAJOR to BLOCKING. The reviewers agree on the diagnosis and disagree on the fix (see Unresolved Disagreement 2).

### 4. The scope-cut ladder is internally broken
- **Severity:** MAJOR
- **Flagged by:** SD 5, QA 4, FL 2, BA 2, with NC 5 on the story side.
- **Detail:** Cut 3 ("one beast per branch") either removes nothing, since each branch already has one beast, or it breaks the "both Act 3 abilities" gate and the Flora fight. Cut 1 removes the Warden's Workshop and its "gives the warden her tools back" beat, and Flora Phase 1 has the warden run the machine. No cut touches art, rigs or the engine rebuild. "The act structure stays intact at every step" is unchecked.
- **Cross-examination:** STRENGTHENED. Four reviewers independently found the cut 3 defect. Round 2 added the story damage from cut 1 (NC, QA, FL).

### 5. No resource, cost or ability model exists, yet several systems depend on one
- **Severity:** BLOCKING (SD), MAJOR where QA and FL treat it as a dependency
- **Flagged by:** SD 1, QA 5, FL 5, with FL 3 on the greybox consequence.
- **Detail:** No health, damage, ability cost or duration, or key economy is defined. The Helm buff ("longer ability duration or lower cost") modifies things that do not exist. Gust Step and Storm Ward swap behavior is unspecified. The Phaser greybox for "combat feel" has no numbers to test, and it is thrown away at the 3D port.
- **Cross-examination:** SURVIVED, with its priority contested. QA and FL corroborated it as a prerequisite for their own findings. BA argued it is cheap paper work that should be solved by cutting the Helm buff rather than building an economy (see Unresolved Disagreement 5).

## 2. UNRESOLVED DISAGREEMENTS

**1. Is the friendship story protected scope or secondary?**
- NC (Finding 1, BLOCKING): The GDD names the friendship with the warden as its spine, yet the warden is nameless, appears in two act beats, and the facts her arc depends on are open questions. NC says cutting story content makes this more important, not less.
- BA (Finding 3 and Round 2): The friendship and village layer is a second genre on top of the action design with no content budget. Either it is protected and needs budget, or it is secondary and NC's BLOCKING rating is too high.
- **Decision escalated:** Choose one to protect. NC notes the Warden's Workshop, the only dungeon that pays off the friendship, is also the first cut.

**2. How should the Act 3 branch lock be fixed?**
- SD: Give the branches an asymmetric consequence (reward timing, difficulty or world state), or drop the lock as a mechanic.
- NC: Fix the story reason first (what the waiting region suffers), then decide whether mechanical differences are needed.
- PP: A high-stakes choice with no information raises regret. Frame it as an explicit route ("A then B") with clear signposting.
- QA: Seal the Old Mine bypass and define "starting" before spending any time on signposting or reward design.
- BA: The lock costs two dungeons, a signposting requirement, a validation matrix and a story justification, and buys nothing the player can notice. Cut it or make it linear.
- **Decision escalated:** Keep the lock as a choice, as a route, or remove it.

**3. Are the armor and small dungeons cuttable or load-bearing?**
- BA: Optional armor is about 20% of the dungeon count and does not support the core loop, so it is a cut candidate.
- FL, QA, PP, SD: The Old Mine and Flooded Mill are the lock-release conditions and their only guaranteed reward is armor, so they sit on the required path. PP adds that armor is the only payoff for Act 2 abilities.
- **Decision escalated:** Redefine what the small dungeons are for before cutting them, or remove the lock they serve.

**4. Act 2 free order: add guidance, or constrain it?**
- PP: Free order needs signposting, a balanced six-order difficulty curve and feedback.
- SD: The weakness chain is a structural reward defect (the player holds only Storm Ward), so signposting would only help players find a choice with no payoff.
- BA: Free order is a luxury feature. Lock a recommended order or use soft steering before building guidance.
- **Decision escalated:** Keep free order, constrain it, or define the weakness chain so order has a payoff.

**5. How much systems design before the greybox?**
- SD: The missing resource layer is BLOCKING and the greybox must carry its numbers.
- BA: Economy design invites more systems onto an over-scoped game, so cut the Helm buff instead.
- **Decision escalated:** Whether to design a resource model or remove the features that assume one.

**6. Where should onboarding be tested?**
- PP: The Storm Observatory greybox should test whether new players can learn the five-verb kit.
- FL: A 2D Phaser prototype cannot validate a 3D camera, hitbox reads or dodge frames, so onboarding belongs in the step 5 vertical slice, which has no go/no-go criteria.
- **Decision escalated:** Which build carries the first-hour test.

## 3. QUICK WINS

1. **Reconcile the scope statements.** The header says "2 to 3 smaller dungeons" and the table lists 3 (BA 1, FL 1, QA Round 2).
2. **Correct the Ferry Relay description.** The Travel section says "opposite sides of the map", but the Flooded Mill and Tide Observatory are both in the South lowlands (QA 2, SD 3, FL 5). Also state whether the ferry still works after the Tide Observatory lowers the river.
3. **Clarify cut 3 and define "starting" a branch.** Cut 3 currently reads as a no-op or a gate-breaker (QA 3, QA 4, FL 2, SD 5).

## 4. VERDICT

The document is not ready to drive production. Two BLOCKING gating defects, the circular Stone Observatory and Fallen Bridge access and the bypassable Act 3 lock, leave the progression graph unverifiable, and the planning tool's softlock validator, which the plan makes step 1, cannot pass. The scope is sized for a studio and has no schedule or go/no-go gate, and the cut list does not reduce the art, rig or engine costs that drive the risk. The single change that matters most is to close the gating graph (define how Rhea first reaches the Stone Observatory, seal or define the Old Mine path, and decide what "starting" a branch means) and then re-price the scope against it, because every other finding about content volume, validation and cuts is computed on a structure that is not yet settled. BA's point that the document names no target audience should be settled alongside it, since the board cannot rank the story, tutorial and scope disputes without one.
