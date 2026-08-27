# Copilot instructions

## Repository overview

This repository contains the HACS custom integration **Home Assistant Indoor
Walking Tracker**. The integration's technical domain is
`indoor_walking_tracker`, and its Python package lives at
`custom_components/indoor_walking_tracker`.

The repository is currently a foundation only. The config flow and config-entry
lifecycle are implemented, but no `sensor.py` or tracking data source exists
yet. Do not invent a data source or sensor behavior when extending the
integration; define that behavior explicitly in the relevant feature change.

## Architecture

- `custom_components/indoor_walking_tracker/__init__.py` is the integration
  entry point. `async_setup` initializes `hass.data[DOMAIN]`.
- `async_setup_entry` stores each config entry's data under its entry ID.
  `async_unload_entry` removes that data. New platforms should use this
  lifecycle rather than creating separate global state.
- `config_flow.py` provides the user setup flow and options flow. The
  integration is intentionally single-instance: the config flow sets the
  unique ID to `DOMAIN` and aborts if it is already configured.
- `const.py` is the source for the domain and shared constants. Reuse these
  constants instead of repeating string literals.
- `manifest.json` is Home Assistant integration metadata. `hacs.json` declares
  the repository as a HACS integration repository with
  `content_in_root: false`.
- `strings.json` contains the source UI strings and
  `translations/de.json` contains the German translation used by the project.
  Keep config-flow translation keys synchronized when changing the flow.
- `README.md` is the user-facing documentation and currently describes the
  setup as a work in progress.

## Conventions

- Follow Home Assistant's asynchronous setup APIs and type annotations already
  used by the integration.
- Use relative imports for package-local constants and keep shared identifiers
  in `const.py`.
- Config-entry setup should remain safe to unload and reload. Store
  per-entry state below `hass.data[DOMAIN][entry.entry_id]`.
- Preserve the existing one-instance semantics unless multi-instance support
  is an intentional feature.
- Keep integration code and identifiers in English; user-facing config-flow
  text is maintained in German.
- Keep `manifest.json`, `hacs.json`, and translation JSON valid and update
  related metadata together when changing integration structure.
- The HACS installation layout relies on the integration remaining under
  `custom_components/indoor_walking_tracker`; do not move it to the repository
  root without also changing the HACS metadata and documentation.

## Sensor architecture

When tracking functionality is added, expose it through Home Assistant
platform modules (for example `sensor.py`) and load those platforms from the
config-entry lifecycle. Keep the tracker state per config entry under
`hass.data[DOMAIN][entry.entry_id]`; do not use module-level mutable state.

Sensor entities should derive their identity and naming from the config entry
and shared constants, and should update through Home Assistant's async entity
patterns rather than blocking I/O in callbacks. The data-source contract,
measurement units, device classes, state classes, and restore behavior must be
defined together with the feature. Update the manifest, translations, README,
and tests whenever a new user-facing platform is introduced.

## Test coverage

There are currently no tests or test dependencies. When tests are introduced,
place them in a repository-level `tests/` directory and mirror the integration
areas being tested. Config-flow tests should cover first setup, duplicate
configuration, submitted options, and invalid input. Platform tests should
cover entity creation, unique IDs, native values, units, updates, and unload
behavior.

Keep Home Assistant test fixtures and dependency versions in the repository's
test configuration once that configuration exists. A single test should be
invokable through the chosen test runner's node/path selector; document the
exact command in this file at the same time the runner is added.

## CI configuration

No CI workflow is currently present. When CI is added, keep its checks aligned
with the repository's actual tooling: validate Python syntax and JSON metadata,
run the focused test suite, and run the configured lint/type checks. Workflow
changes should update this section with the exact local equivalents so a
failure can be reproduced without GitHub Actions.

## Build, test, and lint

No build system, dependency manifest, test suite, or lint configuration is
currently present. There is therefore no repository-defined build, test, lint,
or single-test command yet.

For the current foundation, the available lightweight validation is:

```bash
python -m compileall -q custom_components
python -m json.tool custom_components/indoor_walking_tracker/manifest.json
python -m json.tool custom_components/indoor_walking_tracker/strings.json
python -m json.tool custom_components/indoor_walking_tracker/translations/de.json
python -m json.tool hacs.json
```

These commands validate Python syntax and JSON metadata only. Home Assistant
runtime validation requires a Home Assistant development/test environment,
which is not configured in this repository.
