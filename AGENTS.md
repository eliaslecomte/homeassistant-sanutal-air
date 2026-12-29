# Sanutal Air

Home Assistant custom integration for Sanutal ventilation units, distributed
through HACS. It reads the unit's local HTML interface; there is no API.

- `custom_components/sanutal_air/api.py` parses only the page's standalone
  state scripts. Raise an error on ambiguous or unknown state instead of
  guessing, and never read state from click handlers.
- Every write must be confirmed by reading the device back. Never retry a
  failed command automatically.
- The device has no stable hardware ID: entity IDs belong to the config entry.
  Keep them stable.
- `docs/implementation-plan.md` documents the protocol.
- Update `strings.json` and `translations/en.json` together.
- Verify with `ruff check custom_components tests`,
  `ruff format --check custom_components tests` and `pytest -q`, in a virtual
  environment with `requirements-dev.txt` (Python 3.14).
- Do not change the integration `version`, tag or publish a release unless
  asked. Never send commands to a real unit or a live Home Assistant to test.

Before finishing work, follow the
[apply-guidelines skill](.agents/skills/apply-guidelines/SKILL.md).

Read `.agents/skills/update-dependencies/SKILL.md` before updating dependencies.
