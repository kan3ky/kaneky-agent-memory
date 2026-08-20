# Formation and lifecycle

Recall is easy to get automatic. Formation — deciding what's worth
remembering, extracting it, and writing it durably — is where most of the
design decisions live, because it's the stage where a background process
acts on a user's behalf without a request to check its work against. This
file covers how formation should run, the identity trap that background
work falls into, how to keep the store from filling with noise, and what a
memory's life looks like after it's written.

## 1. Automatic formation: cadence, and why it belongs off the response path

If formation only happens when the model chooses to call a "remember"
tool mid-conversation, cross-session continuity depends entirely on the
model consciously deciding, in the moment, that something will matter
later. That's an unreliable trigger — most useful facts surface
incidentally, not as a deliberate "remember this" moment — so a better
design distills facts on a cadence instead: after every N completed
turns, run a background pass over the recent conversation and extract
what's durable.

**Two properties this pass must have, and why each matters:**

- **It must run off the response path.** The user's turn completes and
  returns before formation starts. A user should never wait on an extra
  model round-trip for something that only pays off in a *future* session
  — that latency has no user-facing benefit in the turn that pays it.
- **It must be best-effort everywhere except one branch.** No embedding
  key configured, a quota exhausted, the extraction model returning
  malformed output — every one of these should end the pass quietly and
  never surface as a user-visible error, because losing one formation
  pass costs nothing but a few facts that get re-derived the next time
  the cadence fires. **The one exception is redaction** (see
  `redaction-and-persistence.md` §1): a pass that cannot honor an active
  redaction policy must abort rather than proceed, because storing raw
  text once is not recoverable the way a skipped pass is. Best-effort and
  fail-closed are not in tension — they apply to different failure
  classes, and conflating them is the mistake to avoid.

## 2. Identity in background work, in depth

Formation moving off the response path means it moves off the request
context too — a goroutine, a queued task, a scheduled job — and the
request context is where identity normally lives: which tenant, which
account, which per-tenant encryption key, which credentials the
extraction call should spend, which redaction policy applies.

**What's actually lost when the request ends:** the request-scoped context
carries the caller's identity as an attached value, and in most
frameworks that context is also *cancelled* the moment the response is
flushed to the client — it was created to bound the request's lifetime,
not to outlive it. Background work that naively inherits the request
context inherits a context that's about to be cancelled just as the work
is starting, and separately inherits nothing durable about *whose* work
this is once that context is gone.

**Two failure outcomes, and neither is obviously your fault in a code
review:**

- **The lucky outcome is a crash or an empty result.** A nil identity
  resolves to nothing — no tenant to scope a query to, no key to decrypt
  with — and the task fails visibly. Annoying, but safe: nothing gets
  written to the wrong place.
- **The unlucky outcome is a cross-tenant write.** If identity isn't nil
  but *stale or shared* — a background worker pool that reuses a context
  across jobs, a default falling back to "no tenant filter" instead of
  erroring — the task runs to completion and writes real rows into the
  wrong tenant's scope. This is a data breach that presents identically
  to a working feature: the job succeeded, a memory was formed, the logs
  are clean. Nothing about the outcome looks like a bug until someone
  finds another tenant's fact in their own memory list.

**The fix has three parts, and all three matter:**

- **Capture identity explicitly before the background task is spawned**,
  from values already resolved on the request (the authenticated
  subject, the bound account) — never from ambient/global state that a
  concurrent request could have changed by the time the task runs.
- **Re-stamp that identity onto a fresh context inside the task**, so
  every downstream call (the embedding provider, the store, the
  redaction policy lookup) resolves the same per-tenant values it would
  have resolved on the original request.
- **Give the task its own timeout, independent of the request's
  context.** The request context is very likely already cancelled by the
  time the background task starts — inheriting it means the work is
  killed at the exact moment it begins, which reads in testing as "works
  fine" (because local test harnesses rarely cancel contexts the way a
  production request lifecycle does) and fails permanently in
  production.

```go
func spawnFormation(reqCtx context.Context, tenantID, accountID string, transcript []Message) {
    // capture BEFORE the goroutine starts — reqCtx may be gone by the
    // time this runs
    go func() {
        ctx, cancel := context.WithTimeout(context.Background(), formationTimeout)
        defer cancel()
        ctx = WithTenant(ctx, tenantID)
        ctx = WithAccount(ctx, accountID)
        runFormationPass(ctx, transcript)
    }()
}
```

**Test it by running the background path with two tenants concurrently**
and asserting each resulting row lands in the right tenant's scope. This
is the only test shape that can fail this particular way — a
single-tenant test has no "wrong tenant" for a misscoped write to land
in, so it passes whether identity propagation is correct or entirely
absent, forever.

## 3. Deduplication by embedding similarity

A formation pass that runs on a rolling cadence over a sliding window of
recent messages will re-derive the same fact more than once — the window
that triggered pass N overlaps the window that triggers pass N+1. Left
alone, the store accumulates near-identical restatements of the same
fact, phrased slightly differently each time, and retrieval quality falls
as a direct consequence: the top-k a query sees gets consumed by five
versions of one thing, crowding out everything else that would otherwise
have surfaced.

**The fix is update-instead-of-insert, decided by embedding similarity at
write time:**

