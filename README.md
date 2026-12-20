# CKA Exam Trap Checklist

**The 12 mistakes that cost points — and the 5-second checks that prevent them.** By ITRise.io

---

> **Disclosure:** ITRise is independent and not affiliated with the Linux Foundation. We earn a commission when you buy through our Linux Foundation links, at no extra cost to you.

## Honest note

This checklist prevents avoidable point loss. It does not guarantee passing. Most people need 8–12 weeks of study; 6 weeks is a sprint for daily Kubernetes users.

## Before every task

1. **Context** — confirm `kubectl config use-context` points at the right cluster before every command.
2. **Namespace** — run `get pods -n <namespace>` (or set the task namespace) so you don't create resources in the wrong namespace.
3. **Read the task twice** — read the full task statement twice before typing anything; most points are lost to misread requirements.

## Speed traps

4. **Never write YAML from scratch** — generate a manifest with `--dry-run=client -o yaml` and edit that instead of typing YAML by hand.
5. **Imperative first** — use imperative `kubectl run`/`expose`/`set` commands to create resources quickly, then patch as needed.
6. **Alias `k=kubectl`** — save keystrokes everywhere; every second counts in the exam.

## Debugging traps

7. **7-minute rule** — if you're stuck on a task for ~7 minutes, mark it and move on; come back at the end.
8. **Pod Running != Service** — a Running pod does not mean the Service works; verify with `get endpoints`.
9. **CrashLoopBackOff** — check `logs --previous` to see why the container crashed before the restart.
10. **Pending Pod** — run `describe pod` to find the real scheduling/blocker reason.
11. **etcdctl snapshot save** — always `etcdctl snapshot save` before any etcd restore, then verify the snapshot file exists.
12. **Verify in the right namespace** — always `kubectl get <resource> -n <namespace>` to confirm your fix landed where the task asked.

## Exam logistics

- **CKA list price $445** (checked 2026-12-20, source: Linux Foundation training site / itrise.io deals page). Includes one retake and two killer.sh sessions.
- December sale **GLIDE26** (40% sitewide) ended 2026-12-18; no verified active sale at last check.
- Linux Foundation runs sales all year, and you get 12 months from purchase to schedule.

## Resources

- [CKA study guide](https://itrise.io/blog/cka-study-guide/?utm_source=github&utm_medium=repo&utm_campaign=cka-checklist)
- [Linux Foundation exam discounts](https://itrise.io/blog/linux-foundation-exam-discounts/?utm_source=github&utm_medium=repo&utm_campaign=cka-checklist)

---

Maintained by ITRise.io. Prices verified at the date shown; confirm on the order page before buying.
