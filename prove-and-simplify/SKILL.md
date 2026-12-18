---
name: prove-and-simplify
description: Use when asked to remove overengineering, simplify a design or diff, or prove which complexity a code change needs. Check required behavior and maintenance cost separately. Apply justified reductions unless the request is analysis only.
---

# Prove and Simplify

Find the simplest design that satisfies the actual requirements and makes correctness easy to explain. Challenge inferred requirements first, then the design, then its mechanisms. Optimize for how little a maintainer must keep in mind to predict behavior.

## Establish the contract and scope

Read the latest request and honor analysis-only requests. For a design alone, compare scenarios and identify what still needs implementation evidence. For code, inspect the working tree, callers, tests, and relevant history. Identify the baseline before the entire change under review and the version under assessment. Check for amended commits and intervening user edits. Preserve unrelated work.

Describe what callers must observe on the normal path, on failure, and on the next operation. Include compatibility, ownership, timing and feature-off behavior where they matter. Separate explicit guarantees from implementation choices and assumptions. State which behavior must stay unchanged even if the current tests miss it.

Match the scope to the request. When simplifying a patch, target complexity the patch introduced. For a bug fix, make the smallest correction that addresses the demonstrated failure. Refactor existing code only when explicitly requested or necessary to meet the contract.

Check project instructions and nearby implementations for architectural conventions. Identify what each boundary enforces. Where every platform must explicitly declare support, a shared default would let a missing override compile silently, even if all current implementations return the same value.

Classify the changes before optimizing them. For each changed block, ask what guarantee or maintenance benefit would be lost if you restored just that block and kept the rest of the patch. If neither would be lost, prefer restoration. Apply this even to small edits such as converting an if/else to a ternary or combining two checks. Reassess overlapping safeguards together before combining removals. Either may be redundant while one is still required.

- Keep responsibilities required by the request, an existing contract, or a regression the change introduces or makes more likely. The mechanism used to fulfill each responsibility is still open to challenge.
- Treat review findings as hypotheses. Compare the triggering path with the baseline. Leave independent historical problems and speculative future needs outside the patch. Flag consequential ones separately.
- Remove out-of-scope additions introduced by your work, along with support code that loses its purpose. Preserve user changes. If a candidate would alter a product decision, identify the observable difference and keep the established behavior unless the user authorizes the change.

## Reconsider the design

For a substantial change, describe how you would meet the contract starting from the existing system before the patch. Look for an alternative that eliminates a whole responsibility, state transition, ownership transfer, or coordination mechanism. If none is plausible, explain the constraint. Compare the complete alternatives against the same scenarios. A set of individually useful safeguards can disappear together when the design removes the failure mode.

Favor changes in this order where applicable.

1. Restore working baseline code and delete unnecessary additions with their dependencies.
2. Reuse an authoritative value, existing lifecycle, or proven path.
3. Change operation order so a retry, cache, handoff, or synchronization step becomes unnecessary.
4. Combine paths with identical guarantees. Keep genuinely different failure semantics visible.
5. Simplify newly introduced branches, names, and comments. Extend the existing path where possible. Restructure it only when a smaller change cannot meet the contract.

Make the functional difference easy to review. Preserve existing statement order, indentation, names, and comments wherever possible. Avoid moving or reformatting unchanged blocks.

## Prove the maintenance benefit

Apply a simplification only when you can establish both claims independently.

1. **The change preserves the contract.** Check required behavior and architectural constraints against the evidence.
2. **The change makes maintenance easier.** Compare what a maintainer must understand, change, or verify in each version. Name a concrete task that gets easier and weigh it against any new work the replacement creates.

Prefer fewer independent states and invariants, clearer ownership and threading, fewer exceptional paths, narrower interface changes, then clearer local control flow. If the only gain is fewer lines, symbols, or duplicate bodies, keep the current version.

Judge a single-use abstraction by what it lets the reader understand or ignore. Avoid replacing a short explicit branch with indirection that forces readers to reconstruct the decision across files.

- Remove an intermediate brightness cap when a stricter final cap always dominates it and invalid inputs still produce the same result. A maintainer can then verify the effective limit in one place.
- Keep named sRGB conversions when they separate standard transfer functions from a custom highlight curve. Keep a shader macro when it lets maintainers edit GLSL directly. Byte-identical output says nothing about the cost of editing escaped strings.

