# Upstream and data audit — 20 December 2026

## Snapshot checked

- Upstream repository: [Dboire9/POE2_HTC](https://github.com/Dboire9/POE2_HTC)
- Upstream package version: `1.2.0`
- Upstream HEAD pinned as submodule: `90960e75a66bfe4fc0a92bb9028c0a3505ff2f73`
- Upstream licence: AGPL-3.0
- Upstream `data/shipped-patch.json`: `1.0.0`
- ExileData published PoE2 dataset: `1.0.0.5.3`, published 18 December 2026 (per ExileData downloads documentation).

## Findings

### Engine and tests

The upstream repository contains separate TypeScript packages for the crafting engine and optimizer, a substantial unit-test suite, a React/Vite client, versioned data, and CI workflows. The top-level README describes analytic weighted-pool planning, an adaptive Markov policy solver, Monte Carlo validation, and poe.ninja price refresh.

There is a documentation inconsistency worth resolving before adoption: `packages/engine/README.md` still describes a phased engine and lists augmentation, regal, exalt, annulment, essences and desecration as future work, while the top-level `docs/ALGORITHM.md` describes a much broader currency model. The presence of tests named for currencies is evidence of test files, not proof that every mechanic is complete or correct. Audit implementation and tests directly before relying on any feature.

### Modifier weights and assumptions

The upstream data-layer documentation says normal spawn weights are joined from poe2db community data, not directly taken from game files. It documents:
- Desecrated modifier weight of 2,500, measured from 40 bones' offers in game.
- Rune modifier pools with no published weight.
- Some manually authored/community-verified overrides.
- A data-integrity test which checks structure and invariants.

The algorithm documentation itself identifies assumptions and approximations, including Desecrated weights, rune pools, and mean-field treatment of junk modifiers in the expected-cost solver. Such outputs must remain labelled and cannot be described as fully exact game odds.

### Patch compatibility

The upstream `data/shipped-patch.json` still names `1.0.0`. It must not be used as if it represented patch `1.0.0.5.3`. The current ExileData downloads page reports PoE2 `1.0.0.5.3`, published 18 December 2026. ExileData also distinguishes the live game patch reported by the patch server from its newest published export; these must be checked separately.

ExileData exports game-client files and provides patch manifests and SHA-256 checksums. Its documentation does not claim that its game-file spawn-weight fields are the relative probabilities needed by the crafting solver. In particular, binary eligibility values must never be treated as relative weights.

## Decision and integration status

The upstream project is pinned as a Git submodule at `vendor/poe2-htc` to preserve provenance and avoid an untracked copy. It is the leading solver candidate, not a production-trusted dependency yet.

The submodule has **not** been built or tested in this environment. No claim is made that upstream CI is green for this pinned revision, that the engine's full mechanics are correct, or that its patch 1.0.0 data is compatible with 1.0.0.5.3.

## Required gates before live recommendations

1. Clone with submodules and run the upstream CI command set: unit tests, all type checks, lint, build and E2E tests.
2. Resolve the engine README / algorithm-documentation discrepancy against the actual exported engine API and implementations.
3. Produce a currency-by-currency capability matrix from implementation and test evidence.
4. Build a new patch-specific dataset for the current game patch; do not mutate the upstream 1.0.0 snapshot in place.
5. Validate every weight source, every assumed pool and every currency transition. Preserve source, date, method and uncertainty.
6. Cross-check representative probability outputs against independent calculations and in-game observations.
7. Only then enable the affected planning routes in Exile Foundry.

## Sources

- Upstream README: https://github.com/Dboire9/POE2_HTC/blob/main/README.md
- Upstream engine README: https://github.com/Dboire9/POE2_HTC/blob/main/packages/engine/README.md
- Upstream algorithm notes: https://github.com/Dboire9/POE2_HTC/blob/main/docs/ALGORITHM.md
- Upstream data-layer notes: https://github.com/Dboire9/POE2_HTC/blob/main/docs/data-layer.md
- Upstream shipped patch: https://github.com/Dboire9/POE2_HTC/blob/main/data/shipped-patch.json
- ExileData downloads and patch semantics: https://docs.exiledata.dev/downloads
- ExileData sources and provenance: https://docs.exiledata.dev/sources


## Additional verification against implementation and live patch feed

At 2026-12-20 12:24:15 UTC, ExileData's live patch feed reported PoE2 game patch `1.0.0.5.3`. Its downloads documentation reports the published dataset as `1.0.0.5.3`, published 18 December 2026. Thus the current game patch and newest published ExileData export match at the time checked. This does **not** make the upstream POE2_HTC `1.0.0` crafting dataset current.

The implementation/test audit also found these specific caveats:

- `currency.test.ts` explicitly documents that the old Java-parity model does not enforce the Magic 1-prefix / 1-suffix limit in the shared item state, and leaves this as a validation gap. This affects legality and probability for Magic-item actions.
- `omens.test.ts` contains a TODO for Omen of Greater Exaltation, deferred to a later optimizer/beam-search layer.
- `assumedWeights.ts` distinguishes inferred weights from unknown placeholder weights, and documents that any inferred weight in a base's pool makes all add-affix odds on that base estimates. Targets with `placeholder:no-counterpart` have unknown weights.
- The upstream tests contain useful hand-computed cases for annulment, chaos, essence, desecration and omens, but individual unit tests do not establish end-to-end state-transition correctness or patch compatibility.
- The upstream algorithm documentation itself acknowledges approximate mean-field treatment of unwanted modifiers in the expected-cost solver, as well as assumptions for desecrated and rune pools.

The new GitHub Actions workflow `.github/workflows/upstream-engine.yml` checks out the pinned submodule and runs the upstream type checks, lint, unit tests, production build and Chromium E2E tests. This is a queued repository CI workflow; it has not been run by this assistant in a local Node environment.

Sources:
- Live patch feed: https://data.exiledata.dev/current.json
- Published dataset documentation: https://docs.exiledata.dev/downloads
- Upstream currency tests: https://github.com/Dboire9/POE2_HTC/blob/main/packages/engine/src/currency.test.ts
- Upstream omen tests: https://github.com/Dboire9/POE2_HTC/blob/main/packages/engine/src/omens.test.ts
- Upstream assumed-weight handling: https://github.com/Dboire9/POE2_HTC/blob/main/packages/engine/src/assumedWeights.ts
