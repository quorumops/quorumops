<div align="center">

# Arvind Singh

<sub>Platform engineer · Kubernetes · Terraform · Go · Azure</sub>

</div>

My work is release engineering and backup for stateful workloads, where the
expensive failure is a green report that is wrong. So I build the check before
the fix: something that fails while the system is broken, and passes only when
it is fixed.

## k8s-debug-labs

Broken Kubernetes clusters you diagnose yourself. Each lab is a failure that
looks like something else: one real fault, four hints, no walkthrough, and a
check that grades the outcome, so any fix that works passes.

Before anything is graded, CI asks whether the lab is broken at all.

[![The lab's CI run, the step before any check runs: the lab must come up broken](ci-premise.png)](https://github.com/quorumops/k8s-debug-labs/actions/runs/51649500565)

**Lab 01, the service name that points somewhere else.** An app calls its
backend `ledger`. The name resolves. The connection is refused. The backend is
healthy and answers fine by address.

- **The fault**: one line of cluster configuration that sends a name somewhere
  it does not belong
- **The hints**: four, each one names the layer, not the answer
- **The check**: three outcome checks, each says why it failed, and a pinned
  address fails on purpose
- **Run it**: `make up`, then `make check`. kind, 2 GB of RAM, no cloud account

### Nothing ships unproven

Every push runs the whole lab on a real cluster: kind comes up, the lab deploys,
the premise is checked, the check must fail, the documented fix is applied, and
the check must pass. A lab that stops being broken fails its own build.

### Next

Lab 02, a pod that resolves nothing at all after a node upgrade. Then the
question underneath both of them: whether a backup will restore, answered by a
restore rather than by a report.

---

<div align="center">

**[k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs)**

</div>
