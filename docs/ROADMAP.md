# Roadmap

## Milestone 0 — repository and trust boundary
- [x] Establish repository and product principles.
- [x] Record engine candidates, licensing and patch-data caveats.
- [x] Define data/probability provenance requirements.
- [ ] Import and audit the selected upstream engine.

## Milestone 1 — item and target modelling
- [ ] Item category/base/ilvl/rarity selectors backed by patch data.
- [ ] Existing modifier selectors with tier, roll and fractured state.
- [ ] Prefix/suffix and family-conflict validation.
- [ ] Searchable target modifier builder and tier constraints.
- [ ] Existing target satisfaction detection.

## Milestone 2 — verified mechanics
- [ ] Currency transition model with explicit preconditions and outcomes.
- [ ] Deterministic and probabilistic outcomes distinguished.
- [ ] Exact probabilities only for complete weighted pools.
- [ ] Regression fixtures for each supported action.

## Milestone 3 — strategy and market
- [ ] Candidate strategy comparison with expected cost and success odds.
- [ ] Failure states, recovery routes and destructive risks.
- [ ] Timestamped currency price feed with liquidity checks.
- [ ] Separate base-item, craft-cost and finished-item valuation.

## Milestone 4 — interactive crafting
- [ ] Record actual result after each in-game action.
- [ ] Recompute from the observed item state.
- [ ] Persist and export craft plans with patch/data/engine version metadata.

## Release gate
No release may describe the planner as complete, exact, optimal or current unless the corresponding mechanics, data and tests have been independently validated for the advertised patch.
