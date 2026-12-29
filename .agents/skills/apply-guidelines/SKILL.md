---
name: apply-guidelines
description: Check completed Sanutal Air integration changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] State is read only from the standalone state scripts, never from click
      handlers. Missing, conflicting or unknown state raises an error.
- [ ] Every write is confirmed by reading the device back, and a failed
      command is not retried automatically.
- [ ] Parser changes have tests with small, authored HTML fixtures, including
      the misleading click-handler code. Vendor files are not committed.
- [ ] Entity IDs stay tied to the config entry. A hostname or IP address is
      not used as a hardware ID.
- [ ] `strings.json` and `translations/en.json` change together.
- [ ] The integration `version` is unchanged unless a release was requested,
      and no command was sent to a real unit.

## Checks

Confirm that the checks relevant to the change passed: `ruff check
custom_components tests`, `ruff format --check custom_components tests` and
`pytest -q`.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
