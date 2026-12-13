# Visualization Audit: review-viz.html

Sources checked: `review-viz.html`, `reviews/viz-data.json`, `reviews/SYNTHESIS.md`, and all six reviewer files.

Method: I diffed the embedded `DATA` object against `viz-data.json` and found it identical. I checked the JSON against the six review files and SYNTHESIS.md. I then traced how the page code derives each displayed number.

What matches the source:
- All 30 findings are present once, with correct titles, reviewer attribution and Round 1 severities.
- The Round 1 counts are correct: 6 BLOCKING, 23 MAJOR, 1 MINOR, and 5 findings per reviewer.
- The Top 5 ranks, flagged-by finding refs, outcomes and notes match SYNTHESIS.md.
- The six disagreements, their attributions and their "decision escalated" lines match SYNTHESIS.md.
- The quick wins and the verdict text match SYNTHESIS.md.
- The revision-type counts (5 upgraded, 2 downgraded, 1 widened, 4 narrowed, 1 partly withdrawn, 6 unchanged, 11 not revisited) sum to 30.

## 1. Accuracy errors

**A1. PP-4 is shown as a full upgrade from MAJOR to BLOCKING. The source says the upgrade is partial.**
- HTML: PP-4 gets a "MAJOR to BLOCKING" stamp pair in the table and in Viz 2. It counts as one of only "2 findings changed severity outright" in the Viz 2 headline. It adds one BLOCKING and removes one MAJOR in the Viz 1 default view (8 BLOCKING, 21 MAJOR, 1 MINOR). It makes PP show "+1 BLOCKING".
- Source: player-psychologist.md Round 2 says "upgrade to BLOCKING for the Stone Observatory part only... The rest of Finding 4 stays MAJOR." The JSON reason says the same.
- Inconsistency: the builder special-cases SD-5 with `PARTIAL_OVERRIDE`. FL-5 is held back only because its `to_severity` string is not a clean enum. PP-4 gets neither treatment, so the same kind of partial upgrade is shown as full for one reviewer and as partial for two others.
- Knock-on: in Round 2 view, the Viz 1 takeaway "Every reviewer filed at least one BLOCKING" is false. PP filed none. The only BLOCKING for PP comes from the contested upgrade.
- Fix: add `PP-4` to `PARTIAL_OVERRIDE`. The Round 2 totals then become 7 BLOCKING, 22 MAJOR and 1 MINOR, with PP-4 daggered.

**A2. The Round 2 engagement counts do not match the source counts.**
- HTML (Viz 3 headline): "16 conflicts and 30 connections". The per-row labels ("raised N conflicts, M connections") use the same derived totals. For example, SD reads "raised 2 conflicts, 5 connections" and NC reads "raised 3 conflicts, 7 connections".
- Source (`round2_engagement` and `aggregate_counts`, confirmed against the Round 2 sections):
  - 17 conflicts, which includes SD's concession to QA.
  - 22 connections.
  - Per reviewer, conflicts/connections: SD 3/3, NC 3/4, PP 2/4, FL 3/4, QA 3/3, BA 3/4.
- Cause: the page counts each connection once per colleague it names, and it moves the concession into the "connection" bucket. The small caption under the matrix does disclose this. The headline sentence and the row labels do not, and the page never shows the 17 and 22 that the source reports.
- Fix: either show the source totals in the headline, or label them as "pair-links" and not "connections". Using the `round2_engagement` data that the builder never reads would give the correct per-reviewer figures.

**A3. The review date is not in the source.**
- HTML: "Review date 2026-12-03" appears in the masthead and the footer, hard-coded as `REVIEW_DATE`.
- Source: `viz-data.json` meta says "No review date appears in the review files."
- Fix: say "Report generated 2026-12-03", or drop the date.

