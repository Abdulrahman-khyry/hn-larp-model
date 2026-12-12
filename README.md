# HN LARP Model

**A small language model that learned to sound like a Hacker News thread —
and what that teaches about style, data, and evaluation.**

"LARPing" is forum slang for role-playing a persona. This project fine-tunes
a compact open model (Qwen2.5 family, LoRA) so it can generate posts and
comment threads in the distinctive voice of a tech-forum discussion:
the Show HN pitch, the skeptical first comment, the "actually" correction,
the thread that argues with itself.

It is a **style-modeling research project**, not a spam tool. Nothing here
posts anywhere, impersonates real users, or automates any platform.

## Experiment log (honest version)

| Version | Training | Result |
|---|---|---|
| v1 | 736 steps, ~42 min | Loss 3.51 → ~3.12; first smoke test produced a plausible Show HN-style post |
| v2 | 1,474 steps, 2 epochs | Final loss ~3.03; measurably more coherent threads than v1 |
| v3 | Corpus rebuilt and byte-verified (55.8 MB) | Training pending GPU availability |

Full write-up: [`docs/EXPERIMENTS.md`](docs/EXPERIMENTS.md)

## Notebooks (synthetic, runnable anywhere)

| Notebook | What it does |
|---|---|
| [01 — Tiny Language Model From Scratch](notebooks/01_tiny_language_model_from_scratch.ipynb) | Neural next-token model in pure NumPy on a synthetic grammar — the mechanics under everything |
| [02 — LoRA Fine-Tuning Recipe](notebooks/02_lora_finetune_open_model.ipynb) | The exact LoRA recipe shape used in the project, on a synthetic instruction set and an Apache-2.0 base model |

Open in Colab:

```text
https://colab.research.google.com/github/Abdulrahman-khyry/hn-larp-model/blob/main/notebooks/02_lora_finetune_open_model.ipynb
```

## What is NOT in this repo (on purpose)

- ❌ No forum corpus — third-party text is not redistributed here
- ❌ No trained adapters or weights (they stay private)
- ❌ No scraping tooling, no posting automation, no impersonation of real people
- ❌ No generated output presented as real discussion

The notebooks run on **synthetic data authored in-notebook**, so the method
is reproducible without touching anyone's writing. See
[`docs/LEGAL_AND_DATA.md`](docs/LEGAL_AND_DATA.md).

## Disclaimer

Independent research project. Not affiliated with, endorsed by, or connected
to Hacker News or Y Combinator. "HN" refers to the discussion style being
studied, in the nominative sense only.

## Status

Research in progress: v2 is the current best adapter (private), v3 corpus is
ready and verified, training waits on GPU time.
