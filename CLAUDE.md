# Starsong Maiden

Project guidance for Claude.

## Starsong Maiden design context

On every wake for Starsong Maiden, start design lookup with `docs/gdd_index.md`. Open only the section files needed for the assigned task. Never open, search, summarize or load `docs/gdd_full.md` or `docs/archive/`, even for reviews. Treat the indexed sections as authoritative. Use a specific supporting file only when the task requires it. Avoid recursive reads, broad searches and GDD wildcards. If a section is missing, report the gap. Cite the section path in handoffs instead of pasting the design text. These rules override general GDD review guidance.

## Keeping the GDD sections in sync with gdd_full.md

`docs/gdd_full.md` is the source the section files are built from. When it is updated, the section files must be remade from it:

- Regenerate every section file the index points to (`docs/gdd_0N_*.md`) from the matching part of `gdd_full.md`, so the sections match it exactly.
- If `gdd_full.md` has new sections, add a section file for each and add a row for it to `docs/gdd_index.md`. If a section was removed or renamed, update or remove its file and its index row.
- Update the revision date line in `docs/gdd_index.md`.

This sync task is the only exception to the rule above against opening `gdd_full.md`: read it only to do the sync, and only when the user asks for it or says `gdd_full.md` has changed. `docs/archive/` stays off limits.
