# Toskar model data

Public, versioned aggregate snapshots of [Toskar](https://github.com/yeixio/toskar-core)'s community model ratings. They answer:

> **How well does this model work for people with hardware like mine?**

This repository holds **aggregates only**: averages and counts per model configuration and hardware cohort. It has no per-person records. Live ratings go to the ratings service ([yeixio/toskar-ratings](https://github.com/yeixio/toskar-ratings)), and a daily job publishes what it may share here. Toskar uses these files as a cache when the service can't be reached, and anyone may use them: they are dedicated to the public domain ([CC0](LICENSE)).

## Layout

| Path | |
| --- | --- |
| `schema/ratings-v1.schema.json` | The format, version 1 |
| `ratings/summary.json` | The latest snapshot: every configuration |
| `models/<model>/<quantization>-<runtime>-<backend>-<format>.json` | One configuration, such as `models/qwen2.5-coder-7b-instruct/q4_k_m-llamacpp-metal-gguf.json` |
| `hardware/cohorts.json` | How hardware is grouped |
| `snapshots/<date>.json` | Each day's snapshot, as published |
| `schema/benchmarks-v1.schema.json` | The format of people's measured speeds, version 1 |
| `benchmarks/summary.json` | The latest speeds people measured and shared, per configuration and hardware (from the first day anyone's can be published) |
| `benchmarks/snapshots/<date>.json` | Each day's speeds, as published |
| `quality/results.json` | Toskar's measured quality results, per model, computer, and date |
| `quality/models.json` | The models quality runs work through, each one exact file |
| `store/store.json` | The model store's listings and known makers' new releases, refreshed daily |

## What a configuration says

```json
{
  "model": "qwen2.5-coder-7b-instruct",
  "format": "gguf", "quantization": "Q4_K_M", "runtime": "llamacpp", "backend": "metal",
  "cohorts": [
    {"tier": "family", "cohort": "apple:m4-max", "ratings": 18, "average": 4.67, "weighted_score": 4.51, "confidence": "community",
     "tags": {"fast": 12, "great_for_coding": 9}, "median_tokens_per_second": 18.2, "successful_start_rate": 0.96},
    {"tier": "global", "ratings": 126, "average": 4.4, "weighted_score": 4.38, "confidence": "community"}
  ],
  "languages": [
    {"language": "es", "ratings": 14, "average": 3.9, "weighted_score": 3.86, "confidence": "community"}
  ]
}
```

| Field | Meaning |
| --- | --- |
| `tier` / `cohort` | Hardware similarity. `family` is an accelerator model, such as `apple:m4-max`. `class` is an accelerator class and memory band, such as `nvidia:rtx-40:16-32`. `backend` is a runtime backend and memory band, such as `metal:32-64`. `global` is everyone. |
| `average` | The plain mean of the stars |
| `weighted_score` | `(weight × prior + sum of stars) / (weight + ratings)`, so few ratings lean toward the prior; rank by this |
| `confidence` | `limited` (1–2 ratings), `early` (3–9), `community` (10+) |
| `tags` | How many ratings gave each reason |
| `languages` | Ratings by the language the model was used in, such as `es`, for the configuration as a whole, from people who chose to say |
| `median_*`, `*_rate` | From ratings whose authors chose to share runtime observations (`observed` of them) |

## Speeds people measured

`benchmarks/summary.json` answers "how fast does this model run on hardware like mine?", from benchmarks people ran in Toskar and chose to share. Hardware is grouped as for ratings.

```json
{"tier": "family", "cohort": "amd:rx-7900-xtx", "people": 6, "confidence": "early",
 "prompt_band": "0-8k", "speculation": "none", "offload": "all",
 "median_tokens_per_second": 62.5, "low_tokens_per_second": 61.3, "high_tokens_per_second": 63.8}
```

| Field | Meaning |
| --- | --- |
| `people` | How many people measured it. Each counts once, with the median of what they sent. |
| `prompt_band` | How many tokens the model read before it answered |
| `speculation` | How it guessed ahead: `none`, `draft` (a small second model), `mtp` (its own prediction head), or `chat` (words already in the chat) |
| `offload` | How much of the model was on the graphics card: `all`, `some`, or `none` |
| `median_tokens_per_second` | What answers were written at |
| `low_*`, `high_*` | A quarter were slower, and a quarter faster, than these; only with 5 people or more |

Compare speeds only when `prompt_band`, `speculation`, and `offload` are the same. People measured these on their own computers, so they aren't a controlled test. Speeds far from others' on the same class of hardware are left out.

## Quality results

`quality/results.json` holds what Toskar's own test runs measured, per model, computer, and date: how many cases passed in each suite, and how long a question took. It's `schema/quality-v1.schema.json`. Each row says the version of the method that measured it (`method_version`), since scores are only comparable within one version, and `submitted` marks a run someone sent us. `areas` says how many of the quality and reasoning cases passed by what they ask for, such as looking things up or math; older rows have none. It makes no ranking and draws no conclusions. Each row says where its run can be read, and scores from different computers or dates aren't the same test. The weekly quality run adds to it, and later people's own runs will too.

[How they're measured](https://github.com/yeixio/toskar-core/blob/main/docs/quality.md), with what we know is weak, and how to suggest changes.

## Privacy

A cohort appears only with at least `min_ratings` (3) ratings, or `min_people` (3) people for speeds, and exact-hardware cohorts, which are a machine's precise model and memory band, are never published. A language appears with the same minimum and is never split by hardware. The publish script refuses a snapshot that breaks either rule, or that doesn't match the schema. Ratings carry no names, addresses, prompts, responses, or files. See the [service's privacy notes](https://github.com/yeixio/toskar-ratings#privacy).

## Updating

`.github/workflows/snapshot.yml` runs daily. It fetches `<RATINGS_URL>/v1/aggregates` and `/v1/benchmarks`, validates and lays it out with `scripts/publish.py`, and commits any change to `main`. The organization's ruleset requires a pull request for `main`, which deploy keys may bypass, so the push uses a deploy key with write access, stored as the secret `SNAPSHOT_DEPLOY_KEY`. The `RATINGS_URL` repository variable turns it on; until it is set the job does nothing.

## Support Toskar

Toskar's model data is free for anyone to use. If it's useful to you, you can [donate to Toskar](https://yeix.io/donate/toskar), once or monthly, by card. Donations pay for its development. Nothing is held back for donors.

[![Donate to Toskar](https://img.shields.io/badge/Donate-Support_Toskar-ff6a55?style=for-the-badge&logo=stripe&logoColor=white)](https://yeix.io/donate/toskar)

## Contributing

The data here is published by a job, so don't edit the files under `ratings/`, `models/`, `snapshots/`, `benchmarks/`, or `hardware/` by hand. Changes to `scripts/publish.py`, its tests, the schema, and the docs are welcome. Run `python3 -m unittest discover -s scripts -p 'test_*.py'` before opening a pull request. To add ratings, rate models in Toskar.

This repository is part of the [Toskar](https://github.com/yeixio/toskar-core) project, and its [Code of Conduct](https://github.com/yeixio/toskar-core/blob/main/CODE_OF_CONDUCT.md) and [governance](https://github.com/yeixio/toskar-core/blob/main/GOVERNANCE.md) apply. Look for issues labeled [good first issue](https://github.com/yeixio/toskar-model-data/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

## Model store

`store/store.json` is what Toskar's model store reads for **New** and in place of a Hugging Face listing that doesn't answer ([toskar-core#1529](https://github.com/yeixio/toskar-core/issues/1529)): Hugging Face's trending, most-liked and code GGUF listings, and the new GGUF releases of known model makers and quantizers (Qwen, Google, Meta, Mistral, ggml-org, bartowski, unsloth and others) from the last 45 days, most noticed first. Each entry is a model as Toskar's store shows it: its file, size, license and tags. Toskar leaves out what doesn't fit the computer it runs on.

`.github/workflows/store.yml` runs daily. It runs toskar-core's `cmd/storegen` and commits any change, with the same deploy key as the ratings snapshot. A run that reads too little keeps the last file.