## Challenge state and coordination

For each new condition, identify the reachable cases it separates, why they require different behavior, and what would fail without it. Check whether an earlier guard or an existing invariant already proves the same fact. Before merging repeated checks, establish that the value is stable and evaluation has no relevant side effects. Name conditions for observed outcomes. A failed window binding alone cannot establish that the window rejected a particular format.

For each consequential new field, flag, counter, cache, lock, or queue handoff, identify its owner, writers, readers, lifetime, and reset conditions. Ask which combinations are valid after cancellation, replacement, partial failure, or retry. Look for two fields that describe the same fact or must always be changed together.

Try deriving values at the point of use, keeping them local, confining mutation to one existing owner, or representing state through object lifetime. Distinguish intent from observed state when operations can fail. A requested mode and the active mode may legitimately differ. If both must exist, explain which one governs each decision.

Count the cost of the replacement too. A cache that removes a wait can introduce invalidation, stale reads, periodic work, and another lock. Compare that cost with narrowing the critical section or reusing an existing source. Avoid moving complexity into helpers, callers, tests, or background work just to shorten the target function.

## Choose evidence that can disprove the claim

For each material candidate, predict what a caller would lose if the mechanism disappeared, under which trigger, and what observation would reveal it. Separate independent claims. A failure when a layer is removed early can justify keeping it until submission. It cannot by itself justify waiting for compositor confirmation.

Use the least costly evidence that settles the uncertainty.

- For equivalent conditions or redundant state, trace assignments, enumerate transitions, or use a truth table. For lifetime and concurrency, establish ownership and ordering across every relevant exit. Passing tests alone cannot rule out a race.
- For behavioral differences, compare the current version and simpler alternative with the same inputs through the relevant entry point. Confirm which source, build and path ran. For opt-in changes to shared code, compare feature-off behavior with the baseline for the entire change. Use the immediate parent only when it is that baseline. Reuse prior results only when the relevant path and conditions still match.
- Vary one mechanism at a time when attributing a failure. When a design removes several pieces together, test the complete alternative first. If it fails, isolate the necessary guarantee before restoring complexity.
- If a passing test could miss the defect, use a deliberately broken control. For recovery, inject the failure, inspect the remaining state, and try the next operation. Repeat timing-sensitive comparisons. Measure performance on representative workloads with run-to-run variation.
- Measure the outcome the caller cares about. A playback clock can advance over a frozen picture. Host fault injection can establish ownership and retry decisions. Device or compositor claims require observations on the actual runtime.

If a counterexample changes an observable outcome, identify what excludes it before applying the reduction. A public input's default and example calls alone do not constrain its domain. Cite the contract, type, or enforced invariant. If the restriction is an assumption, leave that path unchanged and give a conditional recommendation.

If evidence is inconclusive, name the specific missing observation and preserve the required guarantee. Avoid adding machinery solely to cover an unverified possibility. Scale experiments to the risk and the decision they can change.

## Apply, reassess, and stop

Apply supported simplifications within the requested scope. Preserve tests for required outcomes. If a test asserts the discarded mechanism, replace that assertion with one that detects the underlying regression. Keep unrelated tests intact. Remove temporary variants and instrumentation from the deliverable.

Before final validation, review every hunk against the original pre-change baseline, including edits from earlier iterations. Restore incidental changes within scope. If an earlier deletion left a helper, flag, API, or test fixture without a purpose, remove it too. Preserve independent user edits, even within the same hunk.

Compare the result with the version you were asked to simplify, ignoring diff statistics and development history. Which version would you choose to trace success, failure, and recovery or to make the next related change? Undo your edits where the benefit disappears in the complete design. When code changes, rebuild and run focused regressions on the final combination.

Stop when consequential choices have evidence or a concrete evidence gap and further edits would only rearrange complexity, weaken a guarantee, or widen scope. Zero edits can be the correct result. Do not chase a line-count target, a fixed number of passes, or a clean automated review.

Lead the handoff with what changed and what earned its place. For consequential decisions, give the alternative, trigger, observation, and scope. Separate demonstrated results from assumptions and unverified runtime behavior. Link focused evidence when useful.
