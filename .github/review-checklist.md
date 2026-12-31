# Review checklist

Reviewer checks the ticket branch against its acceptance criteria first, then this list. Label each finding **blocking**, **should-fix**, or **nit**. Only blocking findings send work back.

## Blocking if violated

- [ ] Every acceptance criterion in the ticket file is met, or the gap is reported.
- [ ] Tests pass.
- [ ] Lint and formatting pass.
- [ ] No new bug, crash, data loss, or broken existing behavior found.
- [ ] No security problem: injection, missing auth check, secrets in code or logs, unsafe deserialization.
- [ ] No conflict with `.agents/decisions.md`.
- [ ] Changes stay on the ticket branch and within the ticket's scope.
- [ ] Tests were not weakened, skipped, or deleted to get a pass.

## Should-fix

- [ ] New behavior has tests that check observable behavior.
- [ ] Edge cases and error handling are covered.
- [ ] Public API, config, or migration changes are documented.
- [ ] No unrelated changes mixed into the ticket.

## Nit

- [ ] Naming and style match the surrounding code.
- [ ] No dead code, debug output, or leftover TODOs.

## Round 2 and later

- [ ] Only verify earlier blocking findings and that fixes did not break tests or lint.
- [ ] No new should-fix or nit findings.
- [ ] Flag a repeated blocker so it can be escalated to `needs-human`.
