# Curio

Adaptive, puzzle-based learning engine for children aged 7 to 9. Puzzles are generated from templates and verified by code; LLM agents are used only for wording, hints and safety checks, never to decide what is correct.

**Status:** prototype in early development. Stage A (foundations) in progress. See the [roadmap](#roadmap).

## Why this is different

- **Puzzles, not quizzes.** Every skill is taught through a puzzle with several valid solution paths, wrapped in a short story.
- **Help is earned.** A four-step hint ladder (re-read, nudge, partial step, worked parallel) is chosen by rules, and relying on hints lowers the mastery estimate.
- **Misconception-targeted.** Wrong answers map to known misconceptions, and the planner serves probe puzzles to confirm or clear them.
- **Code decides, language explains.** Solvers prove each puzzle has exactly one intended answer. The LLM never grades an answer.
- **Adapts to the process.** The learner model uses moves, hints, timing and confidence, not only right or wrong.

## How it works

One turn of the session loop:

1. The child makes a move, requests a hint, or submits an answer.
2. The learner model updates mastery per skill (Bayesian Knowledge Tracing) and puzzle difficulty (Elo-style rating).
3. The planner scores candidate puzzles to keep the child near an 80 to 85 percent success rate, while also weighing misconception probes, spaced review and novelty.
4. The hint level is chosen by rules from time stuck, wrong attempts and a frustration score.
5. Any text for the child passes through a critic and safety filters, with fixed fallbacks.
6. Every event is logged for offline recalibration.

```

## Repository layout

```
content/    skill_graph.yaml, misconceptions.yaml
puzzles/    templates/ (one file per puzzle mechanic), verifier.py
engine/     bkt.py, elo.py, planner.py, hints.py
sim/        simulated learners for testing the planner
agents/     LLM agents (story, hint wording, critic); added in Stage C
api/        FastAPI service; added with the first UI
tests/      unit and property-based tests
docs/       blueprint, diagrams, decision notes
```

## Roadmap

- [ ] **A. Foundations:** skill graph (about 30 skills), 5 puzzle templates with solvers, database schema. *Gate: every generated puzzle has one verified answer.*
- [ ] **B. Adaptive core:** BKT and Elo engine, planner, hint ladder rules, simple web UI, simulated-learner harness. *Gate: simulated learners reach their true level within 15 puzzles.*
- [ ] **C. Language layer:** story, hint and critic agents, safety filters, red-team suite, misconception probes. *Gate: zero unsafe outputs on the red-team set.*
- [ ] **D. Depth features:** teach-back, confidence checks, spaced replays, parent dashboard, Airflow recalibration. *Gate: consent forms and test plan ready.*
- [ ] **E. Pilot:** small supervised pilot with parental consent, pre/post test and fixed-order comparison. *Gate: adaptive loop beats a fixed puzzle order.*

## Safety and privacy

This is a prototype and does not collect data from real children. Any pilot would require written parental consent, a minimal pseudonymous profile (nickname, age band, interaction events), no camera, microphone, photos or location, and de-identified puzzle context only when calling an LLM provider. Frustration and engagement signals come from taps and timings only. Children's data regulations (for example India's DPDP Act, COPPA, GDPR) should be reviewed with a qualified lawyer before any public release.

## Design decisions and limitations

Decision notes live in [docs/decisions.md](docs/decisions.md)

Known limitations:

- Evidence so far comes from simulated learners, not real children.
- One domain (number sense and logic) and one age band.
- BKT parameters start from typical defaults and are not yet fitted to real data.
