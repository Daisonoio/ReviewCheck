# Review state: saving, resuming, invalidating

The state lets a review pause and resume. It records decisions and a fingerprint of the code,
never the code itself.

## Where

- `<git-dir>/reviewcheck/state.json`, where `<git-dir>` is the output of `git rev-parse --git-dir`.
- For every type of source (local branch, local detached, pr, commit or range) save the state in a different file,
e.g. `local-<branch>.json`,`local-detached-<sha>.json`, `pr-<number>.json`, `commit-<sha>.json`, `range-<A>-<B>.json`.
place this files into the <git-dir>/reviewcheck/

Inside the git directory the file is never committed, belongs to one repository (and one
worktree), and needs no `.gitignore` entry. Create the folder if it does not exist.

## Shape

Follow [../assets/state.schema.json](../assets/state.schema.json). In short:
- `schema_version`, `source` (what is being reviewed), `head` (`git rev-parse HEAD`),
  `context_level`, `mode`;
- `files`: for every file in the plan, its content fingerprint from `git hash-object <path>`;
- `blocks`: id, title, citations, `status` (`pending`, `accepted`, `correction_requested`,
  `reopened`), and the person's `note` for corrections;
- `current_block_id` and `closed`.

## When to write

- After planning: all blocks `pending`, `current_block_id` = first block.
- After every decision: update that block, move `current_block_id`, write the file immediately.
- On "pause": write and confirm where the review will resume.
- On close: set `closed: true` after the person confirms the summary.
- On Start: show an advice that will be confirmed by user, if the state will not be saved.
- If the state will not be saved, show a sumary in this example format:
`reviewcheck-resume v1 | local-feature-discount | head 8e421bf`
`1. accepted    | PricingRules.MaxDiscountPercent — added | PricingRules.cs:5`
`2. correction  | PricingRules.Clamp — modified | PricingRules.cs:8-9 | "check negative percent"`
`3. pending     | DiscountCalculator.ApplyDiscount — added | DiscountCalculator.cs:3-12`


## Resuming

1. Read the state. If `closed` is true, offer a new review instead.
2. Recompute `git hash-object` for every file in `files`.
3. For each file whose fingerprint changed: set its accepted or corrected blocks to `reopened`,
   tell the person which blocks and why ("this file changed since you reviewed it").
4. If new changed files appeared, offer to add them as new blocks.
5. Tell the person where they are: block k of N, decisions so far, blocks reopened.
6. Use `null` for a file that doesn't exist. A file is changed when the footprint is different from the actual and `null` count as another value.
7. On the resume reopen block of the changed files and all others that are directly bounded, only first level. That's valid for local review and for PR review. New modifications into the files will be new blocks.



## Never

- Never store code, explanations, or file contents in the state.
- Never mark a block decided without the person's explicit words.
