---
name: update-dependencies
description: Update the tooling and package dependencies of this repository, with its check commands, landing rule and known blocked updates. Use when asked to update, bump or audit dependencies here, or when a dependency update is blocked.
---

# Update dependencies

<!-- workflow: example=update-dependencies version=2026-12-29 -->

Home Assistant custom integration tested with a pip requirements file.

## System tooling updates

Python has no LTS line. CI uses Python 3.14; run the checks with the same version in a virtual environment
outside the checkout, never with the system pip.

## Package updates

1. `requirements-dev.txt` holds the only pins; keep them exact. The pytest plugin selects the Home Assistant
   version, so do not pin Home Assistant separately.
2. Install in the virtual environment, then verify:

   ```bash
   pip install -r requirements-dev.txt
   pip check
   ruff check custom_components tests
   ruff format --check custom_components tests
   pytest -q
   ```

3. Hassfest and HACS validation run in CI. Never deploy to or restart a live Home Assistant to test an update.

## Landing

Pushing to `main` runs checks and publishes nothing. A routine update that passes every check can land on
`main`; anything else goes through a pull request. Do not change the integration `version`, tag, or publish a release.

Commit as `chore(deps): ...`. Look for an open dependency pull request first and reuse it when it fits.

## Known caveats and blocked updates

Recheck every entry on each run. Remove it once the blocker is gone, and add new ones in the same change as
`- <package> <version>: blocked by <reason> (evidence, date); recheck when <condition>.`

- `hacs.json` declares Home Assistant 2026.3.0 as the minimum. No pytest plugin release targets exactly that
  version, so it is untested; 2026.3.1 passed with plugin 0.13.317 (2026-12-09).
- `habluetooth` 7.1.2 is the version in Home Assistant's `package_constraints.txt`; it moves with Home Assistant.
  10.x removes `recover_adapter`, which the pytest plugin patches (2026-12-30).
