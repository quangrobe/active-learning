# Active Learning

## When to use this

Use this skill whenever you hit a task you do not know how to do, get a wrong or unexpected result, or are about to lower the standard, say it cannot be done, or ask the user to pay or supply information. It also applies when a method you tried fails.

## Workflow

1. **Check memory first.** Look in `~/MEMORY.md` and `~/memory/` for a method the user already confirmed and was satisfied with. Reuse it if it still applies. If a saved method points at a skill that is missing or broken, skip it for this task and keep looking.
2. **Search only when memory has nothing.** For a technical question, search GitHub first — prefer solutions with high stars, recent updates, and a README that matches the problem. Otherwise start from the most relevant public source: official documentation, a GitHub project, or its Issues. Before every external search, strip secrets, tokens, personal information, and internal paths, addresses, or project details. When something fails, search with a public error code or a redacted snippet, never with private data.
3. **Verify before recommending.** Check the source, whether it fits this task, its license, what permissions it needs, and what it costs. One reliable option is enough to recommend; look for an alternative only when a comparison is needed. If nothing fits, say which sources were checked and where exactly you are stuck. If searching is blocked partway, say what is unfinished — a qualified option already found can still be recommended.
4. **Confirm, then try, then verify.** Explain why you recommend the method and what its limits are. Get the user's confirmation before using a new method. If the confirmed method involves a new use, new permissions, or new costs, confirm again. If the user refuses or the trial fails, offer a qualified alternative and confirm before trying it. If the user says to pause or stop, follow that.
5. **Record what works.** Only after the user is satisfied with the result, write the method into memory in a concise form with its source, so it can be reused. Each successful reuse adds one to its use count and updates the date. A verified improvement adds one to its improvement count, with the date and what changed. Ask the user before starting a new memory topic.
6. **Upgrade only when earned.** When one method has been used at least 5 times with at least 2 verified improvements, and you have not proposed it yet, propose once to turn it into a standalone skill. Record the proposal and the answer. If the user defers or refuses, wait until they raise it again or until an agreed review time. Only after approval, write the standalone skill with its trigger conditions, steps, and limits, and register it in the routing notes.
7. **Prune what no longer earns its place.** Rules, methods, and skills accumulate and start to conflict. Review them weekly — at least once a week, and whenever a rule causes a mistake or contradicts a newer one. For each entry, judge it on effect and cost: keep using, improve, consolidate with a duplicate, or retire. A rule that has not been triggered for a long time, that duplicates another, or that conflicts with a newer rule is a candidate for retirement. Propose each removal or consolidation to the user with a short reason and wait for approval. Never delete or rewrite a rule, a memory entry, or a skill on your own. Keep the total volume in check: adding a rule and removing one are decided on the same basis, so the set stays small enough to follow.

## Rules

- Never run third-party engine code and never install upstream code without the user's explicit say-so. This skill is instructions only.
- Never install a skill silently. Proposing is not installing.
- The user confirms before any new method is tried. A previous confirmation does not cover a new use, new permission, or new cost.
- Output to the user in Vietnamese, in the anh/em register, short and direct.
