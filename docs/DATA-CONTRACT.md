# Data contract

All game data is patch-scoped and provenance-bearing. A data file is not trusted merely because it parses.

## Dataset manifest

A dataset manifest must contain:

- `schemaVersion`: this repository's data schema version;
- `game`: `poe2`;
- `gamePatch`: exact game patch identifier;
- `datasetRevision`: immutable revision identifier;
- `generatedAt`: ISO-8601 UTC timestamp;
- `source`: name and URL;
- `sourceRevision`: commit, release, or content hash where available;
- `license`: applicable data licence or terms;
- `validation`: status and validation report reference.

## Modifier record

Each modifier must have a stable ID, display name, generation type (`prefix` or `suffix`), item classes/bases, minimum item level, tier identity, roll ranges, modifier family/conflicts, and source provenance. If a field is unknown, it is `null` or absent and the affected calculation is blocked; do not infer a value from the display text.

## Spawn pool

A probability-ready pool must explicitly state:

- the base and item level;
- the currency/action that generated the pool;
- the full eligible outcome set;
- a strictly positive integer relative weight for each outcome;
- the source and revision of those weights;
- all exclusions and constraints applied;
- whether the weights are measured, extracted, community-sourced, or assumed.

A boolean eligibility map is not a spawn pool. Placeholder values, missing weights, unknown exclusions, or assumed distributions cannot produce a verified probability.

## Prices

Each price observation is keyed by item/currency and includes league, source, timestamp, currency unit, observed value, liquidity/volume where available, and staleness threshold. Missing or stale prices remain missing; they are never filled with guessed values.

## Version compatibility

The application compares detected game patch, dataset patch, mechanics-engine compatibility range and price league independently. A mismatch disables affected recommendations and displays the reason. No global `latest` flag may override these checks.
