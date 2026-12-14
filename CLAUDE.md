# Starsong Maiden

Project guidance for Claude.

## Starsong Maiden design context

On every wake for Starsong Maiden, start design lookup with `docs/gdd_index.md`. Open only the section files needed for the assigned task. Never open, search, summarize or load `docs/gdd_full.md` or `docs/archive/`, even for reviews. Treat the indexed sections as authoritative. Use a specific supporting file only when the task requires it. Avoid recursive reads, broad searches and GDD wildcards. If a section is missing, report the gap. Cite the section path in handoffs instead of pasting the design text. These rules override general GDD review guidance.

## Keeping gdd_full.md in sync with the GDD sections

The section files listed in `docs/gdd_index.md` are the source. `docs/gdd_full.md` is generated from them by `scripts/build_gdd_full.py`. Never edit `gdd_full.md` by hand.

- Make design changes in the section files.
- If a section is added, removed or renamed, update its row in `docs/gdd_index.md`. The script reads the section list from the index, in index order.
- Update the `Revised <date> · <name>` line in `docs/gdd_index.md`. The script copies it into `gdd_full.md`.
- Run `python scripts/build_gdd_full.py` to regenerate `gdd_full.md`. It verifies that every section matches and exits non-zero if not. `python scripts/build_gdd_full.py --check` verifies without writing.

None of this needs `gdd_full.md` to be opened, so the rule above against opening it still applies with no exception. `docs/archive/` stays off limits.
