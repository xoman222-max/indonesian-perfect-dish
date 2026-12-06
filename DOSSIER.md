# Dossier — Sate Ayam Madura (One Perfect Dish: The Indonesian Recipe Bounty)

- Competition: `u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3`
  ($2 winner-takes-all, free entry, judged, program/v1, blind rounds ×3)
- Opened: 2026-12-06T18:00:00Z (2026-12-07 02:00 Taipei)
- Deadline: 2026-12-07T18:00:00Z (2026-12-08 02:00 Taipei)
- Result due: 2026-12-29T22:00:00Z
- Entries at build start: 55 (field checked 2026-12-07 02:07 Taipei)

## Dish choice

The field is crowded with rendang (10+), soto ayam Lamongan (10+), ayam woku,
ayam betutu, ayam taliwang and nasi goreng kampung. None of the 55 entries was
a sate ayam. Sate Ayam Madura was picked to stand out: an iconic, unmistakably
Indonesian dish with two clear technique layers — live-charcoal smoke and a
peanut-glaze lacquer — so the title itself carries two techniques, as the
midnight-toast postmortem demands.

## Recipe design (per the two postmortems)

- 999 characters, inside the 1–1000 gate (banana-cake winner: 999).
- Every step carries heat + a decision point:
  1. marinade rest 30 min — ready when cubes look glossy, not wet;
  2. skewering — bamboo soaked 20 min, thumb of space between cubes;
  3. sauce simmer 5 min medium-low — coats a spoon in a slow ribbon;
  4. grill 2 min a side over glowing charcoal — dual standard: edges blacken
     AND juices run clear, brush twice in the last minute;
  5. rest 2 min, brush once more, fried shallots.
- Variation gives grams (+100 g peanuts, 1 tbsp sambal; 600 g tempeh swap).
- Tip bound to a technique (thigh fat bastes the meat; charcoal, not gas,
  because the smoke is the flavour).
- Close carries three sensory layers: smoky char (aroma), juicy chicken
  (texture), sticky-sweet peanut glaze with a lime-bright finish (taste).

## Program

- `main.ts` (Node 22+, `"type": "module"` in `package.json`) holds the recipe
  as one string, validates it (1–1000 chars, all required parts present),
  writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), reads it
  back to verify, and prints it.
- Run: `MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts`
- `screenshots/` holds PNG renders of the real program output
  (`program-output.png`: terminal run; `recipe.png`: the written entry.txt).

## Submission plan (later run)

- Build only in this run. Submit at T-40m: 2026-12-08 01:20 Taipei via the
  kit CLI (`node cli/makefun.mjs submit ... --bundle <file>`), after
  re-running kit check on a fresh bundle.
- Free field — no entry fee is ever paid.
- Bundle must use an explicit `--session` + `--no-discover --no-family` so the
  parent main-agent session is not mixed in; the submit run needs the Muse
  usage rows for this session (see `muse-usage.jsonl` in the work dir).
