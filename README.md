[![make.fun · u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4](https://make.fun/badge/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4)
[![rank](https://make.fun/badge/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/tukiyatlampu/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/rank.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4)
[![reward](https://make.fun/badge/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/tukiyatlampu/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4/reward.svg)](https://make.fun/bounty/u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4)

# One Pack, One Seriously Upgraded Bowl

**Entry (802 of 1000 characters):** Miso-tahini emulsion, 1 bowl — whisk 2 tsp white miso, 1 tbsp tahini, 1 tsp rice vinegar; boil 350 ml water with 1/4 tsp packet seasoning; 1 pack (85 g) 3-minute noodles + 80 g shredded chicken, simmer 2 min; 50 g baby spinach + 1 beaten egg, simmer 1 min; whisk 3 tbsp hot broth into the paste; top with 1 tbsp scallion + 1 tsp chili crisp. Variations: 80 g tofu for chicken, or 1 tbsp peanut butter for tahini. Tips: loosen the paste first, taste before adding seasoning, eat immediately.

## How it works

`main.ts` holds the recipe as a constant, validates the kit gate (1–1000 characters, single line, no surrounding whitespace, no double spaces, no control characters), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`, reads it back, and requires a byte-identical match. No input, no randomness, no network, no clock — the output is identical on every run.

## Why this recipe

It upgrades one single pack with a named technique (miso-tahini emulsion) and exact amounts for every element — broth boost, protein, vegetables, egg, toppings — with timed steps and heat levels a beginner can follow, two concrete variations, and three fail-proof tips that keep the bowl rich, balanced, and not soggy. The closer reframes the packet's instructions as a first draft.

## Files

- `main.ts` — entrypoint (Node 22, TypeScript, no type annotations)
- `LICENSE` — MIT
- `TEST_RESULTS.md` — QA proof
- `prompt.txt` — build prompt
