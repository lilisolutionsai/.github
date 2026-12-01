<!--
Thanks for the PR. Fill in each section below; the comments (like this one) are hidden when the PR is shown.
Write for a reviewer who has not seen the issue or talked to you about it.
Delete a section only where it says you can. "n/a" with a short reason is fine anywhere else.
-->

## Summary

<!--
One or two sentences: what this PR changes, in plain words.
Example: "Enables the Vertex AI API on the shared tools project so the podcast plugin can call TTS."
-->

## Why

<!--
The problem or request behind the change, and why this is the right fix.
Link the issue:
- "Closes #N" closes an issue in this repo when the PR merges.
- "Refs owner/repo#N" links an issue in another repo, or one this PR only partly answers.
-->

## Type of change

<!-- Tick every box that applies. -->

- [ ] Bug fix (fixes something that was broken, no change to intended behaviour)
- [ ] New feature (adds behaviour, nothing existing changes)
- [ ] Breaking change (existing users, callers or configs must change)
- [ ] Infrastructure or deployment (cloud resources, IAM, CI/CD, environments)
- [ ] Security or access control
- [ ] Refactor or clean-up (no behaviour change)
- [ ] Documentation only
- [ ] Dependency update

## What changed

<!--
The main changes, one bullet each, so a reviewer knows where to look.
Point at files or components, and say which changes need the closest look.
-->

-

## How it was tested

<!--
What you ran and what you saw, so a reviewer can repeat it:
- Commands (test suite, linter, `terraform plan`, a local run) and their result.
- Plan or test output: paste a short excerpt or link the CI run.
- Manual checks: the steps you took and the result.
If you could not test something, say what and why. "Not tested" is an honest answer; a silent gap is not.
-->

## Risk and rollback

<!--
- What could break, and who would notice (users, other services, other teams)?
- Does it need a redeploy, a migration, a release tag or a manual step after merge? List them in order.
- How do we undo it? "Revert this PR" is fine if that is enough. Say so if data written after the
  deploy, or a resource created by it, would not be undone by a revert.
-->

## Screenshots or output (delete if not relevant)

<!-- Before and after for UI changes; plan or log excerpts for infra. Remove any secret or patient data first. -->

## Notes for reviewers (delete if none)

<!-- Open questions, trade-offs you made, follow-up work left for another PR, or anything you want a second opinion on. -->

## Checklist

<!-- Tick a box only when it is true. Leave it unticked and say why if it does not apply. -->

- [ ] The PR does one thing, and the title says what it is (for example `feat: …`, `fix: …`, `docs: …`).
- [ ] I reviewed my own diff before asking for review: no debug code, commented-out blocks or unrelated changes.
- [ ] Tests, a plan or a manual check cover the change, and the result is in **How it was tested**.
- [ ] CI passes, or every failing check is explained above.
- [ ] No secrets, credentials, tokens or patient data (PHI) in the code, logs, screenshots or this description. Say where a secret lives, never what it is.
- [ ] Docs, the README or runbooks are updated if behaviour, setup, configuration or a command changed.
- [ ] Breaking changes are called out in **Type of change**, with the steps callers must take.

### Infrastructure or deployment (delete this section if the PR touches none)

- [ ] Every cloud resource this creates, changes or deletes is listed in **What changed**, with its project and environment.
- [ ] The plan shows only the changes described above: no unexpected destroys or replacements.
- [ ] IAM changes grant the least access the job needs, and are bound to groups or service accounts rather than individuals where possible.
- [ ] **Risk and rollback** says whether it needs a redeploy or release, and how to roll it back.
