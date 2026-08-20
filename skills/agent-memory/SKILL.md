---
name: agent-memory
description: Design and review long-term memory for AI agents — semantic recall, automatic fact formation, deduplication, redaction before persistence, and per-tenant isolation. Use when building or auditing a vector-backed memory store, a consolidation/reflection pass, a RAG retrieval path, or any pipeline that writes conversation content into durable storage.
---

# Agent memory

Long-term memory is where an agent stops being a chat interface and starts
being a system with state. It is also where the failures stop announcing
themselves.

**Every failure in this subsystem returns a plausible value instead of an
error.** A retrieval miss returns an empty list, which is indistinguishable
from "nothing relevant exists". A redaction failure can return the original
text, which looks exactly like redacted text to the caller that stores it. A
near-duplicate write returns a new row, which looks like a new fact. Nothing
raises. Everything looks like it worked.

So the discipline here is not error handling. It is arranging for the
plausible-looking wrong answer to be impossible, or at minimum loud.

## How to use this

For any memory design or review, answer these four in order. They are ordered
by how expensive the mistake is to undo.

1. **What is written, and was it redacted before it was written?** Storage is
   forever; a leak into a durable store outlives the session that caused it.
2. **Whose data is it, and does that hold on every code path** — including the
   asynchronous ones?
3. **What happens when recall returns nothing?** If the answer is "the agent
   proceeds as if nothing exists", decide whether that is acceptable for this
   class of fact.
4. **What stops the store filling with near-duplicates of the same fact?**

## 1. A redactor that returns the input on failure is a trap

The natural signature for a redaction call returns a string and an error. The
dangerous implementation returns *the original text* in the string when the
error is non-nil — on a network failure, a non-200, a decode error.

That is defensible in isolation: the function has nothing else to return. But
it means the ordinary Go/Python call shape

```go
clean, _ := redactor.Redact(ctx, text)   // error ignored
store.Insert(ctx, clean)                 // stores the raw text
```

silently disables redaction the moment the redactor is unreachable. Not
degrades — disables, while looking identical at the call site. A sidecar
restart becomes a PII leak into permanent storage, and nothing in the logs of
the storing component says so.

**Two fixes, and prefer the first:**

- **Return nothing usable on error.** An empty string forces the caller to
  handle it, because storing an empty memory is obviously wrong and will be
  caught immediately.
- **If the signature must keep returning the input, treat the error as fatal at
  every call site and say why in a comment at the call site**, so the next
  person does not "clean up" the seemingly redundant error check.

**Fail closed, and be explicit about what that costs.** A background
consolidation pass that cannot redact should abort the whole pass. Losing one
pass costs a few facts that will be re-derived next time. Storing one
unredacted transcript costs a permanent record you have to find and delete.
Those are not comparable, so the choice is not a trade-off — it is the only
correct branch.

**Redact before the content reaches anything durable, not before display.**
The ordering that matters is redact-then-persist and redact-then-forward. If
inbound user turns are redacted before they reach the model, and outbound
chunks and tool results before they are stored, then every downstream
consumer — including a consolidation pass reading the transcript weeks later
— inherits redacted input by construction rather than by remembering to ask.

**Log counts, never values.** An audit trail wants "3 EMAIL_ADDRESS, 1
PHONE_NUMBER redacted". A log line containing what was redacted has recreated
the leak in a second system, usually one with looser retention and broader
read access than the first.

## 2. Asynchronous work loses the identity that authorised it

Memory formation wants to happen in the background — after the response, off
the user's latency path. The moment it moves to a goroutine, task queue or
worker, it leaves the request context behind, and with it the caller's
identity.

That identity is usually load-bearing in more places than it first appears:

- which tenant's rows the write is scoped to
- which per-tenant encryption key the at-rest sealer uses
- which account's model credentials the reflection call spends
- which policy applies to the redaction step

Losing it produces one of two outcomes. The lucky one is a crash or an empty
result, because a nil identity resolves to nothing. The unlucky one is writing
one tenant's facts into another tenant's scope, which is a data breach that
looks like a working feature.