**A4. A builder or extractor note is shown to readers as if it came from the review.**
- HTML: the Disagreement 2 panel prints "Five-way split; grouping into A and B is for display only. See position_a and position_b per reviewer attribution."
- Source: SYNTHESIS.md has no such text. It is an internal note, and it names JSON field names.
- Fix: suppress `other_positions` when it is not a "XX:" position line.

Not counted as errors, but worth knowing:
- The masthead stat reads "Blocking (Round 1)" and shows 6. The default Viz 1 view shows 8 after cross-examination, or 7 once A1 is fixed. Top 5 shows 4. See U8.
- Rank 5 is counted as BLOCKING in the "4 BLOCKING, 1 MAJOR" Top 5 line. Its own card shows both BLOCKING per SD and MAJOR per QA/FL. This matches SYNTHESIS.md.

## 2. Usability issues

**U1. MUST-FIX: the unresolved disagreements are buried and unlabeled.**
- The masthead says "6 Unresolved disagreements", but that number is not a link.
- The six positions-versus-positions panels exist only after you click one of six small numbered buttons. Those buttons sit under the engagement matrix, in a section titled "Reviewer engagement", with no visible heading.
- By default nothing is shown. A first-time reader will not find the board's actual escalated decisions.
- Fix: give the disagreements their own section with a heading. Show them expanded by default, or at least show the question and the decision for each. Link the masthead stat to the section.

**U2. SHOULD-FIX: clicking a finding chip appears to do nothing.**
- Every "SD 3" or "QA 1" chip in Top 5, Viz 2 and the engagement lists calls `selectFinding`. That sets state and adds a "Selected: X [show in table] [clear]" tag in the sticky bar. It does not scroll, and it does not open anything near the click.
- The table row is opened far below, so the reader sees no result.
- Fix: scroll to and open the row, or show the finding text inline.

**U3. SHOULD-FIX: the filter bar claims more than it does.**
- Its region is labeled "Filters. They apply to every chart on the page."
- In practice:
  - Search, "Changed in Round 2 only", and the flow buttons affect only the table at the bottom. Viz 1 and Viz 3 ignore them, and the Viz 2 list ignores the flow buttons.
  - The severity filter only dims Viz 1 bars.
  - "Showing N of 30" in the sticky bar counts table rows only.
- A reader who types in the search box sees nothing change on screen.
- Fix: say what each control affects, or move the table controls into the table section.

**U4. SHOULD-FIX: the matrix has dead clicks and a hidden result.**
- Empty cells have `cursor:pointer` and a hover outline, because `.hit` applies to every cell. They have no click action. About 14 of the 30 off-diagonal cells have no engagement; I did not recount.
- Clicking an active cell opens the details panel below the 730px-tall SVG, with no scroll. The sticky bar covers part of the view. The click can look like it did nothing.

**U5. SHOULD-FIX: the matrix column headers (builder-reported, confirmed).**
- `.colh .hit{fill:none}` at line 113 means the rect has no pointer area. Clicks, cursor and tooltip work only on the roughly 20px glyph, not on the 100x40 box.
- Nothing shows that the letters are controls. There is no border or fill.
- Fix: use `fill:transparent`, or set `pointer-events:all`, and add a visible affordance.

**U6. SHOULD-FIX: the disagreement highlight on the matrix is unexplained and misleading.**
- Selecting a disagreement draws dashed outlines on every cell where both reviewers appear in that disagreement. This includes cells for pairs that never engaged each other. The legend does not explain the dashed style.
- Fix: highlight only the real engagement cells, or add a legend entry.

**U7. SHOULD-FIX: Viz 1 mixes two scales.**
- The ALL row uses a 0–30 scale and the six reviewer rows use 0–8. The widths look comparable but are not.
- Only the muted 15px caption explains this.
- Fix: put the scale on each row, or remove the ALL row from the bar chart and show it as a number.

