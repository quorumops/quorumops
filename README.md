# Arvind Singh

Platform engineer, fourteen years in infrastructure. I build tools that make a
recovery provable instead of a claim.

Right now that is **[k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs)**:
broken Kubernetes clusters you fix yourself, graded on the outcome.

## Lab 01, the service name that points somewhere else

An app calls its backend as `ledger`. The name resolves. The connection is
refused. The backend answers fine by address.

```console
$ make up      # a kind cluster, deployed and broken
$ make check   # three outcome checks, each one says why it failed
```

20 files, one fault, four hints, no walkthrough. Any fix that reaches the
backend by name passes. Pinning the IP fails on purpose, because the name is
the skill.

## Shipped

| Date | What | State |
| --- | --- | --- |
| 25 Dec 2026 | Lab 01, first commit `8ac2970` | public, not yet run on a live cluster |
| 25 Dec 2026 | This profile | live |

## Next

Lab 02. Then the thing underneath all of it: evidence that a backup will
restore, produced without restoring it first. Same rule as the labs. A green
report is a claim; the restore is the proof.

Day to day: Kubernetes, Terraform, Go, Azure, CI/CD pipelines.

**Start here: [k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs)** · ship log: [SHIPLOG.md](SHIPLOG.md)
