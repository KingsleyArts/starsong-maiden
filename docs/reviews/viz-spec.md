# Visualization Spec — Design Review Board, interactive report

Target file: `review-viz.html` (single file, vanilla JS and inline SVG, no external assets). Read from the back of a classroom, so minimum 18px body text and 14px minimum for chart labels.

## 0. Read this first (builder)

- `reviews/viz-data.json` did NOT exist when this spec was written (Phase 1 runs in parallel). This spec was written from the six review files and SYNTHESIS.md. Field names below are the logical fields the builder needs. Map them to the real keys in viz-data.json once it exists. If a field is missing, derive it from the review markdown. Do not invent data.
- Logical fields used:
  - `finding`: `id` (e.g. "SD-3"), `reviewer`, `number`, `title`, `r1_severity`, `final_severity`, `status` (one of intact, strengthened, weakened, upgraded, downgraded, withdrawn), `r2_note`, `round2_refs` (list of finding ids that engaged it).
  - `engagement`: `from`, `to`, `type` (conflict, connection), `from_finding`, `to_finding`, `summary`.
  - `top_issue`: `rank`, `title`, `severity`, `flagged_by` (reviewer plus finding numbers), `outcome` (SURVIVED, STRENGTHENED, WEAKENED), `detail`, `cross_exam`.
  - `disagreement`: `id`, `title`, `positions` (reviewer, argument), `decision`.
- Reference counts the builder can verify against (from Round 1 headers): 30 findings total, 6 BLOCKING, 22 MAJOR, 1 MINOR (Player Psychologist 5). Per reviewer BLOCKING/MAJOR/MINOR: SD 1/4/0, NC 1/4/0, PP 0/4/1, FL 2/3/0, QA 1/4/0, BA 1/4/0. SYNTHESIS lists 6 unresolved disagreements. If viz-data.json disagrees, the JSON wins, but flag the mismatch in a code comment.
- Visual language (inherit from the Round 4 report so the two files feel like one product): background #16181D, panels #1F232B, text #E8E6E1, muted #8A8F98, hairlines #2A2F38. Severity is the only color: BLOCKING #E5484D, MAJOR #F5A623, MINOR #5A6270. Reviewers are never colored; they are identified by label, position, or outline chip. Severity tags are outlined stamps (1px border, transparent fill, letterspaced small caps). No emoji, no gradients, no shadows, radius max 4px. Animation: none beyond a 150ms opacity change on hover/filter, and nothing at all under `prefers-reduced-motion`.
- Reviewer short codes used on chart labels: SD, NC, PP, FL, QA, BA. Always show the full name in tooltips and in the legend.

## Page layout (top to bottom, single column, max-width 1100px, 64px between sections)

1. Sticky filter bar (shared state for viz 1, 2, 3, 5; see viz 5)
2. Viz 1 Severity breakdown
3. Viz 2 Finding flow
4. Viz 3 Reviewer engagement matrix
5. Viz 4 Top 5 drill-down
6. Viz 5 Findings table

Rationale for order: counts (how bad), then movement (what changed), then who clashed (why), then the five issues that matter (what to fix), then the full searchable evidence. Viz 4 is the centerpiece and is visually the largest block; if the builder must choose between polish on viz 4 and any other, polish viz 4.

Five visualizations, not six. The cross-examination network was cut (see "Cut" at the end).

## Shared interaction state

One global state object: `{ reviewers: Set, severities: Set, rounds: Set, selectedFindingId, selectedPair }`.
- `reviewers`: default all six. `severities`: default all three. `rounds`: default {R1, R2} (R1 means severity as first filed, R2 means severity after cross-examination).
- Every viz re-renders from this state. Filtered-out marks dim to 15% opacity, they do not disappear (layout must not jump).
- `selectedFindingId` is set by clicking any finding anywhere (flow node, table row, drill-down trail). Selecting highlights that finding in all views and scrolls the table row into view without hijacking the page scroll position of the user's current view (use a small "Selected: SD-3 · show in table" chip in the sticky bar instead of auto-scroll).
- A "Reset filters" text button in the sticky bar clears all state.

---

## Viz 1. Severity breakdown (aggregate plus per reviewer)

