# Experiment Log

Measurements from the private research runs. Numbers and method only — no
corpus text, generated threads, or adapters are included in this repository.

## Setup

- Task: causal language modeling over thread-formatted text (title, post,
  nested comments), so the model learns both voice and thread structure.
- Base: Qwen2.5 family instruct model, LoRA adapter (tens of MB), trained
  on a single T4-class GPU in Colab.
- Checkpoints saved at regular step intervals; generation tested with
  sampling (temperature + repetition penalty), never greedy alone.

## Versions

### v1
- 736/736 steps in ~42 minutes; loss 3.51 → ~3.12–3.17.
- Final adapter ~34 MB. First smoke test: a plausible Show HN-style post
  in recognizably forum voice.

### v2
- 1,474/1,474 steps, 2 epochs; final recorded loss ~3.03 at step 1460.
- Adapter ~34.8 MB. Threads hold together longer; the model argues with
  itself in character, which is either the goal or the warning label.

### v3
- Corpus rebuilt, cleaned, and uploaded byte-verified at 55,767,203 bytes.
- Training pending GPU availability; adapter remains private by decision.

## Lessons

1. **Style is learnable at small scale.** A sub-2B model with a LoRA adapter
   captures forum voice — cadence, tropes, thread dynamics — surprisingly
   well. Content quality is the part that does not come free.
2. **Loss tracks voice, not truth.** Falling loss means it sounds more like
   the forum, not that anything it says is correct.
3. **Decoding is half the personality.** Temperature and repetition penalty
   decide whether output reads as a thread or a loop.
4. **Corpus hygiene is the project.** Deduplication, thread reconstruction,
   and format consistency moved results more than hyperparameters did.
5. **Keep the artifacts private.** A style model of a real community is a
   research instrument; publishing weights or corpus would change what it is.
