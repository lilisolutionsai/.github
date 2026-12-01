# .github

Organization-wide defaults for [lilisolutionsai](https://github.com/lilisolutionsai).

Files here apply to every repository in the org that does not define its own equivalent.
This repository is public because GitHub only applies org-wide issue templates from a
public `.github` repository — keep it free of anything not meant to be world-readable.

## Contents

- `.github/ISSUE_TEMPLATE/developer-request.yml` — the Developer Request issue form.
- `.github/ISSUE_TEMPLATE/automation-handoff.yml` — the Automation Handoff issue form (handoff standard v0.2).
- `.github/ISSUE_TEMPLATE/config.yml` — disables blank issues so requests go through the form.
- `.github/pull_request_template.md` — the default pull request description.
- `.github/CODEOWNERS` — lili-ops reviews every change to this repository (this repo only; not inherited).

A repository that adds its own `.github/ISSUE_TEMPLATE/` folder overrides these defaults entirely.
Likewise, a repository with its own `pull_request_template.md` (in `.github/`, the root or `docs/`)
uses that one instead of this default; the two are not merged.
