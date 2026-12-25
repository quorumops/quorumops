# Ship log

One entry a week, newest first. What shipped, what is verified, what is not
done, what is next. Only public work counts: if it is not on this account, it
does not go in the log.

---

## 25 December 2026

**Shipped**

- [k8s-debug-labs](https://github.com/quorumops/k8s-debug-labs), public, first
  commit `8ac2970`: Lab 01, "the service name that points somewhere else". The
  lab, four hints, an outcome-based checker, a reset, the solution with two
  alternative fixes and their trade-offs, and a GitHub Actions job that runs the
  checks.
- This profile and this log.

**Verified**

- The repository is public and its README renders.
- Lab 01 ran end to end on a live cluster in CI: run 1, 24 December 2026, commit
  `8ac2970`, 1m 41s. kind came up, the lab deployed, the premise was checked, the
  check failed, the documented fix was applied, and the check passed.
  https://github.com/quorumops/k8s-debug-labs/actions/runs/51649500565

**Not done**

- No licence file. That decision is not made yet.
- No users, no stars, no feedback from anyone who has tried it.

**Next**

- Lab 02, a pod that resolves nothing after a node upgrade. Then the backup
  question: whether a restore works, answered by a restore.
