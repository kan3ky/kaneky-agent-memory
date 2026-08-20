# Redaction and persistence

Storage is the one stage in an agent pipeline you cannot easily undo. A bad
completion is forgotten the moment the next turn starts; a row written to a
durable store is there until someone finds it and deletes it, and "someone"
implies they knew to look. This file is the deep dive on getting the
redaction step in front of that write right — what shape the redaction
call should have, where in the pipeline it must sit, what to log instead of
values, what redaction cannot promise, and how to test all of it.

## 1. The failure-returns-input API shape, in depth

A redaction call has an obvious signature: take text, return text plus
maybe an error.

```python
def redact(text: str, policy: str) -> tuple[str, Exception | None]:
    ...
```

The question that matters is what the first element holds when the second
is not `None`. Two answers exist, and library authors pick the second one
more often than you'd expect:

```python
# Option A — nothing usable on failure
def redact(text, policy):
    try:
        return call_redactor(text, policy), None
    except RedactorError as e:
        return "", e

# Option B — the original text on failure
def redact(text, policy):
    try:
        return call_redactor(text, policy), None
    except RedactorError as e:
        return text, e   # <- the trap
```

**Why authors choose option B.** In a transform pipeline — redact, then
summarize, then display — returning the input unchanged on failure is a
completely reasonable choice. The alternative is returning `None` or an
empty string and forcing every caller in a chain of transforms to add a
null check, when the actual intent is "if this stage can't run, skip it and
pass the data through." A sidecar that's mid-restart shouldn't take down a
chat response that never gets persisted anywhere. Fail-open is the right
default when the only consequence of failing open is a slightly worse
answer shown once and then gone.

**Why it's unsafe immediately before a durable write.** The same function,
called at the boundary where text is about to become a permanent row,
turns "fail open" into "fail into storage forever." The call site

```python
clean, err = redact(text, policy)   # err discarded
store.insert(clean)                  # stores raw text on failure
```

reads as correct. It compiles, it passes review, and in testing — where the
redactor is almost always reachable — it behaves identically to the correct
version. The bug only fires when the redactor is down, which is exactly the
condition nobody's staging environment reproduces. A PII leak from this
shape is not caused by a logic error; it's caused by an error being
syntactically legal to ignore.

**How to spot it in review.** Don't read the happy path of a redaction
call — read the error branch, specifically what the success-typed return
value holds when the error is non-nil. If it's the caller's own input,
every call site that discards the error is a candidate leak, and the fix
has to happen at every one of them, not just the first one you find.

**Two fixes, prefer the first:**

- **Change the contract for the persistence path specifically.** A
  redaction client can expose two methods — `RedactOrPassthrough` for
  display-only pipelines, `RedactOrFail` for anything that writes — so the
  dangerous behavior requires an explicit, differently-named call rather
  than being the default return of the one function everyone imports.
- **If the signature can't change** (shared library, external dependency,
  many existing callers), treat the error as fatal at the specific call
  site that persists, and say why in a comment right there:

  ```go
  clean, err := redactor.Redact(ctx, text, policy)
  if err != nil {
      // redactor.Redact returns the ORIGINAL text on error (fail-open
      // contract, correct for the inline chat path). This call site
      // writes to durable storage, so a non-nil error is fatal here —
      // do not "simplify" this check, it is the only thing between a
      // sidecar outage and raw PII on disk.
      return fmt.Errorf("redact before persist: %w", err)
  }
  store.Insert(ctx, clean)
  ```

  The comment matters as much as the check. A future edit that removes an
  apparently-redundant error check because "the function already returns
  usable text" is the single most likely way this regresses.

## 2. Ordering: redact before the model call, before persistence, before logging

There is exactly one ordering that makes every downstream consumer safe by
construction: redact as early as text crosses from "something a user
typed" into "something the system does anything else with."

```
user input ──▶ redact ──▶ model call
                    │
                    └────▶ persistence
                    │
                    └────▶ logs / traces / audit rows
```

Redacting later — say, only when text is displayed back to a user, or only
when it's exported — leaves every path that runs *before* that point
holding raw text: the model provider that received it, the database row
that stored it, the trace that logged it, the background job that read the
row three weeks later. Each of those is a place a leak now has to be found
independently, and "found" assumes someone thinks to look, which is the
opposite of how a silent failure works.

**Redact-then-forward and redact-then-persist as the same discipline.**
Inbound user turns get redacted before they reach the model provider.
Outbound model output and tool results get redacted before they are
stored. If both hold, a background process that reads stored transcripts —
a consolidation pass, an analytics job, a support tool — inherits already-
redacted input automatically. It never has to remember to ask, because the
raw text was never durable to begin with.

**The trap of "redact once, reuse everywhere."** A design that redacts a
message when the turn is first written but re-reads that same row later
for a different purpose — reflection, export, replay — is fine, but only
if the write really did redact. The moment §1's failure-returns-input trap
fires on that first write, every later reader of the row believes it's
safe when it isn't, and there is no local signal that it isn't: the row
looks like every other row.

