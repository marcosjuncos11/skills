# ub-mode principles as a review lens

Source: [unclebob/ub-mode](https://github.com/unclebob/ub-mode). ub-mode is a way of *working*. Only the principles whose result is visible in a diff are listed here. The process ones (write the failing test first, keep a log, commit in small steps) can't be judged from a diff and are left out.

Like the Zen, this adds no pass. Each principle sharpens a pass that already exists, and a violation is a finding only when it clears the gate in Step 4. When a principle argues for more structure (a new type, a new boundary), the counterweight list still wins: "if the code is already clear and local, leave it" is part of ub-mode too.

| Principle | Pass | What to look for in a diff | Usual remedy |
| --- | --- | --- | --- |
| One decision lives in one place. | 1, 3 | The same rule, threshold, or mapping written in two places that must change together | Move the decision to one owner and have the other call it |
| Ship the smallest edit that solves the problem. | Gate | Drive-by refactors, new options, or helpers the stated intent doesn't need | Cut them from this change |
| Get the data shape right before you write the logic. | 1 | Logic that keeps re-deriving, re-grouping, or re-checking because the structure it reads is the wrong shape: parallel lists, dicts of loosely typed dicts, the same lookup rebuilt in several functions | Reshape the data once, then the logic shrinks |
| Do not bolt a new requirement onto the old design. | 1, 2 | A new boolean parameter, an `if mode == ...` branch, or a special case threaded through several functions to serve one new requirement | Ask what the design would be if the requirement had been there from the start. Propose it only if it clears gate clause 5 |
| Subtract before you add. | 1 | A change that adds a layer next to code it makes redundant and leaves the old code in place | Delete the old path in the same change |
| Make the illegal states impossible. | 1, 2 | Fields that are only valid together, a status plus nullable fields that depend on it, a string where only three values are legal | An enum, a tagged union, or one type per state. Only where an illegal value can reach this code today |
| Check the data where it enters. Inside, trust it. | 4, 6 | Validation repeated deep in the call chain, or missing at the entry point. `if x is None` guards on values the boundary already guarantees | Validate once at the endpoint, handler, or subscriber. Delete the inner guards |
| Keep the business logic in a pure function. | 6 | A rule mixed with the query, the HTTP call, or the clock it depends on | Split the decision from the IO. The decision takes values and returns values |
| Parse outside data once, where it comes in. | 1, 4 | Raw payloads or dicts passed inward and picked apart in several places | Parse to a typed value at the edge and pass that |
| Do not silence the compiler. | 4 | New `# type: ignore`, `cast(...)`, `Any`, `@ts-ignore`, `as unknown as`, non-null `!` with no reason given | Fix the type. If the suppression is legitimate, narrow it and say why |
| Make operations idempotent. | 1 | A handler, job, or migration that double-applies when retried or resumed after a crash: an insert with no uniqueness, a counter increment, a send with no dedupe key | Upsert, check-then-act inside one transaction, or a dedupe key. **Blocking when a retry is a normal event (queues, webhooks, crons)** |
| Separate before serializing shared state. | 1, 6 | New module-level mutable state, a shared cache or accumulator written from more than one path | Give each its own. If it must be shared, one writer, enforced in the structure |
| A guard that only hides the crash is not a fix. | 4 | A `try/except`, `if not x: return`, or default value added at the point of failure, with the cause upstream untouched | Fix where the bad value is produced. Pairs with *Errors should never pass silently* |
| Test behavior, not implementation. | 6 | Tests in the diff that assert on mocks or call order, or that would still pass if the function under test returned nothing | Call the code the way its user does and assert on what that user sees. Delete tests that can't fail for a real reason |
| Pin what the code does before changing its structure. | Gate | Applies to your own proposals: a refactor proposed for code with no test covering it | Say so in the finding's cost line |
