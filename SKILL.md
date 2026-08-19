---
name: domain-modeling
description: Build and sharpen a project's domain model as you design. Use when the user wants to pin down domain terminology or ubiquitous language, record an architectural decision (ADR), or when another skill needs to maintain the domain model.
---

# Domain Modeling

This skill is for **actively building and sharpening** a project's domain
model as design work happens — challenging terms, inventing edge-case
scenarios, and writing the glossary and decisions down the moment they
crystallise.

Merely *reading* `CONTEXT.md` to pick up existing vocabulary before writing
code is a one-line habit any skill can do on its own — that is not this
skill. This skill exists to *change* the model, not to *consume* it. If the
only thing happening is "check the glossary before naming this variable,"
don't invoke this skill; just read the file.

## File Structure

- **`CONTEXT.md`** — the glossary. One canonical term per domain concept,
  short definitions, explicit rejection of synonyms.
- **`docs/adr/`** — one file per architectural decision record.
- **`CONTEXT-MAP.md`** — only once a project has more than one bounded
  context; describes the relationships and translations between contexts.

Create these files lazily. Don't scaffold an empty glossary or an empty ADR
folder in anticipation of future need — only write a file the moment there
is an actual term, decision, or cross-context relationship to record.

## During the Session

Five concrete actions, performed continuously as design conversation happens:

1. **Challenge against the glossary.** When a term is used that conflicts
   with, overlaps, or subtly drifts from something already defined in
   `CONTEXT.md`, say so immediately — don't let two different meanings for
   the same word coexist silently. Surface the conflict and ask which
   meaning should win, or whether both need distinct names.

2. **Sharpen fuzzy language.** Watch for words that are vague, overloaded,
   or doing double duty ("item", "account", "status" used for three
   different lifecycles). When one turns up, propose a more precise,
   canonical term and check it against how the word is actually used
   before locking it in.

3. **Discuss concrete scenarios.** Don't validate a domain relationship in
   the abstract. Invent specific edge-case scenarios ("what happens when a
   `Subscription` is `Cancelled` but has an `Invoice` still `Pending`?") and
   walk them through the model to see whether it holds up or breaks.

4. **Cross-reference with code.** If a claimed behavior or relationship
   doesn't match what the code actually does, surface the mismatch rather
   than trusting the verbal description. The glossary describes intent; the
   code is ground truth for current behavior — when they disagree, that
   disagreement is itself information worth raising.

5. **Update `CONTEXT.md` inline.** The instant a term or definition is
   settled, write it down. Don't batch glossary updates for the end of the
   session — a term that's agreed on and not yet written is a term that will
   drift again before it gets recorded.

`CONTEXT.md` is a glossary and **nothing else**. It stays devoid of
implementation details — no function names, no file paths, no code
snippets. It is not a spec, not a design doc, and not a scratch pad for
in-progress thinking. If a note doesn't read like a dictionary entry, it
doesn't belong there.

## Offer ADRs Sparingly

Not every decision deserves a written ADR. Only record one when **all
three** of the following hold — missing even one means skip it:

1. **Hard to reverse.** Undoing the decision later would be costly (schema
   shape, external contract, chosen technology, irreversible data
   migration) — not a choice that can be casually flipped in a follow-up PR.
2. **Surprising without context.** A future reader (including a future
   version of the current team) would look at the outcome and reasonably
   ask "wait, why did we do it this way?" — the decision isn't self-evident
   from the code alone.
3. **The result of a real trade-off.** There were genuine alternatives on
   the table, each with real costs, and one was chosen over the others for
   a reason worth preserving.

A decision that's easily reversible, unsurprising, or that had no real
alternative isn't ADR material — note it in conversation if useful, but
don't create a file for it.

## What this is not

This skill governs **ubiquitous-language discipline** — the shared, precise
vocabulary a domain model is built from, plus the small number of decisions
worth writing down about it. Two adjacent things it is often confused with:

- **Cross-session memory systems** store facts, preferences, and incidents
  *about how a team works*. `CONTEXT.md` stores facts *about the domain
  itself* — what a term means inside this project, not what was learned
  about the user or the process. Don't file domain vocabulary into a memory
  store, and don't file working preferences into `CONTEXT.md`.
- **Event sourcing** (raw events as source of truth, read models as
  derived/rebuildable projections) is an architectural pattern for runtime
  data. This skill's glossary and ADRs are static design artifacts checked
  into the repo — they describe the model events are *named after*, not the
  events themselves.

When a term used in an event name, aggregate, or read model is ambiguous or
contested, that's exactly the kind of moment this skill's five actions apply
to — but the glossary entry that results lives in `CONTEXT.md`, not in a
memory store and not in the event stream.
