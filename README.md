# Arvind Singh

Platform engineer. Fourteen years in infrastructure, the last few on Kubernetes
and data protection.

One question drives most of my work: **will this restore actually work?** A
backup job can finish green and the restore can still fail, and the green line
is the part everyone reads. I build tools that make recovery provable, and I
publish them, so the proof is something you can run rather than a claim you have
to trust.

## Public work

### [k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs) — Kubernetes faults you diagnose yourself

Each lab is a broken cluster on your laptop: a short brief, four hints if you
are stuck, a checker that grades the fix by outcome, a reset, and the root cause
written out at the end. No walkthrough, no copy-paste fix.

**Lab 01, the service name that points somewhere else.** An app calls its
backend as `ledger`. The name resolves. The connection is refused. The backend
is healthy and answers fine by address. The bug is inside the answer, not in DNS
being down, and the only way to see it is to ask what the name resolved to and
then look for every Service that owns that name.

The checker passes any fix that gets the app to its backend by name. Pinning an
IP fails on purpose, because reaching a service by name is the skill.

## How I work

- Read the error before touching the system. The address in the message is
  usually the bug.
- State the cause in one sentence before changing anything. If I cannot, I do
  not understand it yet.
- Prefer the fix that removes the trap to the fix that hides it.
- A check that passes without proving the thing is worse than no check.
- Ship the small thing, then fix what breaks. Nothing gets a second week of
  preparation.

## What I am building toward

Most backup reports stop at step one. The rest is the part that matters.

```mermaid
flowchart LR
    A["backup job<br/>reports success"] --> B["restore into a<br/>scratch cluster"]
    B -->|fails| X["the report was wrong<br/>that is the finding"]
    B -->|succeeds| C["run checks against<br/>the restored data"]
    C -->|fails| X
    C -->|passes| D["evidence: what was<br/>restored, when, by whom"]
```

## Status, honestly

Public since 25 December 2026. One repository, one lab, no users yet, no stars.
Nothing here is a claim without a link to it. The lab has not been run on a live
cluster yet either, so the first fix will be whatever breaks when someone runs
it.

Day to day: Kubernetes, Terraform, Go, Azure, CI/CD pipelines.

Weekly log: [SHIPLOG.md](SHIPLOG.md)
