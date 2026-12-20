# Engine adoption decision

## Candidate: POE2_HTC

Repository: https://github.com/Dboire9/POE2_HTC

The upstream README describes an exact weighted-pool step planner and a Markov decision process policy solver. It also documents an hourly poe.ninja price refresh and a client-side Web Worker architecture. This is a strong candidate to reuse rather than reimplementing a large solver.

### Blocking checks before adoption

- Upstream package version inspected: 1.2.0.
- Upstream README says the shipped patch data is `1.0.0`; this does not establish compatibility with later 1.0.x game patches.
- Upstream licence is AGPL-3.0. Any derivative distribution must preserve the licence and satisfy its source-availability and notice requirements, including network-use requirements where applicable.
- The complete engine, optimizer, test fixtures and dataset have not yet been imported into this repository.
- The upstream README's claims about exactness and Monte Carlo cross-checks are upstream claims, not independently reproduced results in this repository.

### Decision

**Adopt as the leading engine candidate, not yet as a trusted production dependency.** First audit the mechanics coverage, test suite, data lineage and patch alignment. Keep the UI and data-provenance layer decoupled so the engine can be replaced if the audit fails.

## Candidate: POE2 Crafting Bench

Repository: https://github.com/YacineBedd/POE-Craft

MIT-licensed reference implementation. Its README documents useful simulator and regression-test patterns, but also calls out assumptions for Desecrated/corrupted pools and Vaal outcomes. These assumptions must remain labelled as assumptions; they are not acceptable as verified exact probabilities by default.

## Data-source rule

ExileData eligibility maps containing only 0/1 values are not relative spawn weights. Never normalise them into probabilities. A probability calculation requires a complete pool of positive relative weights, applicable item-level gates, family exclusions, slot limits and currency-specific rules.

## Next audit steps

1. Import the candidate engine's source and test tree with upstream notices intact.
2. Identify every mechanic and modifier-data dependency used by the planner.
3. Compare shipped data version to the current game patch and independently sourced data.
4. Run the upstream test/type-check/build commands in a local Node environment.
5. Add patch-specific regression fixtures before enabling live planning.
6. Expose unsupported mechanics and incomplete pools in the UI rather than approximating silently.