**Shows:** how the 30 findings distribute across BLOCKING, MAJOR, MINOR, in total and per reviewer, and how that distribution moved after cross-examination.

**Chart type:** horizontal stacked bars, one row per reviewer (6 rows) plus an "ALL" row on top, separated from the reviewers by a hairline. Each bar is segmented BLOCKING, MAJOR, MINOR in that left-to-right order. Segment width is proportional to count on a shared x-axis (0 to 8 for reviewers, the ALL row is drawn on its own scale 0 to 30 and labeled so; do not mix scales in one axis).

**Round toggle (local control above the chart):** a two-state segmented control "As first filed (Round 1)" / "After cross-examination". Default: After cross-examination. When switched, segments animate nothing; they re-render instantly. Beside each bar, show a small delta text such as "+1 BLOCKING" only in the after-cross-exam state, in muted text, when the count changed against Round 1. Gap to resolve from the data: some Round 2 revisions are partial (e.g. PP 4 upgraded to BLOCKING "for the Stone Observatory part only", FL 5 "toward BLOCKING"). Rule: use the `final_severity` field exactly as extracted; if a finding is a partial upgrade, keep its R1 severity in the bar and add a dagger marker in the tooltip. Do not round partial upgrades up.

**Data:** `finding.reviewer`, `finding.r1_severity`, `finding.final_severity`.

**Labels:** count printed inside each segment (min 18px) when the segment is wide enough, otherwise outside to the right. Row label on the left: short code bold, full name muted underneath.

**Hover:** segment shows tooltip "Systems Designer · MAJOR · 4 findings" and lists the finding titles (one line each, truncated at 60 chars). Cursor stays default (hover is informational).

**Click:** clicking a segment toggles that reviewer+severity combo as a filter (sets `reviewers` to that reviewer and `severities` to that severity). Clicking again resets. This is how the chart acts as a filter control for the table.

**Filter response:** rows for deselected reviewers dim; segments for deselected severities dim.

**Size and position:** full width, about 420px tall (7 rows at about 48px, plus axis and toggle). Section 2 of the page, directly under the sticky bar. A single-sentence takeaway line above the chart, generated from data, e.g. "6 BLOCKING, 22 MAJOR, 1 MINOR. Every reviewer except PP filed at least one BLOCKING." (Compute, do not hardcode.)

---

## Viz 2. Finding flow (Round 1 to cross-examination outcome)

**Shows:** what happened to every finding between Round 1 and the end of cross-examination: held, strengthened/upgraded, downgraded, weakened, or withdrawn. This answers "did cross-examination change anything".

**Chart type:** a three-column Sankey-style flow drawn in SVG.
- Left column: Round 1 severity (BLOCKING, MAJOR, MINOR nodes, heights proportional to counts, 6 / 22 / 1 as reference).
- Middle column: cross-examination outcome (UNCHANGED, UPGRADED, DOWNGRADED, WEAKENED, WITHDRAWN). Only draw outcome nodes with count above zero. Outcome nodes use a neutral muted outline, not color.
- Right column: final severity (BLOCKING, MAJOR, MINOR, WITHDRAWN).
- Ribbons are colored by the final severity of the finding (the only use of color), at 60% opacity, with a 1px outline in the same color so they survive projector washout.
- If fewer than about 3 non-UNCHANGED findings exist in the data, replace the Sankey with a simpler "change list": a short table of only the findings that moved, with arrow glyphs written as text ("MAJOR to BLOCKING"). Do not draw a Sankey where 90% of the flow is one fat unchanged ribbon; it would say nothing. The builder should decide at build time from the data. Based on the review files, expect roughly: upgrades (QA 3 to BLOCKING, SD 5 bridge component split to BLOCKING, PP 4 partial, FL 5 partial), downgrades or narrowing (SD 4 borderline, NC 4 sub-point, NC 2 sub-point withdrawn, FL 2 claim narrowed), so the Sankey is probably justified, but verify.

**Data:** `finding.r1_severity`, `finding.status`, `finding.final_severity`.

**Hover:** over a ribbon, tooltip lists the findings in it: "QA-3 The branch lock has holes. MAJOR to BLOCKING." Other ribbons dim to 25%. Over a node, tooltip shows the node count and its share.

