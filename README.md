# Exile Foundry

A Path of Exile 2 item-crafting planner focused on the practical question: **given the item I have and the affixes I want, what are the legal ways to get there, what are the odds, and what should I do next?**

> **Status: rebuild in progress.** This repository is the new implementation, not a claim that the earlier prototype already provides a complete currency-transition solver. Probability and cost outputs will be shown only when the underlying mechanics and data are sufficiently evidenced.

## Product principles

1. Start from the real item: category, base, item level, rarity, existing affixes, tiers, rolls, and fractured/protected state.
2. Define the destination with legal target affixes and minimum tiers. Existing affixes can satisfy targets.
3. Plan only legal crafts. Model currency transitions and affix-family/slot restrictions explicitly. Binary eligibility is not a probability weight.
4. Separate facts from assumptions. Every mechanic, data file, probability, and price carries provenance, patch and freshness metadata.
5. Be honest about uncertainty. Unsupported or stale mechanics disable affected calculations rather than silently falling back to invented odds.
6. Show the next action, resulting item state, success probability, cost basis, failure outcomes and recovery choices.
7. Keep the craft stateful. Users can record each in-game result and re-plan from the item they actually have.

## Planned architecture

- **UI:** searchable item/base and modifier selectors, current-item editor, target editor, plan comparison and interactive craft log.
- **Data registry:** versioned bases, modifier definitions, tiers, item-level gates, families, spawn weights and provenance.
- **Mechanics engine:** pure functions for legal state transitions and weighted outcomes.
- **Planner:** exact finite-state probabilities for supported fixed plans; expected-cost / adaptive policy solver only for fully modelled state spaces.
- **Market adapter:** live currency prices with league, timestamp, source and liquidity checks. Base-item and finished-item prices remain separate.
- **Validation:** deterministic unit tests, regression fixtures, Monte Carlo cross-checks (validation only), and browser-level workflows.

## Upstream research and licensing

- [POE2 How To Craft (POE2_HTC)](https://github.com/Dboire9/POE2_HTC) — TypeScript engine and MDP approach; upstream is AGPL-3.0. Any code copied or adapted from it must retain notices and comply with AGPL-3.0. Its README currently describes shipped modifier data as patch 1.0.0, so it is not automatically considered current for later 1.0.x patches.
- [POE2 Crafting Bench](https://github.com/YacineBedd/POE-Craft) — useful reference implementation and test approach; MIT licensed. Its README documents assumptions for some Desecrated/corrupted pools and Vaal outcomes; those assumptions must not be presented as verified game odds.
- [poe2-toolkit](https://github.com/rajtik76/poe2-toolkit) — extraction tooling for game data; extraction does not itself establish that extracted data has been interpreted correctly.
- [ExileData](https://data.exiledata.dev/) — patch/data index and datasets. Binary eligibility fields are not relative spawn weights.

No upstream repository is treated as an authoritative source for every mechanic. Data and mechanics must be cross-checked against the current game patch and documented independently.

## Version and freshness policy

The app must record separately: detected game patch; dataset patch and build timestamp; modifier/weight source and revision; mechanics implementation revision; market league and price timestamp.

A patch mismatch or missing required data must be visible and must block affected calculations. Never label a dataset latest solely because a URL named current.json resolves.

## Probability policy

- A probability requires a complete, validated outcome pool with relative weights and all relevant restrictions.
- Eligibility flags such as 0/1 are not a probability distribution.
- Unknown or placeholder weights invalidate exact odds.
- Monte Carlo is a test oracle / cross-check, not the displayed source of exact probabilities.
- Assumptions (for example, uniform outcomes) must be explicitly labelled and excluded from verified recommendations by default.

## Market policy

Prices must be timestamped and tied to a league and source. Currency conversion may be shown when source coverage and liquidity are adequate. A base price, an unfinished craft's cost, and a finished item's market value are different quantities and must not be conflated. No price is invented when a source is missing.

## Development

The first implementation milestone is a validated item/target model and data provenance layer. The next is a small, testable set of real currency transitions. The planner is expanded only as those transitions become verified.

Planned verification commands will be documented once the build toolchain and tests are committed. Until then, no test suite or live patch compatibility is claimed.

## Licence

The repository's own licence and any incorporated upstream components will be documented explicitly before distribution. Upstream AGPL-3.0 code cannot be silently relicensed as MIT or proprietary.
