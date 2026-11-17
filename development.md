# Development

![Repository layout: plugin, worker, overlays, AO server pieces, contracts](images/development.jpg)

## Repository layout

| Folder | What it holds |
|---|---|
| `wordpress-plugin/ao-quill/` | The plugin: settings, schedule, run log, admin screens, abilities, commit and rollback, language links, Instagram, the `language-site` WP-CLI tool |
| `worker/` | The Python worker (`aoq_worker`): pipeline, stages, AO client, WordPress client, web tools, language sites, the installer and `translate-nightly.sh` |
| `overlays/agent_providers/` | The worker's AO agents (`aoq_analyst`, `aoq_writer`, `aoq_editor`, `aoq_structurer`, `aoq_vision`, `aoq_translator`) |
| `ao-server/` | What the AO engine needs: the deterministic checks package and its agent files, optional MCP providers |
| `deploy/` | Container image, Kubernetes CronJob, systemd timer |
| `docs/` | Architecture, decisions (D1, D2, ...), contracts, setup, operations, capability status |
| `scripts/` | `build_contracts.py`, `build_plugin.py` |

## Contracts

Every message between the worker and WordPress, and every AO answer, has a JSON Schema. `scripts/build_contracts.py` generates them all into `docs/contracts/` and copies them into the plugin and the worker. Edit the schemas there, never the copies:

```bash
python scripts/build_contracts.py          # write
python scripts/build_contracts.py --check  # fail if any copy is out of date (also a test)
```

The schemas avoid `$ref`, `const` and `format`, which the WordPress REST validator does not support. AO receives a *loose* version of each stage schema (types, required fields, enums); the worker then prunes the answer against the strict one, so one bad item does not fail a whole call.

## Tests

```bash
# Worker: unit tests with a fake AO bridge and a fake WordPress
cd worker && python -m venv .venv && .venv/bin/pip install -e ".[dev]" && .venv/bin/pytest

# Deterministic AO checks
cd ao-server/checks && ../../worker/.venv/bin/pytest

# Plugin: PHPUnit in Docker
docker compose -f wordpress-plugin/tests-docker/docker-compose.yml run --rm phpunit
```

The worker tests run whole pipelines against fakes: every gate stopping a run with nothing written, revision loops, translation through a fake TranslateGemma, resuming by step and by language. One test fails if any module other than the four network modules imports a network library; another runs a full pipeline with sockets disabled.

## Building the plugin zip

```bash
python scripts/build_plugin.py   # writes out/ao-quill-<version>.zip, with the worker inside (committed files only)
```

## How to add a step check

1. Add or change the stage schema in `scripts/build_contracts.py` and rebuild the contracts.
2. Put the gate in the stage module (`worker/src/aoq_worker/stages/`) with `gate(condition, stage, message)`. A gate is code, never an instruction to a model.
3. Add a case to `test_every_gate_stops_the_run_with_nothing_written` in `worker/tests/test_pipeline.py`.

## Decisions

Design decisions are recorded in `docs/decisions.md`, numbered D1, D2, ... Each says what was observed, what was decided and why. Add one for any change in behaviour.

## Rules for this repository

- No host names, IP addresses, user names or credentials in committed files: examples use `example.com`.
- Human-written content on the site is never changed by AO Quill.
- Branch for every change; `main` is released.
