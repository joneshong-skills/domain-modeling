# ADR Format

An Architectural Decision Record (ADR) can be as short as a single
paragraph. Its value isn't in ceremony — it's in recording **that** a
decision was made and **why**, so a future reader doesn't have to
reverse-engineer the reasoning from the code or re-litigate the same
debate.

## When to Write One

Write an ADR only when **all three** conditions hold (see SKILL.md,
"Offer ADRs Sparingly"):

1. **Hard to reverse** — undoing it later is costly, not a quick follow-up.
2. **Surprising without context** — a future reader would reasonably ask
   "why did we do it this way?"
3. **The result of a real trade-off** — genuine alternatives existed, each
   with real costs, and one was chosen for a reason worth preserving.

If any one of these doesn't hold, skip the ADR.

## Minimal Form

The whole thing can be this short:

```markdown
# ADR: <short decision title>

We chose <decision> over <main alternative(s)> because <the deciding
trade-off>. Revisit if <the condition that would invalidate this>.
```

## Optional Sections

Add these only if the decision is complex enough to need them — don't pad
a simple decision out to fill a template:

```markdown
# ADR: <short decision title>

## Status

Accepted | Superseded by ADR-NNNN | Deprecated

## Context

<What situation forced this decision to be made.>

## Options Considered

- **<Option A>** — <one-line trade-off>
- **<Option B>** — <one-line trade-off>

## Decision

<What was chosen, in one or two sentences.>

## Consequences

<What this makes easier, what it makes harder, what it forecloses.>
```

## File Naming

One file per decision under `docs/adr/`, e.g. `docs/adr/0001-event-driven-billing-integration.md`.
Numbering is sequential and files are never renumbered or deleted after
the fact — a superseded decision gets a new ADR that references the old
one's number, the old file stays as the historical record.
