# 0010 · Published numbers are a frozen, dated snapshot

**Status:** accepted

## Context
The aggregate numbers of the search — postings seen, analyses, documents sent, the agent's evaluation —
change every day while the search runs. The repository first treated them as figures to keep current: a
skill recomputed them from the private system and was meant to run monthly and before every announcement.
That had four problems:

- **Two contracts that contradict each other.** A page that says "as of" a date and a procedure that keeps
  moving that date cannot both be true for long.
- **The source is not kept for this purpose.** The private system is not public, its history exists to run
  the search, and it is not kept to feed public figures. A refresh that depends on it can stop being
  possible.
- **A figure ages while it is displayed as fixed** — the question the metrics audit asks of every column
  ([lesson](../lessons.md#one-column-one-question)), here asked of the published page.
- **A refresh can mix searches.** Recomputing after a search ends would count processes that belong to a
  different period, and the figures would mean less, not more.

## Decision
The numbers are measured **once**, on 2026-10-14, read only, and published as a snapshot of that day:

1. `docs/numbers.yaml` holds the snapshot with its `as_of` date; every page, poster and card that shows a
   figure states that date.
2. Nothing recomputes it. The skill that did so is retired; how each figure was measured stays written in
   [`metrics.md`](../metrics.md#repository-numbers), in the past tense.
3. `scripts/check_numbers.py` stays: it does not recompute anything, it checks that every page agrees with
   the snapshot — figures and date.
4. Live counts of this public repository (the number of decision records) are not part of the snapshot:
   the check counts them from the folder.

## Consequences
- A reader sees one consistent picture with its date, and no figure pretends to be current.
- The figures can be checked for consistency, not reproduced: once the private history changes or is
  removed, nobody can recompute them. They are attested, not auditable from outside.
- A later snapshot, if the owner ever wants one, is a new decision with a new date — never an overwrite.
- What to keep from a finished search before its data is removed is not decided here; it is a separate
  [proposal](../proposals/end-of-search-closure.md).
