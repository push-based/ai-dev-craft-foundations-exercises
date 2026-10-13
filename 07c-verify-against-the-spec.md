# Exercise: Verify against the spec

In this exercise we act on the report of the verifier you started in exercise 07b, the same way as in exercise 06b.

## Goal

At the end of this exercise the export-and-share increment is built from a spec you reviewed, and the verifier's check against `spec.md` leaves no `blocking` finding open.

## 1. Decide each finding

The verifier classifies, and you decide. When it finishes, check that every finding has a class, and that `git status` reports a clean working tree. Then go through the report as in exercise 06b:

1. Fix every `blocking` finding in the main session, in one batch, and run `pnpm build` and `pnpm test`.
2. Decide each `question`, if there is one, yourself, or move the case out of scope. A question about the spec is a gap in the spec, so write your decision into `spec.md` too.
3. Leave each `note` as a note, or add it to `tasks.md` as a new open task.

The verifier checks the change against `spec.md`, so a case the spec doesn't name stays unchecked. If you wrote down a problem in exercise 07b, step 3, that the report doesn't list, add an acceptance criterion for it to `spec.md`, and fix it in the same batch as the `blocking` findings.

Commit the result:

```bash
git add -A
git commit -m "Fix the verifier's blocking findings"
```

Checkpoint: every task in `tasks.md` is ticked, `pnpm build` and `pnpm test` pass, and no `blocking` finding is open.

Well done, you took a change from a ticket to a checked result, and you read every diff on the way.

## 2. BONUS: Let a second agent write tests from the spec

> [!NOTE]
> This is a bonus step. Nothing later depends on it.

The task sessions wrote the code and its tests from one reading of the task. Ask a second sub-agent to write tests from `spec.md` alone, without reading the code, and compare them with the tests the task sessions wrote:

```text
Use a sub-agent that reads only specs/spec.md and the test configuration, such as the vitest and tsconfig files. Write one test for each acceptance criterion, with the expected values taken from specs/spec.md. Don't read the feature code or the existing spec files. Then run the new tests.
```

Which criteria did the 2 sets of tests cover differently? A new test that fails on code the old tests call correct is a finding.

Checkpoint: you can name each criterion where the new tests and the task sessions' tests disagree, or you've confirmed that they agree on all of them.