**Click:** click a ribbon to set the global `severities`/`selectedFindingId` filter to that group; the table (viz 5) then shows only those findings and the sticky bar shows the chip "Flow: MAJOR to BLOCKING (2)". Click empty space to clear.

**Filter response:** respects `reviewers` (ribbons composed of filtered-out reviewers dim). Ignores the `rounds` filter (the whole point is both rounds).

**Annotations (static, from SYNTHESIS):** a muted caption under the chart: "Of the top 5 issues: 1 survived intact, 3 strengthened, 1 survived with priority contested" (derive from `top_issue.outcome`; adjust if the data says otherwise). This ties the flow to the drill-down.

**Size and position:** full width, about 440px tall, section 3.

---

## Viz 3. Reviewer engagement matrix (agreement and clash)

**Shows:** who challenged whom (conflicts), who built on whom (connections), and where the board is still split. This one chart replaces both an agreement matrix and a network (same data, clearer at six nodes with about 30 edges).

**Chart type:** a 6 by 6 directed grid. Rows are the reviewer who wrote the Round 2 point ("from"), columns are the colleague addressed ("to"). The diagonal is blank with a hatched fill (reviewers do not cross-examine themselves). Row and column order are identical and fixed: SD, NC, PP, FL, QA, BA.

**Cell encoding (no color, since color belongs to severity):**
- Each cell contains up to two small marks side by side: a solid square sized per count for CONFLICT, and an outlined square for CONNECTION. Numbers printed inside (18px). A cell with zero of a type shows nothing for that type.
- Cells where the pair clash in both directions (A challenged B and B challenged A) get a 2px heavier border and the label "MUTUAL" in 12px small caps in the cell corner. Highlight these: they are the active disagreements.
- A legend above the grid: solid square = "argued against", outlined square = "built on / combined with". A third legend line: heavy border = "challenged each other".

**Marginal totals:** at the right end of each row, show "raised N conflicts, M connections"; under each column, "received N, M". This shows who is the lightning rod. (Compute from data; in the review files, NC, SD and BA are the most frequently challenged.)

