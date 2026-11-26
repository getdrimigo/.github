## What and why
<!-- Title: <type>(<scope>): <what> [TASK-ID]. One task per PR, about 400 changed lines. -->

Task: [TASK-ID]
Closes #

## Tests
<!-- The task's tests and their results. A test that fails when the logic breaks. -->

## Gates run
- [ ] typecheck, lint, tests, build
- [ ] `secscan` clean (no HIGH/CRITICAL)
- [ ] No secret, `.env*` value or hook bypass

## Security review
- [ ] Touches auth, payments, user data, uploads or public endpoints: the security pass is done (link it), or this box is N/A.
