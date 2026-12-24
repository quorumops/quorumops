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
- The lab's checks pass against the mock fixtures: the resolver answer, the
  checker logic and the reset.

**Not done**

- The lab has not been run end to end on a live cluster. The Actions job has not
  run green.
- No licence file. That decision is not made yet.
- No users, no stars, no feedback from anyone who has tried it.

**Next**

- Run Lab 01 on a real kind cluster, fix what breaks, then build Lab 02.
