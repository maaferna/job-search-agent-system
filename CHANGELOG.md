# Changelog

Changes to this public repository. The private system it documents has its own history; the numbers here
are a snapshot of it taken on 2026-10-14 (see [`docs/numbers.yaml`](docs/numbers.yaml)). Versions follow
[semantic versioning](https://semver.org) loosely: a major version changes the structure of the documentation,
a minor one adds a document, a mechanism or an image, a patch fixes text or numbers.

## [Unreleased]

**Documentation**
- The README opens with the overview poster and the headline numbers in English; the architecture poster
  moves to [`docs/architecture.md`](docs/architecture.md). *Who did what* and the status line come before
  the first screenshot, and the numbers table lists outcomes before activity.
- Screenshots where the process is explained: a tailored CV and the *today* view in the life of a posting,
  the funnel view in the metrics page.
- One name per thing: *per-application gate*, *response window*; *live discard* added to the glossary.
- The state machine shows withdrawals and replies after an own closure; the agent's boundaries are stated
  as a policy, with a link to the harness rules that would enforce them; the metric on discards is read as
  a lower bound on disagreement, not an accuracy.
- ADRs 0004–0006 name the checks that implement them.
- Tailoring a CV to each posting is stated as a central capability: a new point in the README (both
  languages), the composition step of the life of a posting rewritten as what the agent proposes and what
  the owner decides, and *variant*, *recipe* and *composition report* in the glossary. The overview poster
  shows the same step: one tailored CV per posting, proposed by the agent.
- Diagrams corrected after a review by four reviewer agents (recruiting, information design, agent
  engineering, governance): the README flow (a posting the owner does not authorize
  stays in triage; owner and script steps are colored), the red routes of the gate and the post-approval
  NO-GO in the life of a posting, `prepared → discarded` in the state machine, and the way back from
  operations to facts through the owner. New: a sequence diagram from GO to submission.
- The approval claim is stated with its limits: recorded as a fingerprint only since late September 2026,
  and one document sent by accident with a CV approved for another employer. *What is not audited* adds
  unchecked state transitions, unlogged gate runs and the recent approval record.
- Lessons open with a map of which failure produced which control, and which controls came from design
  instead; a fourteenth lesson (a role hidden to raise coverage) gives ADR 0007 its origin.
- The agent's boundaries show what keeps each one today — script, instruction or the owner — and the
  proposed hardening; the weakest row, the approval command, is named.

**Numbers and posters**
- Numbers are a frozen snapshot of 2026-10-14 ([ADR 0010](docs/decisions/0010-published-numbers-are-a-frozen-snapshot.md)):
  every page, poster and the social card states the date, and the `refresh-numbers` skill is retired.
  A [proposal](docs/proposals/end-of-search-closure.md) states how a finished search could keep its
  insights before its data is removed; nothing of it is decided.
- The figures were measured once, before the snapshot was frozen. The count of recommendations
  dropped after authorization was corrected (one prepared application had been counted as dropped) and
  relabeled: dropped at the posting audit *or before sending*.
- Posters: the overview shows triage and pipeline as two populations, replaces the 0.6 % ring with an
  agent-vs-owner matrix, a ratio of discards per document sent instead of an unverifiable "0", and a list
  of what is not checked; neither poster claims any longer that every check came from a failure; neither
  the architecture poster nor the social card puts the gate in the funnel's quantity row any longer.

**Examples**
- The `compose-cv` skill, translated from the private original: the eighth example skill.
- An invented composition report for the example Data Engineer application: family, choices with their
  reasons, deviations from the recipe, coverage against the showcase CVs and open gaps.

## [1.0.0] — 2026-10-13

First public version.

**Documentation**
- README with a summary for non-technical readers in Spanish, a one-page architecture poster, the board and
  the measured numbers.
- Architecture, the life of a posting, the state machine, audits, quality controls, metrics, the agent's
  operating model, lessons from real failures, a glossary, and nine architecture decision records.

**Examples and code**
- Invented example data with its JSON Schema, seven agent skills and local-model prompts translated from the
  private system, the Claude Code settings and hooks, and a compiling LaTeX library of fragments and
  compositions.
- Reference implementations of six mechanisms, written from scratch, with tests.

**Images**
- Board screenshots and CV previews generated from invented data, the architecture poster, the overview
  poster and the social card — each one regenerated by a tool and covered by a manifest.

**Maintenance**
- Four skills in `.claude/skills/`: `doc-review`, `refresh-numbers`, `publish-check` and `new-adr`.
- `SECURITY.md` (how to report published data privately) and `CITATION.cff`.

**Checks (CI and `make check`)**
- Sanitization gate over text and the visible text of images, links and anchors, published numbers against
  one source, spelling, the example data against its schema, unit tests and the rendered-page test.

[1.0.0]: https://github.com/maaferna/job-search-agent-system/releases/tag/v1.0.0
