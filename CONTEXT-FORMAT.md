# CONTEXT.md Format

`CONTEXT.md` is a glossary of the project's ubiquitous language — the
words the team and the code agree to mean one specific thing. It is not a
spec, not an architecture doc, and not a place for implementation details.

## Principles

- **Be opinionated.** When several words could describe the same concept,
  pick the single best one and commit to it. List the rejected synonyms
  under the entry so nobody reintroduces them later.
- **Keep definitions compact.** One to two sentences. If it takes a
  paragraph to explain, the term probably isn't sharp enough yet — go back
  and narrow it (see SKILL.md, "Sharpen fuzzy language").
- **Only unique-to-this-project concepts.** Don't define generic
  programming concepts ("array", "controller", "middleware") — only the
  domain concepts that are specific to what this project models.
- **No implementation detail.** No function/class/file names, no code, no
  database column names. A glossary entry should still make sense if the
  codebase were rewritten from scratch tomorrow.

## Entry Format

```markdown
### <Canonical Term>

<One-to-two-sentence definition of what this term means in this domain.>

_Avoid_: <synonym A>, <synonym B>
```

Omit the `_Avoid_` line if there are no competing synonyms in circulation.

## Example Entry

```markdown
### Seat

A single occupiable slot within a Booking, bound to exactly one Attendee.
A Seat's state (`Held`, `Confirmed`, `Released`) is independent of the
parent Booking's state.

_Avoid_: slot, ticket, reservation-line
```

## Multi-Context Projects: CONTEXT-MAP.md

Once a project has grown more than one bounded context (distinct areas
where the same word can mean different things, or where two subsystems
model overlapping reality differently), add `CONTEXT-MAP.md` alongside
`CONTEXT.md`. It records the *relationships and translations* between
contexts — not a second glossary.

```markdown
# Context Map

## Booking ↔ Billing

- Relationship: Booking is upstream; Billing is downstream (consumer).
- Translation: Booking's `Seat` becomes Billing's `LineItem` once a Booking
  reaches `Confirmed` — the two terms are related but not interchangeable.
- Integration: event-driven — Billing reacts to `booking.seat.confirmed`
  and does not query Booking's model directly.

## Billing ↔ Notifications

- Relationship: Billing is upstream; Notifications is a pure consumer.
- Translation: none — Notifications treats Billing's `Invoice` as an
  opaque trigger, it doesn't need its own vocabulary for it.
- Integration: event-driven — subscribes to `billing.invoice.issued`.
```

Each entry names the two contexts, states which is upstream, and — the
important part — makes explicit where a term changes meaning (or gets
renamed) crossing the boundary, and how the contexts actually integrate
(shared events, direct calls, translation layer, etc).