**Data:** `engagement.from`, `engagement.to`, `engagement.type`, `engagement.summary`, `engagement.from_finding`, `engagement.to_finding`. Note: Round 2 CONNECTIONS often combine two colleagues in one point (e.g. QA's "With Systems #2 and Psychologist #3"). Count such a point once per colleague named, and mark those cells with a small asterisk and the tooltip "joint point with SD". Document this counting rule in a footnote under the chart.

**Hover on cell:** tooltip with the pair and counts, "SD to QA: 0 conflicts, 1 connection" plus a one-line summary of each engagement (truncated to 100 chars). Hover on a row or column header highlights that whole row/column and dims the rest.

**Click on cell:** opens a detail panel directly below the matrix (inline, not a modal; modals are hard to dismiss on a projector). The panel shows each engagement in that cell: the reviewer's argument (full summary text), the findings it references as clickable finding chips (clicking a chip sets `selectedFindingId`), and the type stamp. Click the same cell or press Escape to close. Clicking a column header sets `reviewers` to that reviewer so the table shows only their findings.

**Disagreement strip (under the matrix):** the 6 unresolved disagreements from SYNTHESIS as a row of six compact numbered buttons ("1 Friendship scope", "2 Branch lock fix", "3 Armor and small dungeons", "4 Act 2 free order", "5 Systems before greybox", "6 Where to test onboarding"). Clicking one highlights the cells in the matrix involving the reviewers on that disagreement (outline only, heavier border) and expands a two-column "position vs position" panel for it (for disagreements with more than two reviewers, e.g. #2 has five, list positions as stacked rows with reviewer chip left, argument right). The escalated decision is shown at the bottom of the panel in bold. This is the only place the "unresolved" label appears; do not duplicate in the table.

**Filter response:** the `reviewers` filter dims rows/columns of deselected reviewers (does not remove). Severity and round filters do not apply here.

**Size and position:** full width. Grid cells about 110px square (6 x 110 = 660px plus row labels and marginals, fits inside 1100px). Total height about 800px including the strip and the detail panel when open. Section 4.

---

## Viz 4. Top 5 issues drill-down (the centerpiece)

**Shows:** the five synthesis issues, ranked, each expandable to the whole evidence trail: who flagged it, what the original findings said, what was argued in Round 2, and final status.

**Pattern:** five full-width expandable cards stacked vertically (accordion, multiple can be open at once). Collapsed state shows (reading left to right): oversized rank numeral (90px, muted, 25% opacity), severity stamp, the one-line problem statement (28px), reviewer chips (outlined, labeled with the finding number, e.g. "QA 1", "SD 5"), and an outcome stamp: SURVIVED / STRENGTHENED / WEAKENED (neutral outline, not colored). Issue 5 has a mixed severity (BLOCKING per SD, MAJOR per QA and FL); show both stamps side by side with a tiny "per SD" / "per QA, FL" caption, and show the outcome as "SURVIVED, PRIORITY CONTESTED".

**Expanded state (the trail), in this order, separated by hairlines:**
1. DETAIL: the synthesis detail paragraph (verbatim in substance).
2. ORIGINAL FINDINGS: one row per flagging reviewer finding, with the stamp for that finding's R1 severity, the reviewer's title for it, and a one-line problem summary. Each row has a "Round 1 to final" mini-marker: R1 severity stamp, text "to", final severity stamp (stamps are the same shape, so an unchanged finding shows two identical stamps, which is itself informative).
3. CROSS-EXAMINATION: the Round 2 arguments that touched this issue, grouped as three subheads: CONFLICTS, CONNECTIONS, REVISIONS. Each item names the reviewer and the colleague, with the finding refs as chips. Pull from `engagement` where `to_finding` or `from_finding` belongs to this issue, plus `finding.r2_note` for revisions.
4. FINAL STATUS: the outcome stamp plus the SYNTHESIS cross-examination sentence. If the issue links to an unresolved disagreement (issue 3 links to disagreement 2; issue 5 links to disagreement 5; issue 4 has none; issue 1 none; issue 2 none), show a link button "See disagreement N", which scrolls to and opens that panel in viz 3.

**Interactions:**
- Click anywhere on the collapsed card header (or press Enter/Space when focused) to toggle. Chevron is drawn as a text character with `aria-expanded` set; no icon fonts.
- Hovering a reviewer chip highlights that reviewer's row in viz 1 and their row and column in viz 3 (sets a transient hover state, not persistent).
- Clicking a reviewer chip sets `selectedFindingId` to the specific finding and opens its row in viz 5.
- Keyboard: Up/Down moves focus between cards; "E" expands all, "C" collapses all (also available as two text buttons "Expand all" / "Collapse all" above the cards).

**Data:** `top_issue.*`, `finding.*` for the referenced findings, `engagement.*` filtered to those findings.

**Filter response:** cards respond to the `reviewers` filter by dimming cards that none of the selected reviewers flagged (not removing them); severities filter dims cards whose severity is excluded. The rounds filter does nothing here (the trail is inherently both rounds).

**Size and position:** full width. Collapsed card about 150px tall (5 cards, about 800px). Expanded cards grow to about 700 to 900px. Initial state: issue 1 collapsed, all collapsed; do not auto-open anything, but show a muted instruction line "Select an issue to see the full trail." Section 5, placed after the matrix so the reader has seen the cross-examination pattern first.

---

## Viz 5. Findings table (filter and sort, the full evidence)

**Shows:** every finding (30) with its trail, searchable, for anyone who wants to check a claim. This is the home of all filtering and sorting.

**Pattern:** a dense filterable, sortable table with expandable rows, plus a sticky filter bar that sits at the top of the page (position: sticky, top 0, below it a hairline) and drives the whole report.

**Sticky filter bar controls (all are toggle buttons, keyboard accessible, 44px touch/click targets):**
- Reviewer: six outlined chips (SD NC PP FL QA BA). Click toggles; shift-click or a "Only" affordance isolates one (double-click a chip to isolate).
- Severity: three stamps (BLOCKING, MAJOR, MINOR) as toggles.
- Round view: "Round 1 severity" / "After cross-examination" (sets which severity the table shows and sorts by; same semantic as the toggle in viz 1, kept in sync).
- Search box: free-text over finding title and problem text (case-insensitive, debounced 150ms).
- "Changed in Round 2 only": a checkbox that keeps only findings with a status other than intact.
- Result count: "Showing 14 of 30".
- Reset filters.

**Columns:** ID (e.g. QA-3), Reviewer, Severity stamp (per round view; if R1 and final differ, show both stamps with "to" between), Title (one line, 18px), Status (neutral text: intact / strengthened / upgraded / downgraded / withdrawn), In top 5 (shows "#2" if it feeds a top-5 issue, blank otherwise).

**Sorting:** click a column header to sort, click again to reverse, third click returns to default. Default sort: severity descending (BLOCKING first), then reviewer order SD NC PP FL QA BA, then finding number. The sorted column shows an up/down arrow as text characters. Only one sort key at a time (secondary key is always the default order, to keep behavior predictable).

**Row expansion:** click a row to expand it in place. The expansion shows the full finding text (problem, source, risk as present in the file), then that finding's Round 2 notes: conflicts it was involved in, connections, and revisions, each with reviewer and colleague chips. Multiple rows can be open. Expansion state survives re-sort and filter but collapses when the row is filtered out.

**Hover:** row background lifts to #1F232B. Hover on the "In top 5" cell shows the issue title.

**Click behaviors from other charts:** when `selectedFindingId` is set from another viz, the matching row gets a 2px left rule in #E8E6E1, expands, and the sticky bar shows the selection chip with a "show in table" link that scrolls to it.

**Data:** all `finding.*` fields, `finding.round2_refs`, `top_issue` ids for the "In top 5" column.

**Empty state:** if filters yield zero rows, show "No findings match. Reset filters." with the reset button.

**Size and position:** full width, last section. Row height 56px collapsed (about 1700px for 30 rows; do not paginate, but cap the visible table area with the page scroll, not an inner scroll box, since nested scrolling is awkward on a projector). Mobile is not a target.

---

## Cross-view highlights (summary)

| Action | Result |
|---|---|
| Click severity segment (viz 1) | sets reviewer + severity filter, table updates |
| Click Sankey ribbon (viz 2) | filters table to that movement group |
| Click matrix cell (viz 3) | opens engagement detail panel, finding chips set selection |
| Click disagreement button (viz 3) | highlights matrix cells, opens position panel |
| Hover reviewer chip (viz 4) | transient highlight in viz 1 and 3 |
| Click finding chip anywhere | selects finding; table row expands |

## Accuracy rules for the builder

- Every number printed on a chart is computed from the JSON at load time, never hardcoded. Takeaway sentences are templates filled from data.
- Every tooltip, argument and trail item is verbatim-in-substance from the review files (trim for length with an ellipsis, never reword).
- Severity stamps must use `final_severity` or `r1_severity` exactly as extracted; partial upgrades stay at the R1 level with a dagger note (see viz 1).
- Reviewer attribution must always resolve through the `reviewer` field; never infer it from position in the page.
- If a field is missing for a finding, show "not recorded" in muted text. Do not leave blank and do not guess.

## Accessibility and projector notes

- Every chart has a visible text title and a one-sentence takeaway. Every SVG has `role="img"` with an `aria-label` that states the same takeaway, and the data is also reachable as the table in viz 5.
- Never encode meaning in color alone: severity stamps always contain the word. Matrix marks differ by fill (solid vs outline), not hue.
- Contrast: muted text #8A8F98 on #16181D is acceptable only at 18px and above; do not use it below that size.
- All interactive elements are reachable by Tab, with a 2px #E8E6E1 focus outline.

## Cut (and why)

- **Cross-examination network (node-link graph):** dropped. It carries the same information as the engagement matrix (who engaged whom, and with what type), but with six nodes and roughly 40 edges a force or circular graph turns into a tangle of crossing lines that cannot be read from the back of a room. The matrix gives exact counts, supports the "mutual challenge" highlight, and gives a cell to click for the actual argument. Keeping both would be the same insight twice.
- **Per-round filter as a separate visualization:** folded into the shared filter bar rather than a separate chart.
- **Timeline or reviewer-by-theme heatmap:** not built. The data has no time dimension beyond two rounds (covered by viz 2), and thematic clustering would require the builder to invent categories the reviews don't state.