**U8. SHOULD-FIX: three different BLOCKING numbers with no reconciliation.**
- The masthead shows 6, labeled Round 1. The default Viz 1 view shows 8, or 7 after A1. Top 5 shows 4.
- Each has a reason, but nothing on the page connects them. The page also defaults to the "After cross-exam" view while the masthead stat is Round 1.

**U9. SHOULD-FIX: the visual hierarchy puts the analysis ahead of the answer.**
- Three meta-analysis charts come before Top 5, and Top 5 is fourth. Top 5 is the section a reader most needs.
- There is no section navigation on a long page.
- Fix: move Top 5 and the disagreements first, and add anchor links in the sticky bar.

**U10. SHOULD-FIX: the sticky bar is crowded and jargon-heavy.**
- It carries a lot of controls and wraps to two or three rows, which is tall. It stays on screen at all times, so it eats viewport.
- The reviewer chips show only two-letter codes (SD, NC, ...). The meaning appears only in tooltips and later legends.
- The double-click and shift-click "isolate" hint appears only in a hover tooltip on reviewer chips. Severity chips behave the same way but have no hint.
- `scrollIntoView` for "show in table" and "See disagreement" has no scroll offset, so the target can land under the sticky bar.

**U11. SHOULD-FIX: the SVGs are weak on small screens and for assistive tech.**
- Both are drawn in a 1060px viewBox with 12–14px text. They scale down to about 4–5px on a phone. The matrix is the worst case.
- The SVGs carry `role="img"` while containing focusable `role="button"` groups. Screen readers treat the children as presentational, so the buttons are lost.

**U12. SHOULD-FIX: `role="list"` on a container of buttons (builder-reported, confirmed).**
- The Viz 2 `.lrows` container has `role="list"` at line 838, but its children are `<button>` elements with no `listitem` role. This is invalid ARIA, and assistive tech may announce an empty list.
- Fix: remove the role, or wrap each row in `<li>`.

**U13. NICE-TO-FIX: Top 5 trail rows ignore the Round toggle.**
- In the "Original findings" list they always show "MAJOR to MAJOR" stamp pairs, even when nothing changed. They also ignore the Round 1 view toggle.

**U14. NICE-TO-FIX: leftover and cosmetic items.**
- Builder-reported dead code is confirmed. Line 633 has `if(rv.from_severity!==f.severity&&!/^\w+/.test('')) {}`, a no-op. Line 965 has `&&!(e.type==='connection'&&false)`, also a no-op.
- Builder commentary shows in the UI. Examples are the Viz 2 caption "A flow diagram was not drawn: with so few severity changes it would be one wide unchanged ribbon" and the DATA comment about the spec's 22 MAJOR.
- The E and C keyboard shortcuts in the Top 5 section do not check modifier keys. Ctrl+C and Ctrl+E therefore collapse or expand all cards.
- A focusable `<sup tabindex=0>` dagger sits inside a `<button>`.
- `aria-controls` points at a trail element that does not exist while the card is collapsed.
- Much of the text is 12–14px (stamps at 13px, matrix labels at 12px). This is fine on a desktop but weak for projection.
- The card header area is clickable but has no pointer cursor.

## 3. Verdict

**Not ready to show. It needs one more pass.**

The data layer is sound. All 30 findings, the Round 1 severities, the Top 5 and the six disagreements are faithful to the sources. The accuracy problems are narrow, but they are real:
- A1 misstates a partial upgrade (PP-4) as a full one, and it changes the headline counts.
- A2 shows engagement totals that differ from the source.
- A3 shows a review date the sources do not give.
- A4 leaks an internal note into the disagreements panel.

The one MUST-FIX usability issue is that the disagreements, which are a core part of the review's output, are hidden behind unlabeled buttons.

A reasonable fix list:
1. Fix A1 through A4 first. They are all small code changes.
2. Surface the disagreements (U1).
3. Fix the dead-click and navigation issues (U2, U4, U5).
4. Fix the filter scoping and labels (U3, U10).
5. Then address the SHOULD-FIX list.
