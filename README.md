# Job Search Agent System

[![agent](https://img.shields.io/badge/agent-Claude%20Code-D97757?logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![python](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)](reference/)
[![CI](https://github.com/maaferna/job-search-agent-system/actions/workflows/ci.yml/badge.svg)](.github/workflows/ci.yml)
[![data](https://img.shields.io/badge/data-invented-b8801e)](examples/data/)
[![license](https://img.shields.io/badge/license-CC%20BY%204.0%20%2B%20MIT-blue)](LICENSE)

**An agentic decision-support system for a job search:** capture postings, triage them against explicit
rules, compose a CV for each posting from a library of verified facts, pass it through quality checks and
record every decision — with a human reading and approving every document, and making every submission.
About 15,200 postings seen, 858 analyzed in writing, 78 documents sent (as of October 2026): it discards far
more than it sends.

[Architecture](docs/architecture.md) · [The board](docs/board.md) · [Audits](docs/audits.md) ·
[Quality controls](docs/quality-controls.md) · [Decisions (ADR)](docs/decisions/) ·
[Lessons](docs/lessons.md) · [Glossary](docs/glossary.md) · [Examples](examples/) ·
[Reference code](reference/) · Posters: [overview](docs/img/poster-overview.png),
[architecture](docs/img/poster-architecture.png)

> <a id="lector-no-tecnico"></a>**Para el lector no técnico.** Este repositorio describe un sistema que
> su autor usa a diario para gestionar su propia búsqueda de empleo junto a un agente de IA (Claude Code).
>
> - **Qué hace:** encuentra avisos de empleo, los evalúa contra reglas escritas, arma cada CV solo con
>   datos verificados de su trayectoria, lo revisa con controles automáticos y registra cada decisión.
> - **Un CV distinto para cada aviso:** el agente lee lo que pide el cargo y propone qué destacar
>   (titular, resumen, qué parte de cada experiencia, en qué orden, qué proyectos), explica por qué y
>   declara lo que el perfil no cubre. Los hechos son siempre los mismos; cambia qué se elige y en qué
>   orden.
> - **Quién decide:** ningún documento sale sin que el autor lea y apruebe su texto completo, y el envío
>   siempre lo hace el autor.
> - **No es un bot que postula en masa:** a octubre de 2026, unos 15.200 avisos vistos, 858 analizados
>   por escrito y 78 postulaciones enviadas.
> - **Qué se publica:** el sistema real es privado porque contiene datos personales; aquí está su diseño,
>   con capturas generadas con **datos inventados**.
>
> Para empezar: [el póster](docs/img/poster-overview.png) (en inglés), que lo resume en una página;
> [las lecciones](docs/lessons.md), que cuentan qué falló y qué control nació de cada falla; y
> [el tablero](docs/board.md), que muestra el trabajo diario. Las páginas están en inglés; el
> [glosario](docs/glossary.md) explica cada término.

## What this project demonstrates

<a href="docs/img/poster-overview.png"><img align="right" width="300" alt="Overview poster: motivation, the seven-step workflow with the three human decisions marked, key components, example results from invented data, the funnel from about 15,200 postings seen to 78 documents sent, how the agent's picks and discards were reviewed by the owner, design principles and impact" src="docs/img/poster-overview.png"></a>

- **Governing an agent, not just using one.** Written procedures (skills), explicit boundaries, a human
  approval tied to the exact text approved, and rules the agent must cite with their date
  ([operating model](docs/agent-operating-model.md)).
- **Controls that block, and evaluation that is honest.** Twelve per-application checks, a test that
  compares what a page *shows* with what the data says, a calibrated probability (Brier score), the
  measured reliability of a small local model — and a written list of what is *not* checked
  ([quality controls](docs/quality-controls.md), [audits](docs/audits.md#what-is-not-audited)).
- **One CV per posting, composed, not written.** For each posting the agent reads its requirements,
  picks the closest role family and proposes what to put in front — headline, summary, which variant of
  each role, order, projects, skills — with the reason for each choice and the gaps it cannot cover; the
  owner decides. The facts never change, only their selection: 76 tailored CVs by 2026-10-14, and on the
  [invented example](examples/latex/compositions/applications/2026-10-12-contoso-data-engineer/composition-report.md)
  the tailored CV covers 81 % of the posting's terms against 65 % and 74 % for the two showcase CVs built
  from the same facts ([how a CV is composed](docs/posting-lifecycle.md#6--composition--one-cv-per-posting-proposed-by-the-agent)).
- **Data design for decisions.** Every fact lives in one file, closed vocabularies validated by a schema,
  dated rules that reopen old decisions, sent documents kept as immutable records
  ([architecture](docs/architecture.md)).

**Who did what.** *The owner* is the candidate: the person who designed the system and uses it for
their own search. The agent is [Claude Code](https://claude.com/claude-code). The owner designed the
process, the rules, the controls and the data architecture, and operates the system daily. Much of the
code was written by the agent under the owner's direction and review. This is work *with* an agent, not
hand-written code.

**Start here**

- *Recruiters (5 min):* [the overview poster](docs/img/poster-overview.png) →
  [lessons: failures turned into controls](docs/lessons.md) →
  [how the agent is evaluated](docs/metrics.md#evaluating-the-agent) →
  [what the agent may and may not do](docs/agent-operating-model.md#boundaries--what-the-agent-never-does) →
  [the board](docs/board.md).
- *Engineers:* [architecture](docs/architecture.md) → [posting lifecycle](docs/posting-lifecycle.md) →
  [audits](docs/audits.md) → run [`reference/gate.py`](reference/) and the [LaTeX example](examples/latex/).

<br clear="right">

**Status:** private system in daily use since August 2026; this repository is its public documentation ·
**Data:** everything shown here is invented · **Code:** [reference implementations](reference/) written
from scratch for this repository, by the agent under the owner's review; the private code is not
published · **License:** documentation [CC BY 4.0](LICENSE), code [MIT](LICENSE-CODE).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/board-pipeline-desktop-dark.png">
  <img alt="The pipeline view of the board, generated from invented data: five columns of opportunity cards by state" src="docs/img/board-pipeline-desktop-light.png">
</picture>

<sub>The board's pipeline view, rendered by the real generator from <a href="examples/data/pipeline.example.yaml">invented data</a>. The interface is in Spanish: <i>calce A/B/C</i> = fit band · <i>triage 1–3</i> = priority given when the entry was created · <i>P1–P3</i> = search profile · <i>Por decidir / Preparadas / Contacto enviado / Enviadas / Con respuesta</i> = to decide / prepared / outreach sent / sent / with a reply. More views: <a href="docs/board.md">docs/board.md</a>.</sub>

**Contents:** [What it does](#what-it-does--and-what-it-does-not) · [Stack](#stack) ·
[Architecture](#architecture-in-one-page) · [Life of a posting](#the-life-of-a-posting) ·
[Numbers](#numbers) · [Repository map](#repository-map) ·
[Run it](#run-the-reference-code) · [Kept clean](#how-this-repository-is-kept-clean) · [Author](#author) ·
[License](#license-and-citation)

---

## What it does — and what it does not

| It does | It does not |
|---|---|
| Captures postings from public sources and scores them against written criteria | Apply to anything on its own, or click *send* |
| Keeps a written analysis of every posting it reads in depth, so nothing is analyzed twice | Send a document without the owner reading and approving its full text |
| Composes each CV from a fact library where **every fact lives in exactly one file** | Invent a metric, a date or a skill — missing facts are asked, never filled in |
| Blocks a document that fails a quality check (retired claims, unreadable text, broken links) | Hide a failing check — exceptions are explicit and recorded |
| Records each opportunity in a state machine with closed vocabularies | Decide: the owner makes every go / no-go and every submission |
| Works in a browser session the owner opened, under the owner's supervision | Log in, solve CAPTCHAs or get around rate limits on any site |

## Stack

| Layer | Tools | Used for |
|---|---|---|
| **Agent** | [Claude Code](https://claude.com/claude-code) — skills, hooks, memory, project instructions (`CLAUDE.md`) | judgment work: reading a posting against the profile, composing, reviewing; orchestration of the daily procedure |
| **Documents** | LaTeX (LuaLaTeX, `fontspec`, `hyperref`), poppler (`pdftotext`, `pdfinfo`, `pdffonts`), `qpdf`, Pandoc | CVs and letters composed from fragments; ATS checks on the built PDF; `.docx` backups |
| **Automation** | Python 3 (standard library + PyYAML), Bash | capture, scoring, gates, metrics, generators, repository QA — the half that runs without the agent |
| **Browser** | JavaScript (Node.js) with Playwright-core on the system's Chrome | headless capture of sites that need a browser; the rendered-board test; screenshots |
| **Board** | HTML, CSS and plain JavaScript generated by Python — no framework, no build step | the daily view: one self-contained page with its data embedded |
| **Data** | YAML and Markdown in git | pipeline, triage, owner rules, fact library: plain text, diffable, validated by scripts |
| **Local model** | Ollama (a 3B model on CPU) | some reading tasks when there are no agent credits |
| **CI** | GitHub Actions | sanitization gate, links and anchors, published numbers, spelling, schema check, unit tests, rendered-page test (this repository) |

## Architecture in one page

```mermaid
flowchart LR
    subgraph L1["1 · Facts"]
        F1[master profile<br/>verified facts]
        F2[owner rules<br/>dated & versioned]
        F3[employer registry<br/>closed taxonomy]
    end
    subgraph L2["2 · Fragments"]
        C1[LaTeX fragments<br/>one fact, one file]
    end
    subgraph L3["3 · Compositions"]
        P1[showcase CVs]
        P2[per-application CV<br/>only selects & orders]
    end
    subgraph L4["4 · Operations"]
        O1[pipeline<br/>decisions]
        O2[triage<br/>analyses]
        O3[board<br/>generated]
    end
    L1 --> L2 --> L3
    L1 --> L4
    L3 --> L4
```

Dependencies flow **one way**: facts → fragments → compositions → operations. A composition never
contains a fact; it only chooses fragments and their order. Correcting a fact means editing one file.
There is one way back, and it goes through the owner: when an application surfaces a true fact that is not
recorded, it is added to the facts after the owner confirms it — never written into a composition.
Details: [`docs/architecture.md`](docs/architecture.md).

## The life of a posting

```mermaid
flowchart LR
    A[capture &<br/>score] --> C[triage<br/>analysis saved] --> D{owner:<br/>authorize?}
    D -- no / no answer --> T[(stays in<br/>triage)]
    D -- yes --> E[posting audit<br/>GO / NO-GO /<br/>direct contact]
    E -- NO-GO --> X[discarded<br/>with reason]
    E -- direct contact --> K[owner sends the<br/>drafted message]
    E -- GO --> F[agent proposes<br/>the CV + report] --> R{owner accepts<br/>the composition?}
    R -- change --> F
    R -- yes --> G[owner reads the<br/>full text, approves] --> H[gate<br/>G1–G12] --> I[owner<br/>submits] --> J[follow-up]
    H -- "red: fix,<br/>approve again" --> G
    classDef owner fill:#FCE3CF,stroke:#E8833A,color:#222
    classDef script fill:#E3ECF7,stroke:#2F6FB5,color:#222
    class D,R,G,I,K owner
    class H script
```

Orange: what only the owner decides or does; blue: a script that blocks; the rest is the agent's work.
Every application passes through the owner at least three times — authorize, approve the full text,
submit — and the owner sees the agent's composition report before approving. Details: [`docs/posting-lifecycle.md`](docs/posting-lifecycle.md).

## Numbers

**Measured on 2026-10-14** in the private repository, read only. The figures are a snapshot of that day,
shown as an example of the system's scale; they are not kept current
([ADR 0010](docs/decisions/0010-published-numbers-are-a-frozen-snapshot.md)). Every figure published here comes
from [`docs/numbers.yaml`](docs/numbers.yaml), and CI checks that the README, the metrics page, the
posters and every other page that quotes a figure agree with it.

| | |
|---|---|
| Unique postings seen from public sources | ~15,200 |
| Postings analyzed in writing (triage) | 858 |
| Opportunities recorded in the pipeline | 333 |
| Documents actually sent | 78 |
| Agent recommendations: authorized by the owner / dropped later, at the audit or before sending | 35 / 7 |
| Agent discards the owner reopened | 5 of 823 |
| Per-application quality checks | 12 |
| Agent skills (written procedures) | 25 |
| Scripts | 35 |
| Repository QA blocks (`check.sh`) | 25 |
| Commits (small, reviewed) | 892 |
| Period measured | 2026-08 → 2026-10-14, one search |

**For every document sent, more than ten opportunities were discarded with a written reason**
(about a thousand discards between triage and pipeline). Every document sent was read and approved by the
owner; since late September 2026 the approval is also recorded as a fingerprint of the approved text
([ADR 0001](docs/decisions/0001-human-approval-before-send.md)). One
left by accident with a CV approved for another employer — that failure is the
[first lesson](docs/lessons.md#the-document-that-was-sent-was-not-the-one-that-was-composed).

**The agent is evaluated against the owner's decisions, in both directions.** Its picks: the owner authorized
all 35 of its recommendations; 27 were sent and 7 were dropped later, at the posting audit (GO / NO-GO) or before sending. Its
discards — the error that is easiest to miss, since nobody looks at a posting again once it is discarded: the
owner reopened 5 of 823. See [`docs/metrics.md`](docs/metrics.md) for definitions, how each number was
measured, and the calibration of the call probability.

## Repository map

| Document | What it explains |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | The four layers and why dependencies go one way |
| [`docs/board.md`](docs/board.md) | The generated board, view by view, with screenshots of invented data |
| [`docs/posting-lifecycle.md`](docs/posting-lifecycle.md) | From capture to follow-up, step by step |
| [`docs/state-machine.md`](docs/state-machine.md) | Pipeline states, who closed a process and why, closed vocabularies |
| [`docs/audits.md`](docs/audits.md) | Every audit by what it protects: ATS mechanics, truth and coherence, judgment — and what is not audited |
| [`docs/quality-controls.md`](docs/quality-controls.md) | Repository QA, per-application gate, rendered-board test |
| [`docs/agent-operating-model.md`](docs/agent-operating-model.md) | Skills as procedures, dated rules, memory, hooks, authorization boundaries |
| [`docs/metrics.md`](docs/metrics.md) | Fit score vs. call probability: two numbers that are never mixed |
| [`docs/lessons.md`](docs/lessons.md) | Real failures turned into controls |
| [`docs/decisions/`](docs/decisions/) | Architecture decision records |
| [`docs/proposals/`](docs/proposals/) | Designs not yet decided: [closing a search](docs/proposals/end-of-search-closure.md) |
| [`docs/glossary.md`](docs/glossary.md) | Every term with one meaning, and the Spanish words of the screenshots |
| [`docs/numbers.yaml`](docs/numbers.yaml) | The single source of every published number, checked in CI |
| [`examples/`](examples/) | Invented example data, the pipeline JSON Schema, eight translated agent skills, the [Claude Code settings and hooks](examples/claude/), local-model prompts, a `CLAUDE.md` template, and a [compiling LaTeX example](examples/latex/) of fragments and compositions |
| [`reference/`](reference/) | Working minimal versions of six mechanisms: closed-vocabulary validator, dated rules, fit and call probability, per-application gate, ATS coverage, rendered-page test |
| [`.claude/skills/`](.claude/skills/) | The three skills this repository is maintained with: [`doc-review`](.claude/skills/doc-review/SKILL.md) (editorial review), [`publish-check`](.claude/skills/publish-check/SKILL.md) and [`new-adr`](.claude/skills/new-adr/SKILL.md) |
| [`tools/`](tools/) | How the published images are produced: board screenshots from invented data, CV previews, the two posters and the social card — each gated before it is written |

## Run the reference code

```bash
python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
python3 reference/gate.py reference/fixtures/applications/blocked   # the gate refusing an application
python3 reference/dated_rules.py                                    # a discard that a rule change reopened
python3 -m unittest discover -s tests -t .                          # all tests (also run in CI)
npm ci && node reference/render_test.mjs                            # the page shows what the data says
./examples/latex/build.sh all                                       # three CVs from one fragment library
make check                                                          # everything CI runs
```

## How this repository is kept clean

Nothing here is copied from the private repository: everything is rewritten, and a sanitization gate
([`scripts/sanitize_check.py`](scripts/sanitize_check.py)) runs before every commit and in CI. It searches
for amounts, emails, IDs and phones, and — on the owner's machine — for every employer and contact name
of the private pipeline, from a local denylist that is never committed (the list would leak what it
protects). Images cannot be searched, so each one carries a manifest with its hash and visible text
([ADR 0009](docs/decisions/0009-board-published-as-synthetic-screenshots.md)).
Found something that should not be here? Report it privately: [`SECURITY.md`](SECURITY.md).

## Author

Marco Antonio Parra Fernández — industrial engineer working on applied AI, data and automation for
physical operations · [LinkedIn](https://www.linkedin.com/in/marco-antonio-parra-82999337) ·
[GitHub](https://github.com/maaferna)

## License and citation

| What | License | Files |
|---|---|---|
| Documentation | [CC BY 4.0](LICENSE) — reuse with attribution | Markdown, images, example data (YAML), example skills and prompts |
| Code | [MIT](LICENSE-CODE) | `.py`, `.mjs`, `.sh`, `.tex`, `.html`, JSON, the Makefile, CI and tool configuration |

To cite the repository, use [`CITATION.cff`](CITATION.cff) (GitHub's *Cite this repository* button).
Changes between versions: [`CHANGELOG.md`](CHANGELOG.md).