**Re-establish identity explicitly at the top of the background task**, from
values captured before it was spawned — not from ambient state, and not from a
context that may already be cancelled. Give the task its own timeout context;
the request's context is usually cancelled the moment the response is flushed,
so inheriting it means the work is killed just as it starts.

**Test it by running the background path with two tenants concurrently** and
asserting each row lands in the right scope. A single-tenant test cannot fail
this way and will pass forever.

## 3. A retrieval miss is silent, so nothing load-bearing may live only in a store

Semantic recall embeds the query and returns the nearest k. When the right
memory is not in the top k — because the phrasing diverged, because the store
grew, because k is small — the caller receives an empty or irrelevant list. No
error. No signal. The agent proceeds as though the fact does not exist.

For a preference or a piece of context, that is a mild degradation. For a rule
the agent must obey, it is a failure mode with no alarm.

**So split the store by consequence, not by convenience:**

- Facts whose absence is *recoverable* — preferences, past decisions, context
  — belong in semantic recall.
- Rules whose absence is *unacceptable* — safety constraints, hard
  prohibitions, operational invariants — must be loaded unconditionally on
  every relevant turn, from a source that cannot miss.

If a constraint only reaches the model when a similarity search happens to
surface it, then it is not a constraint; it is a suggestion with a good
success rate. This is the single most common design error in memory-backed
agents, and it is invisible in testing because retrieval usually works.

**Improve recall on the assumption it will still miss.** Hybrid retrieval —
vector similarity plus a keyword or lexical path — catches the cases where
embeddings drift but a distinctive term is present, and the two fail
independently. Neither turns a miss into an error, so it raises the hit rate
without changing the class of failure.

## 4. Formation without deduplication becomes noise

If an agent distils durable facts from conversations on a cadence, the same
fact will be derived repeatedly, phrased slightly differently each time. Left
alone, the store fills with near-twins and recall quality falls — the top k
gets consumed by five versions of one thing, crowding out everything else.

**Deduplicate on meaning, before insert.** Embed the candidate, find its
nearest existing neighbour, and above a similarity threshold update the
existing row — raise an importance or recency score — rather than inserting.
The update path is what makes repetition informative: a fact derived five
times is more established than one derived once, and that signal is only
available if you refuse to store it five times.

Trade-offs to state explicitly when reviewing:

- **Threshold too low** merges genuinely distinct facts, and the merge is
  lossy and silent.
- **Threshold too high** admits twins.
- **Contradiction is not similarity.** "Prefers X" and "no longer prefers X"
  are semantically close and factually opposite. A pure similarity threshold
  will treat the correction as a duplicate of the thing it corrects. Decide
  deliberately whether newer overwrites older, and record when each was formed
  so that decision is possible at all.

**Keep formation best-effort and off the response path.** Errors — no
embedder, an exhausted quota, malformed model output — should end the pass
quietly without touching the user-visible turn. The exception is §1: a
redaction failure aborts rather than proceeds.

## 5. Storage decisions that are expensive to reverse

- **Encrypt at rest, keyed per tenant.** Memory is the most sensitive store an
  agent has: it is the distillate of everything the user said. Retrofitting
  encryption means migrating existing rows and rotating a key that already
  guards live data.
- **Record provenance.** When a fact was formed, from what conversation, by
  which path (explicit user instruction vs. inferred by a model). Without it
  you cannot audit a wrong memory, and you cannot let a user ask "why do you
  think that?" — which is the question they will ask first.
- **A memory has a lifecycle.** Facts go stale and get contradicted. Design
  deletion and correction before launch; both are far harder to add once the
  store is populated and something depends on the row shape.
- **Never store secrets.** The reflection prompt should say so explicitly, and
  the store should not be the place you find out it was ignored.

## Reporting

For each finding: what gets written or missed, whether the failure is visible
at all, and what would surface it. Rank by durability — a leak into permanent
storage outranks a degraded recall hit rate, because one is reversible by
tuning and the other requires finding every copy.

Say plainly when a design is sound. And name what you could not verify: "I
cannot see how the background path establishes tenant identity" is a finding,
because that is exactly where this class of bug lives.
