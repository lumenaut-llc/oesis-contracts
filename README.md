# OESIS Contracts

What should a sensor send, and what will the service accept? This repository pairs machine-readable schemas with examples and plain-language notes for the [Open Environmental Sensing and Inference System](https://github.com/lumenaut-llc/oesis-program-specs).

## Trace one observation

1. Open the [bench-air example](v0.1/examples/node-observation.example.json). Find `observed_at`, the node ID and the temperature reading.
2. Compare those fields with the [JSON Schema](v0.1/schemas/node-observation.schema.json) and the [observation notes](v0.1/node-observation-schema.md).
3. Validate the examples before changing a consumer. The [Python runtime](https://github.com/lumenaut-llc/oesis_runtime) carries its own example snapshots.

## Validate the examples

Use an isolated Python environment at the repository root. These versions match the [validation workflow](.github/workflows/validate.yml).

```sh
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install jsonschema==4.23.0 referencing==0.35.1
python3 scripts/validate_examples.py
```

The [validator](scripts/validate_examples.py) checks v0.1, v1.0, v1.5 and the [bundle](bundles/contracts-bundle/). A successful run ends with `All examples validate against their schemas.`

## What's in here

| Path | Contents |
|------|----------|
| [`v0.1/`](v0.1/) | Baseline lane: bench-air node observations, consent, sharing, rights requests, operator access |
| [`v0.2/`](v0.2/) — [`v0.5/`](v0.5/) | Overlay lanes (inherit v0.1 baseline; runtime adds test-fixture overlays) |
| [`v1.0/`](v1.0/) | Fielded lane: trust scoring, multi-node composition, deployment metadata. Planned: observation-schema admissibility facts per [`calibration-program.md`](https://github.com/lumenaut-llc/oesis-program-specs/blob/main/architecture/system/calibration-program.md) §C — tracked as gap G17 |
| [`v1.5/`](v1.5/) | Bridge lane: house-state, equipment-state, intervention events, verification outcomes. Adapter-derived observation facts per [`adapter-trust-program.md`](https://github.com/lumenaut-llc/oesis-program-specs/blob/main/architecture/system/adapter-trust-program.md) §C land here — tracked as gap G18 |
| [`bundles/contracts-bundle/`](bundles/contracts-bundle/) | Published snapshot for downstream consumers |
| [`LANE-INDEX.md`](LANE-INDEX.md) | Detailed lane-by-lane navigation |

Each lane directory contains:

- `*.schema.md` — human-readable schema prose
- `schemas/*.schema.json` — machine-verifiable JSON Schema documents
- `examples/*.example.json` — canonical example payloads that validate against the schemas

## Lane model

Contracts follow the same lane model as the runtime. Canonical examples live here for **v0.1**, **v1.0**, and **v1.5**; overlay lanes v0.2–v0.5 inherit from v0.1 and add their overlays only inside the runtime's test fixtures.

## Consumers

| Repository | How it consumes contracts |
|------------|---------------------------|
| [oesis_runtime](https://github.com/lumenaut-llc/oesis_runtime) | Mirrors examples under `oesis/assets/v*/examples/`; hand-codes validators per lane; parity enforced by `cross_repo_sync_check.py` in oesis-program-specs |
| [oesis-program-specs](https://github.com/lumenaut-llc/oesis-program-specs) | References contracts from architecture, release, and governance docs via absolute GitHub URLs |
| External downstream | Pulls [`bundles/contracts-bundle/`](bundles/contracts-bundle/) as a pinned snapshot with its own manifest |

See [`CONSUMING.md`](CONSUMING.md) for the full consumer guide — lane selection, validation patterns, sync discipline, and the step-by-step dev loop for adding a new contract.

## License by file type

The [license matrix](LICENSES.md) and [notice](NOTICE.md) distinguish these materials.

| Material | License |
| --- | --- |
| Schemas and examples matching `*.schema.json` and `*.example.json` | [GNU AGPL v3 or later](LICENSE) |
| Markdown documentation and contract prose | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |

See [OESIS Hardware](https://github.com/lumenaut-llc/oesis-hardware) for device designs. Check [CONTRIBUTING.md](CONTRIBUTING.md) before proposing a schema change.
