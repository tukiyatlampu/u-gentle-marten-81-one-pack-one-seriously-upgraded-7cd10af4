# TEST_RESULTS — u-gentle-marten-81-one-pack-one-seriously-upgraded-7cd10af4

## 1. Entry
- Text: "Miso-tahini emulsion, 1 bowl: Whisk 2 tsp white miso, 1 tbsp tahini and 1 tsp rice vinegar in a serving bowl. In a pan on high, boil 350ml water with 1/4 tsp packet seasoning. Add 1 pack (85g) 3-minute instant noodles and 80g shredded cooked chicken; lower to medium-low and simmer 2 min. Add 50g baby spinach; stream in 1 large beaten egg and simmer 1 min, until set. Turn off heat. Whisk 3 tbsp hot broth into the miso paste, then add the pan's contents. Top with 1 tbsp sliced scallion and 1 tsp chili crisp. Variations: replace chicken with 80g cubed firm tofu, or tahini with 1 tbsp smooth peanut butter. Tips: loosen the paste first for creaminess; taste before adding more seasoning to keep salt balanced; eat immediately to keep noodles springy. The packet's instructions are now a first draft."
- Length: 802 characters (gate: 1–1000), single line, UTF-8, no surrounding whitespace.
- Recipe devices: named technique (miso-tahini emulsion), yield 1 bowl, exact amounts for broth boost / protein / vegetables / egg / toppings, timed steps with heat levels, 2 variations, 3 fail-proof tips, 2 toppings (scallion, chili crisp).

## 2. Judge critique (SolAPI gpt-6.1-sol, harsh critic)
- Draft (baker's percentages + thermometer targets at every step): **69/100**. Fix applied per the judge: percentages and °C targets obstructed beginners (and weighing seasoning "at 20C" did nothing); the recipe now uses kitchen measures (tsp/tbsp/ml/g), heat levels and timed steps, keeping the technique name, yield, 2 variations and 3 tips.
- Final text: the judge's replacement with the technique name + yield prepended. Honest note: the replacement was NOT re-scored in a third pass, so no score ≥95 is claimed for the shipped text — it is the judge's own fix for the stated weakness.

## 3. Local QA (zero-fail)
- `node --check main.ts`: OK (Node v24.22.1, no type annotations).
- Run 1 (`MAKEFUN_OUTPUT_DIR=/tmp/out1`): exit 0, output identical to the text above.
- Run 2 (`MAKEFUN_OUTPUT_DIR=/tmp/out2`): exit 0, output identical.
- `cmp` of both `entry.txt` outputs: byte-identical.
- Gate validation inside main.ts: length, single line, no double spaces, no control characters, read-back byte-identical — all enforced at runtime; any violation throws.

## 4. Package checklist
- main.ts at root, Node 22 TypeScript, no type annotations.
- README.md starts with the 3 live make.fun badges (badge, rank, reward).
- LICENSE: MIT (full text, OSI-approved).
- .makefun/owner.json: exactly 58 bytes, wallet G9dDsodYieJBpsE5wBZS2drwBBRrRCF6ait6z7fhdod.
- No entry.txt shipped in the package (written at grade time only).
- No secrets in the package.