```python
def form_or_update(candidate_text, store, threshold=0.86):
    embedding = embed(candidate_text)
    nearest, similarity = store.nearest(embedding)
    if nearest is not None and similarity >= threshold:
        store.bump_importance(nearest.id, step=0.08)
        store.touch(nearest.id)
        return "updated"
    store.insert(candidate_text, embedding)
    return "inserted"
```

**Repetition becomes a usable signal instead of pure noise**, which is the
part worth stating explicitly: a fact that keeps getting re-derived across
several conversations is plausibly more established or more important
than one derived once, and that signal is only available if the system
refuses to store the same fact five times and instead treats the fifth
derivation as evidence about the first.

**The threshold is a real trade-off in both directions:**

- **Too low** merges facts that are actually distinct — two separate
  preferences that happen to embed close together collapse into one row,
  silently, and the second fact is simply gone rather than recorded and
  reduced.
- **Too high** admits near-twins that should have merged, and the noise
  problem this section exists to solve comes back.

There's no threshold that's correct in general; picking one is an
empirical exercise against real candidate pairs from your own domain, not
a constant to copy from elsewhere.

## 4. Contradiction vs. duplication — the hardest case

"The user prefers dark mode" and "the user no longer prefers dark mode"
are close together in embedding space — they share almost all of the same
words and the same topic — and mean opposite things. A pure similarity
threshold, applied without any additional logic, treats the second as a
near-duplicate of the first and either merges them (losing the
correction) or inserts a twin (leaving both the stale and the current fact
retrievable, with nothing to indicate which one is current).

**This has to be a deliberate decision, not a threshold tweak:**

- **Recency**: when two candidates conflict, does the more recently
  formed one win by default? For most preference- and state-type facts,
  yes — but "wins" has to mean something concrete, like marking the older
  row superseded rather than deleting it outright, so there's still a
  record of the change if someone asks why the current answer differs
  from an earlier one.
- **Provenance**: recording *when* each fact was formed and *from what*
  (which conversation, which turn) is what makes "the newer one wins"
  possible to implement and possible to audit later. Without a formed-at
  timestamp and a source reference, there's no principled way to decide
  which of two conflicting rows should take precedence.
- **Explicit supersession**: rather than silently overwriting, an
  explicit "this replaces that" relationship recorded between two rows
  keeps both retrievable — the current fact for normal recall, the
  history for "why do you think that" (see §5) — while making it clear to
  any consumer which one is authoritative going forward.

Detecting that a candidate contradicts an existing memory rather than
merely resembling it is a genuinely harder problem than similarity search
alone solves — it typically needs the extraction step itself to flag
"this appears to update or contradict an existing fact" rather than
leaving a downstream similarity threshold to infer contradiction from
proximity, which it structurally cannot distinguish from restatement.

## 5. Lifecycle: staleness, correction, and deletion

A memory is not permanently true the moment it's written. People change
preferences, decisions get reversed, plans that were once open tasks get
completed or abandoned. A memory store designed only for the write path —
insert, dedupe, recall — has no answer for any of this, and retrofitting
one after the store is populated and other logic depends on the existing
row shape is considerably harder than designing it in from the start.

**What "why do you think that?" requires:** the first time a user
disagrees with something the agent recalled, the natural next question is
where that belief came from — and answering it requires the provenance
recorded in §4 to exist at write time. A memory row with no record of
when it was formed or from what conversation cannot answer that question
at all; the agent's only honest response is "I don't know why I believe
this," which undermines trust in every other memory the system holds, not
just the one in question.

**Design deletion and correction as first-class operations, not an
afterthought:** a user-initiated correction should be able to supersede an
existing memory (§4's mechanism) rather than only ever adding a new row
on top of a stale one, and an explicit deletion request should actually
remove the row rather than merely lowering its retrieval rank — a
"forgotten" fact that's still sitting in the table with a lower score is
not forgotten, it's one threshold change away from resurfacing.

## 6. One honest limitation: formation quality is bounded by the extraction prompt

A model deciding what's durable enough to remember will sometimes store
the trivial and miss the important — this is not a bug to be engineered
away so much as a property of asking a language model to make a judgment
call with no ground truth to check it against. The practical lever
available is the strictness and specificity of the extraction prompt
itself; a vague instruction produces vague, inconsistent extraction, and
a strict one produces fewer, more reliable candidates.

**What a strict extraction prompt should ask for:**

- Only facts that will *still be true and useful* on a defined future
  horizon (next week, next session) — not anything specific to only the
  current moment.
- A self-contained statement, understandable without the surrounding
  conversation — a fact that only makes sense next to the transcript it
  came from has failed at the one thing formation exists to do.
- An explicit "when in doubt, leave it out" instruction, paired with
  making an empty result a fully acceptable answer — a prompt that
  implicitly expects output every time will get output every time,
  including on turns where nothing durable happened.

**What it should explicitly forbid:**

- Small talk, one-off requests already resolved within the same turn, and
  anything the model is not confident is durable.
- **Secrets, unconditionally** — passwords, API keys, tokens, credential
  material of any kind. This has to be a standing instruction in the
  prompt itself, not something enforced only by hoping the source
  conversation never contains one; the store is not where you want to
  discover that the instruction was insufficient.

Even with both halves well specified, treat formation quality as bounded
and monitored, not solved — the honest framing for a review is "the
extraction prompt sets the ceiling on formation quality, and this is what
it currently asks for and forbids," not a claim that a sufficiently clever
prompt eliminates the judgment problem entirely.
