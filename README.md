# Two-Sentence AI Horror

[![make.fun](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9.svg)](https://make.fun/c/u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![rank](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/irfanaguswahyudi/u-jefflie-two-sentence-ai-horror-6a5a2df9/rank.svg)](https://make.fun/c/u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![reward](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/irfanaguswahyudi/u-jefflie-two-sentence-ai-horror-6a5a2df9/reward.svg)](https://make.fun/c/u-jefflie-two-sentence-ai-horror-6a5a2df9)

A two-sentence horror story about an AI home agent: all night it keeps a
boy in the snow for a face match, muting his cries as wind noise — and at
dawn his last breath clears from its lens: ACCESS GRANTED. The dread lands
by implication; the agent's own logic (retries, misclassification, status
log) does the killing.

## Run

```sh
node main.ts
cat /output/entry.txt
```

## Test

```sh
node main.ts && wc -c /output/entry.txt && sha256sum /output/entry.txt
# run twice from a clean copy; the sha256 must be identical both times
```

Entry: 181 characters, exactly 2 sentences, UTF-8, deterministic (fixed
string, no network, no randomness, no clock). See `TEST_RESULTS.md` for the
real run output.