## 3. Structured audit output: counts, never values

An audit trail exists to answer "did redaction run, and did it do
anything" — not "what did it redact." The useful log line is:

```json
{"event": "redaction_applied", "counts": {"EMAIL_ADDRESS": 3, "PHONE_NUMBER": 1}, "total": 4}
```

Not:

```json
{"event": "redaction_applied", "found": ["jane@example.com", "+1 555 0100"]}
```

**Why the instinct to log the actual values is so common.** During
development, seeing the raw match is the fastest way to confirm the
recognizer works. That instinct has to be deliberately unlearned before
the code ships, because the log line that helped you debug the regex is
now a second copy of the exact data the redaction step exists to protect —
usually written to a system with a longer retention window and a wider set
of people who can read it than the primary store ever had. A redaction
pipeline that leaks through its own audit log has not failed to redact; it
has redacted and then un-redacted itself one hop later.

**What the count-only log still lets you do:** alert when a policy is
active but counts are consistently zero (the recognizer might be
misconfigured, or redaction might be silently disabled — see §1), compare
count trends across a policy change, and answer "was PII present in this
conversation" without ever answering "what was it."

## 4. What redaction cannot do

Treat pattern- and NER-based redaction as a blast-radius reducer, not a
guarantee, for two independent reasons:

- **It will miss novel identifiers.** A recognizer trained on common
  entity shapes — email, phone, national ID formats — has no way to catch
  a company-internal case number, a project codename that's sensitive in
  context but looks like an ordinary noun, or a new ID format it has never
  seen. Absence of a flagged entity is not evidence of absence of
  sensitive data.
- **It will over-redact legitimate text.** A strict policy that also
  catches person names and locations will flag "Paris" the city alongside
  "Paris" the person, and will treat a sentence about a public figure the
  same as one about a private individual. Over-redaction degrades utility
  quietly — a memory that reads "[REDACTED] said they'd handle it" is
  useless without anyone being told why.

**What follows from both:** redaction reduces the *blast radius* of a
leak, it does not substitute for a decision about whether to collect and
retain the data at all, and it is not consent. A system that redacts
aggressively but still ingests and stores every raw conversation before
redaction runs (see §2) has not solved the problem redaction was supposed
to solve — it has moved the unsolved part earlier in the pipeline where
it's harder to see.

## 5. Policy per tenant, and the default when policy is unset

Different tenants — different customers, different regulatory
environments, different risk appetite — legitimately want different
redaction strictness: off, a balanced set of high-precision entity types,
or a strict set that also catches names and locations at the cost of more
over-redaction.

**The default when a tenant has no policy set must be redact, not off.**
The argument is asymmetric, not aesthetic:

- If the default is off and a tenant never configures a policy, every
  conversation from that tenant is stored raw indefinitely. The cost of
  the wrong default compounds with every message and is not retroactively
  fixable — you can turn on redaction going forward, but you cannot
  un-store what's already there.
- If the default is redact and a tenant genuinely wants raw storage
  (internal tooling, a use case where redaction actively hurts utility),
  they opt in explicitly, once, and the cost of that wrong default is a
  single support conversation.

A secure-by-default posture puts the burden of opting into more risk on
the party choosing it, never on the party who simply hasn't configured
anything yet.

## 6. Testing: assert the store, not the call

The test that matters is not "was `redact()` called" — a mock assertion
that a function was invoked proves the code path was reached, not that the
data at rest is clean. Assert the state the persistence layer actually
holds:

```python
def test_pii_is_not_persisted(policy_strict, fake_store):
    handle_turn("my email is jane@example.com", policy=policy_strict)
    stored = fake_store.all_text()
    assert "jane@example.com" not in stored
    assert "[EMAIL_ADDRESS]" in stored  # or whatever the redacted form is
```

This catches a class of bug the mock-based test cannot: a redactor that
runs, returns a plausible-looking result, and is still wrong — a bug in
the redactor itself, a bypassed call site elsewhere in the same function,
or a race where a second write path skips redaction entirely.

**The test that actually exercises §1: simulate the redactor being
unreachable and assert nothing was written.**

```python
def test_persistence_pass_aborts_when_redactor_unreachable(policy_strict):
    fake_store = FakeStore()
    redactor = RedactorStub(raises=RedactorUnavailable())

    result = run_persistence_pass(
        transcript=["my email is jane@example.com"],
        policy=policy_strict,
        redactor=redactor,
        store=fake_store,
    )

    assert result.aborted is True
    assert fake_store.all_text() == []   # nothing written at all
```

Without this test, the fail-closed behavior described in §1 is a comment
and an intention, not a guarantee — the only thing that catches a
regression back to "silently store raw text on redactor failure" is a test
that actually takes the redactor away and checks the store stayed empty.
