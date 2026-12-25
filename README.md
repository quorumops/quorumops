<div align="center">

# Arvind Singh

<sub>Platform engineering · Kubernetes · Terraform · Go · Azure · CI/CD</sub>

</div>

Most of my work is release engineering and backup for stateful workloads, where
the expensive failure is a green report that is wrong. So I build the check
before the fix: something that fails while the system is broken, and passes only
when it is actually fixed.

## k8s-debug-labs

Broken Kubernetes clusters you diagnose yourself. One real fault per lab, four
hints, no walkthrough, and a check that grades the outcome, so any fix that
works passes.

Before anything is graded, CI asks whether the lab is broken at all.

![CI, step 5 of 9: the lab must come up broken](ci-premise.png)

**Lab 01, the service name that points somewhere else.** An app calls its
backend `ledger`. The name resolves. The connection is refused. The backend is
healthy and answers fine by address.

- **The fault**: one line of cluster configuration that sends a name somewhere
  it does not belong
- **The hints**: four, each one names the layer, not the answer
- **The check**: three outcome checks, each says why it failed, and a pinned
  address fails on purpose
- **The size**: 20 files, 2 GB of RAM, no cloud account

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

Kubernetes · Terraform · Go · Azure · GitHub Actions

**[k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs)**

</div>
