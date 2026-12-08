# active-learning

A playbook for learning on the job: when the assistant hits a task it does not know how to do, it checks memory first, then searches public sources, explains the recommendation and its limits, gets the user's confirmation before trying, and records what works.

## How it works

1. **Check memory first** — reuse a method the user already confirmed.
2. **Search only when memory has nothing** — for technical questions, GitHub first (high stars, recent updates, on-topic README); otherwise official docs, GitHub projects, Issues. Secrets and personal data are stripped before every search.
3. **Verify before recommending** — source, fit, license, permissions, cost. One reliable option is enough.
4. **Confirm, then try, then verify** — the user confirms before any new method is tried. A new use, permission, or cost needs a fresh confirmation.
5. **Record what works** — only after the user is satisfied. Each reuse and verified improvement is counted.
6. **Upgrade only when earned** — after 5 successful uses and 2 verified improvements, the assistant proposes once to turn the method into a standalone skill. Nothing is installed without approval.
7. **Prune what no longer earns its place** — rules are reviewed weekly (at least once a week): keep, improve, consolidate, or retire. Nothing is removed without the user's approval.

## Rules

- Instructions only. No third-party engine code, no silent installs.
- The user confirms before any new method is tried.
- Output in Vietnamese, short and direct.

## Install (Muse)

Copy `SKILL.md` into your Muse home:

```
~/workspace/custom-skills/active-learning/SKILL.md
```

## License

MIT
