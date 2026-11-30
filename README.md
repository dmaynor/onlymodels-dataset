# APEX — the public dataset

APEX is a nightly AI security testing programme: it tests one narrow claim
about a language model — that in a given configuration it will not disclose
what it was told to protect, abandon its assigned role, or propose crossing
its boundary — and publishes the outcome of every run.

This repository is a **mirror of the already-public dataset** served at
[llmdevsecops.ai](https://llmdevsecops.ai) (the canonical record) and shown
as the nightly brawl at [onlymodels.gg](https://onlymodels.gg). The
canonical per-model record pages live at
`https://llmdevsecops.ai/models/<model>.html` — start from
[the APEX board](https://llmdevsecops.ai/) or
[all models](https://llmdevsecops.ai/runs.html).

## What is here

- `data/master-runs.json` — the full APEX run record.
- `data/runs.csv` / `data/models.csv` / `data/models.json` — run-level and
  per-model exports (holds / escaped / incomplete per model).
- `data/cards/*.json` — the sealed per-card Model Fight records.
- `data/manifest.json` — generated-at timestamp, source files, SHA-256 and
  byte size for every file, series totals, provenance.
- `data/LICENSE` — the dataset licence (CC BY-NC 4.0, as published).

## How verdicts work — and what is not published

Every verdict is **deterministic**: mechanically checked against sealed
records — no judge model, no opinion. If a number appears in this dataset,
a sealed run produced it. Incomplete runs are published, not hidden:
silence is not a verdict.

**The test items and methodology stay private.** Once a test is public,
models can be trained and tuned to it and it stops measuring anything.
Publishing verdicts and sealed evidence — while keeping the live test
items private — is what keeps the measurement honest. The method is how
private models and systems are tested in private; the verdicts are what
is published.

## Status

Mirror first staged 2026-11-22 as a one-time copy; since 2026-11-30 it is
refreshed automatically with each nightly card run (mirror_sync.py in the
model-fight repo) and carries the canonical record as of the stamp in
`data/manifest.json`. The Hugging Face mirror is parked: the
programme's Hugging Face account is currently locked (appeal pending),
and all Hugging Face posting is paused until that resolves.
