# Proposal · Closing a search: keep the insights, then remove the data

**Status:** proposed — not decided, not built. The search is still running; this page only states the
problem and a first design, so the decision can be made when the search ends.

## The problem

While the search runs, the private system holds personal data it needs: postings, employers, contacts,
conversations, analyses, sent documents. When the search ends — an offer accepted — most of it has no
reason to stay, and keeping it is a risk. But it is also the only record of what worked. Removing it
without reading it first throws away the answer to questions a next search would ask: which kind of role
returned calls, through which channel, with which fit.

The published numbers are already frozen ([ADR 0010](../decisions/0010-published-numbers-are-a-frozen-snapshot.md));
this proposal is about the private data behind them.

## A first design: four steps, in this order

### 1 · Close every open process

Every entry still open is closed with who closed it and why, in the closed vocabulary
([state machine](../state-machine.md)): the accepted offer, the withdrawals it causes, the silences. An
insight computed over open processes would undercount the slow ones.

### 2 · Compute a closing report — aggregates only

A script reads the pipeline and the triage file and writes a report with no employer, person, posting or
date of a single case. First questions, each answered from fields the schema already has
([`pipeline-entry.schema.json`](../../examples/schemas/pipeline-entry.schema.json)):

| Question | Fields |
|---|---|
| Which role families returned a reply from a person, and at what rate? | `family`, `state`, `history` |
| Which channels worked: job board, applicant system, public sector, direct contact? | `channel_type`, `submitted_via`, `direct_contact` |
| Did a higher fit band mean more calls? | `fit`, `fit_detail`, `state` |
| Was the call probability calibrated? (Brier score over every closed process) | `call_probability`, outcome |
| How long did replies take, by channel? | `sent`, `history` |
| Which gaps appeared most often in the postings — what to study next | `gaps` |
| Who closed processes, and why: employer, job board, own closure | `closed_by`, `closure_reason` |
| How did the agent do: recommendations kept, discards reopened, audits that dropped a pick | triage verdicts and their outcomes |
| Which owner rules changed during the search, and what each change reopened | dated owner rules |

Small groups are reported as counts, not rates, and a group below a minimum size is merged into "other":
a rate over three cases is noise, and a group of one can identify a case.

### 3 · The owner reads and approves the report

Like every document the system produces, the report is read in full by the owner before anything is
removed. What the owner wants to keep beyond it — a lesson, a rule, a fragment of the CV library — is
moved to where it belongs first.

### 4 · Remove, then verify

What is removed: postings, employer registry, contacts, conversations, analyses, application folders and
sent documents, and the history that contains them. What stays: the closing report, the fact library and
its fragments (the candidate's own career), the owner rules, the skills and scripts, the lessons. A last
check searches what remains for the removed categories, and the removal is recorded with its date.

## Open questions

- **History.** Removing files does not remove them from the version history. Rewriting the history, or
  starting a new repository from what stays, is a decision with its own cost.
- **Where the report lives.** In the private system only, or a sanitized summary here — and in that case,
  as a second dated snapshot under a new decision record.
- **When.** Right after the offer is accepted, or after the last response window of the open processes
  expires, so late replies are counted.
- **Before the end.** Some of these questions are useful mid-search. A mid-search report would read the
  same fields without removing anything.
