---
name: ahoy-tdd
description: Work test-first in an Ahoy run, where the plan already agreed the tests and no one answers questions. Use when an Ahoy dispatch gives you a work package with test_ids.
---

# Test-first in an Ahoy run

The `tdd` skill says what a good test is and how the red and green loop works; read it when the run has it. This skill
says what is different when you run unattended on an approved plan. Where the two differ, this one wins.

- **The seams are already agreed.** Do not ask anyone to confirm them: they were agreed when a person approved the plan,
  and they are the `test_ids` in your dispatch. If an assigned test cannot be written at a public interface as named,
  say so in `remaining_gaps`; if that leaves its criterion unprovable, report `blocked` with a `blocker_question`.
- **One criterion at a time, red before green.** For each assigned criterion in `test` mode: write its test under the
  assigned name, run it and see it fail for the reason the criterion gives, write the smallest code that makes it pass,
  and run it again. Then the next criterion. Never write all the tests first and all the code after.
- **Outside in.** When a criterion is observable from outside (a screen, an endpoint, a state transition), the test at
  that level is the outer test: write it first and see it fail, drive the inner code with smaller tests, and finish the
  criterion when the outer test passes. Your profile names the outer test of your repository.
- **Run the narrowest test in each cycle**, and the full validation commands once, at the end.
- **Refactoring is not part of the loop, but it is part of the package.** Keep each cycle to red, then green. Once every
  criterion is green, simplify, with the tests still green after each change. Nobody after you will: the reviewer
  cannot edit code.
- **Criteria with no test.** In `native_validation` or `static_absence` mode there is no test to write first: implement
  the criterion, then run the validation its rationale names.
