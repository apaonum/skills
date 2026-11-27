---
name: no-useeffect-november
description: "No useEffect November: an ekasdog subagent hunts unnecessary useEffects, you fix the mechanical kills and write the rest to a root report for a human."
disable-model-invocation: true
---

# No useEffect November

An effect syncs React with something outside React. Any other effect is manual synchronization: derived state, event logic, or fetching written the long way, costing an extra render and a stale-state bug. The effect dies and the code says what it means.

The work splits in two. An **ekasdog** subagent, running [`ekasdog.md`](ekasdog.md), hunts effects and reports a verdict for each; it edits nothing. You judge its report, fix the `auto` kills, and leave the `human` kills in a report at the repo root. [`ekasdog.md`](ekasdog.md) is the single source of truth for what an effect may keep and what replaces it; read it before step 2.

## Scope

The arguments name files, directories, or `diff`. `diff` means the current diff against the base branch (default `main`) plus the working tree. With no arguments, the scope is every `.tsx`, `.jsx`, `.ts`, and `.js` file from `git ls-files`.

Out of scope always: tests, stories, and regenerated or vendored code (`node_modules/`, build output, `*.generated.*`). Never open `.env`, `.env.*`, or `local.Dockerfile`.

## Steps

### 1. Read the stack

From `package.json` and the config files, record:

- the React version (`use()` needs 19; `useEffectEvent` needs 19.2);
- whether React Compiler is on (it makes manual `useMemo` unnecessary);
- the framework and router (Next.js App Router means server components can fetch);
- the installed data library, if any.

Done when all four are recorded. They go into every ekasdog prompt, so its replacements fit the repo.

### 2. Dispatch ekasdog

Run `git status --porcelain`. A dirty tree outside the `diff` scope stops the run: ask the user to commit or stash, so the result is one diff they can review alone. This skill never commits.

List the files in scope that mention an effect hook or import a custom hook. Spawn a `general-purpose` subagent named `ekasdog` with the prompt: read `ekasdog.md` in this skill's directory and follow it, plus the stack facts and the file list. For more than roughly 40 files, split by top-level directory and spawn one ekasdog per batch in parallel (`ekasdog-1`, `ekasdog-2`, …).

Done when every ekasdog has returned a report and `git status` shows no edits from it.

### 3. Judge the report

Open each reported line and reject a verdict that:

- names a category or keep clause the code does not bear out;
- proposes a replacement the stack from step 1 does not support;
- tags `auto` on a kill that meets any `human` condition in `ekasdog.md`;
- misses a wrapper's call sites.

Then audit the keeps: a keep survives only with proof that the effect touches something outside React. A refuted or still-ambiguous keep becomes a kill.

If a report is wrong in more than one place, rerun that batch's ekasdog once, naming the failures. A second bad report goes into the report as open work; the run fails for that batch.

Done when every effect in scope has your verdict: kill `auto`, kill `human`, or keep.

### 4. Fix the auto kills

Apply each `auto` replacement as the smallest change that removes the effect and the state it fed. Delete state that becomes unused. A fix that turns out to need more than its tier allows becomes `human`; revert it and move it to the report.

Done when every `auto` kill is fixed or moved to `human`.

### 5. Verify

Find the repo's own checks in the environment (`package.json` scripts, CI config) and run format, lint, type-check, build, and tests. Fix a failure your edits caused; if you cannot, revert that kill and move it to `human`. A failure that also happens on the clean tree goes into the report, unfixed.

Done when the checks are green or each failure is shown to predate your edits.

### 6. Offer a lint guard

Check the installed ESLint plugins for a rule that flags state set inside an effect (`eslint-plugin-react-hooks` and `@eslint-react` each ship one; take the rule name from the installed version's docs). Offer the user the rule, at `warn`, so new effects get caught at review. Add it only on approval; never add a new dependency for it.

Done when the user approved or declined, and the report says which.

### 7. Report

Read the rules in [`../unsloppable/SKILL.md`](../unsloppable/SKILL.md) and write `NO-USEEFFECT-NOVEMBER.md` at the repo root to those rules, overwriting any earlier run:

- **Stack**: the four facts from step 1.
- **Score**: effects found, killed, kept, left for a human.
- **Fixed**: one line per `auto` kill: `path:line category: the change made`.
- **For a human**: one entry per `human` kill: `path:line`, the category, what the effect does, the replacement with a short code sketch, and the risk (timing, cleanup, public props, cache behaviour).
- **Kept**: one line per keep: `path:line clause N: proof`.
- **Open work**: failed batches, reverted fixes, and the lint guard if declined.
- **Checks**: results, with output for any failure.

Tell the user the file's path and the count left for a human.
