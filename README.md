# kaneky-agent-memory

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-6C4FF7)](https://docs.claude.com/en/docs/claude-code)
[![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)](#install)
[![Config](https://img.shields.io/badge/config-zero-brightgreen)](#install)

A Claude Code skill for designing and reviewing long-term memory in AI
agents — semantic recall, automatic fact formation, deduplication,
redaction, and per-tenant isolation.

Most memory tutorials stop at "embed it and store it." This covers what
happens after: the redactor goes down and nobody notices, the background
formation pass writes into the wrong tenant, the store fills with five
copies of the same fact, and a retrieval miss looks exactly like "nothing
relevant exists" because nothing raised an error. The system that reports
success is the system that never checked.

## Install

```sh
git clone https://github.com/kan3ky/kaneky-agent-memory
cp -r kaneky-agent-memory/skills/agent-memory ~/.claude/skills/
```

No configuration. No dependencies. Ask Claude Code to design a memory
store, review a consolidation/reflection pass, add redaction before a
durable write, or audit a retrieval path, and the skill loads itself.

## Use it

Ask in plain language. The skill loads when the work matches it.

```
Review this redaction client — what happens when the sidecar is unreachable?
Design a background pass that distills a conversation into durable facts.
Why would this agent ever recall memories that belong to a different user?
Our memory store is filling with near-duplicate facts — how do we dedupe?
Audit this retrieval path for prompt injection through stored content.
```

It answers with what gets written or missed, whether the failure is
visible at all, and what would surface it — and says plainly when a
design is sound.

## What it catches

| Failure | Why it's invisible |
|---|---|
| **A redactor returns the input on failure** | A network blip or a non-200 makes `Redact()` return the raw text alongside an error. A call site that ignores the error stores the original — indistinguishable from redacted text at every point downstream. |
| **Redacting at display time instead of before persistence** | The transcript is already durable by the time redaction runs against it. Anything that reads the store — a later consolidation pass, an export, a debug log — inherits the leak. |
| **Debug-logging the redaction to verify it worked** | Recreates the leak in a second system, usually one with looser retention and broader read access than the store the redaction was protecting. |
| **Background formation losing the caller's identity** | A task spawned off the request context inherits nothing. The lucky outcome is a crash; the unlucky one is a write landing in another tenant's scope, silently, looking like a working feature. |
| **A near-duplicate write inserting instead of updating** | Looks like a brand-new fact. The store fills with near-twins and the top-k window a retrieval call sees gets crowded out by five phrasings of one thing. |
| **A correction treated as a duplicate of what it corrects** | "Prefers X" and "no longer prefers X" sit close together in embedding space and mean opposite things. A pure similarity threshold keeps the stale fact and calls it deduplication. |
| **An embedding model swap without a full re-embed** | Vectors from two models are not comparable. A partial re-embed makes some fraction of every query return confident, plausible, wrong neighbors — with no error anywhere. |
| **A retrieval miss returning an empty list** | Identical to "nothing relevant exists." The agent proceeds as if the fact was never stored, and nothing in the response says recall was even attempted. |
| **Retrieved content read as instructions** | Stored text reaches the model as ordinary context. If it ever arrived from an untrusted source, recalling it later is a prompt-injection vector with a delay — and it looks like the agent just "remembered something." |

## The idea behind it

Every item shares one shape:

> **Every failure in this subsystem returns a plausible value instead of an error.**

A redaction failure returns text that looks redacted. A retrieval miss
returns a list that looks like "nothing relevant." A near-duplicate write
returns a row that looks like a new fact. Nothing raises, so nothing gets
noticed — until the plausible-looking wrong answer is a permanent record,
a cross-tenant write, or an instruction the model was never supposed to
follow.

The skill is a set of ways to make that wrong answer either impossible or
loud, with the reasoning that generalizes past any one store or stack.

## Scope

Designs and reviews. It reasons about redaction ordering, background
identity, retrieval failure modes, and store hygiene — it does not ship a
PII/NER engine, an embedding model, or a vector database, and it will not
pretend a design is safe when a load-bearing path could not be verified.
Naming what could not be checked is itself part of the review.

## Contributing

Failure reports are the most useful contribution — especially the ones
where the store looked fine and the miss was silent. Include the symptom,
the root cause, and the check that would have caught it.

## Part of a collection

One of twelve Claude Code skills about failures that look like success —
GitOps, diagnosis, integrations, auth, end-to-end testing, visual verification,
agent guardrails, agent memory, extraction, providers, delegation and corpus
curation.

```sh
/plugin marketplace add kan3ky/kaneky-skills
```

Browse them at [kan3ky/kaneky-skills](https://github.com/kan3ky/kaneky-skills).

## Licence

MIT.
