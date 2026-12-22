# Changelog

## Unreleased

- Fix resource deadlock after a gate-confirmed acceptance: an interrupted or
  unobserved admission on an already accepted task no longer creates an
  unresolvable "outcome is unknown" hold, so the session handoff checkpoint
  request is delivered and the auto-continue completes without manual steps.
  Attempt history, budgets, limits and returns are untouched; genuinely unknown
  results on unfinished tasks still hold as strictly as before. Manual resource
  resolution no longer stamps changes-requested onto closed (done/dropped)
  packages; unfinished replacement intents still refuse to release attempts.
- Legacy v0.2.2 ledgers (closed tasks without acceptance evidence) reconcile
  idempotently from the tracker: only a well-formed decision history whose
  latest decision is a grounded accept counts as proof; drops, bare done
  statuses, contradictory or damaged records, and an unavailable tracker keep
  the hold until an explicit user decision. Nothing is rewritten or reset.
- Observed provider failures (including non-quota 503/overloaded) always pause
  for a concrete manual decision — a series of transient errors can no longer
  burn the remaining team budget without inspection, accepted task or not.
  Confirmed quota blocks and fallback machinery are unchanged.
- A reopened package (done → todo/in-progress/review/dropped) loses its recorded
  acceptance evidence: later unknown outcomes hold again exactly like on any
  unfinished task, and a re-acceptance restores the exemption. Counters,
  attempt history and decisions are untouched.

## 0.2.2 — 2026-11-13

- Project-wide tracker selection: Beads by default, built-in tracker retained.
  Missing Beads databases are prepared in the canonical checkout without a Git
  commit; failures are explicit. Existing tasks are not silently migrated.
- Durable checkpoints, environment-preserving session replacement, role routing,
  one active package per role and event-driven session/context continuation.
- Localized settings, unified template/employee model editors, default-template
  picker and starter prompts. Unknown saved selections are preserved.
- Grounded review/acceptance with submission references and concrete rework.
- Finite task attempts and team start budgets, available cumulative usage,
  resource holds and explicitly approved quota handoffs.

### Upgrade notes

Requires BB >=0.49 and Plugin SDK >=0.6.132. Beads mode was tested with bd 1.3.1.
The default resource limits are 8 task work units (start admissions + review
returns) and 100 team start admissions; adjust them with grounds in Resources.
`task done` now requires acceptance grounds; a lead references the reviewed
submission. New/replacement sessions receive updated instructions. Existing
threads, model choices and user templates are not automatically rewritten.
Quota handoff stops for accepted input, uncovered history or missing/stale
checkpoints. Money and provider-internal request limits are not guaranteed.
AI prompt generation remains deferred in its own epic.
