# Arvind Singh

Platform engineer working on Kubernetes, Terraform, Go, Azure, CI/CD, and backup and recovery for stateful workloads.

Current project: [k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs), broken Kubernetes clusters you fix yourself, graded by outcome checks.

## Lab 01, the service name that points somewhere else

An app calls its backend as `ledger`; the name resolves, the connection is refused, and the backend answers fine by address.

```console
$ make up     # a kind cluster, deployed and broken
$ make check  # 3 outcome checks, each says why it failed
```

20 files, 1 fault, 4 hints, 3 checks. Any fix that reaches the backend by name passes; pinning the IP fails on purpose.

## Shipped

| Date | What | State |
| --- | --- | --- |
| 25 Dec 2026 | Lab 01, first commit `8ac2970` | public, not yet run on a live cluster |
| 25 Dec 2026 | This profile | live |

## Next

Lab 02, a pod that resolves nothing after a node upgrade. Then the question under both labs: whether a backup will restore, answered by evidence instead of a green report. Same rule as the labs, the restore is the proof.

Kubernetes, Terraform, Go, Azure, CI/CD, backup and recovery. Start here: [k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs)
