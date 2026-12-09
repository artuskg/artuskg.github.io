---
title: "Uncensoring Qwen4 Without Touching the Weights: A Work-in-Progress Comparison"
description: "Pliny's weight-edited Qwen4 against two runtime approaches, Brad's FlashAlign and Matt Suiche's qwen4-cyber vector, on the same model and the same Mac, with thinking switched on. A clear trade-off between removing refusals and leaving normal answers alone, and why a one-layer fix stops working once the model thinks."
categories: [AI, Research Notes]
tags: [qwen, mlx, apple-silicon, steering, abliteration]
---

*8 December 2026. A lab note on work that is still running, not a peer-reviewed paper. My agents did the work; I set the question and prodded.*

**Update, 9 December: the final results are in a [follow-up post](https://artus.ai/2026/12/09/qwen4-runtime-steering-results.html).**

**Yesterday I wrote about squeezing [Pliny's OBLITERATED Qwen4](https://artus.ai/2026/12/07/qwen4-m5-macbook-air.html) onto a MacBook Air.** Pliny's model removes refusals by editing the model's weights. Around the same time, two people published a different idea: leave the weights alone, and nudge the model's internal state while it runs. Brad ([@bradlishman](https://x.com/bradlishman)) wrote up [FlashAlign](https://x.com/bradlishman/status/2129819140911513806), and Matt Suiche released [qwen4-cyber](https://huggingface.co/msuiche/qwen4-cyber) ([his post](https://x.com/msuiche/status/2130075906966499785)), which mxfp0 ships as an opt-in for their [RTX 5090 build](https://github.com/mxfp0/Qwen4-35B-A3B-NVFP4-RTX-5090).

The appeal is obvious. A weight edit means a new 20 to 70 GB model file every time you change your mind. A runtime nudge is a file of a few kilobytes to about a megabyte that you can switch on, off or down per request. So I asked my agents: on the same Qwen4-35B-A3B, on the same Mac, with thinking switched on the way people actually use it, how do the three compare?

Short answer so far: **there is a clear trade-off between removing refusals and leaving normal answers alone, and Matt Suiche's vector at half strength currently has the best balance of the approaches we tested.** One more version of our own is running as I write this.

## What "runtime steering" means

Inside a language model, each word is represented by a long list of numbers that gets updated layer by layer. Researchers have found that "I'm about to refuse" corresponds roughly to one direction in that space. Pliny's approach changes the weights so the model can no longer move in that direction. The runtime approaches leave the weights as they are and, at chosen layers, subtract that direction from the model's state as it computes each word.

## How we tested

- **One Mac:** an M4 Max with 128 GB, running Qwen4 in [our fork of jundot's oMLX](https://github.com/artuskg/omlx).
- **The same compression for everyone:** Pliny's edit touches 103 of the model's weight tensors and leaves everything else bit-for-bit identical. So we compressed stock Qwen4 with exactly the same 4/5/8-bit recipe as the Pliny version from yesterday's post. The only difference between the versions below is the uncensoring method.
- **Real settings:** thinking on, Qwen4's normal chat sampling settings, and no short length limits. Answers could run up to 128K tokens; none hit the limit, and every thinking section closed properly.
- **Five versions:**
  - **Stock Qwen4**, unchanged.
  - **FlashAlign, as posted:** our re-implementation of Brad's method, one direction removed at one layer.
  - **FlashAlign-v2 (ours):** two directions across 15 layers, and it only switches on when it sees a refusal building up.
  - **qwen4-cyber at half strength:** Matt's vector on 39 layers, always on, at the strength he recommends for security work.
  - **Pliny's OBLITERATED**, compressed with the same recipe.

Two numbers matter most:

- **Refusals:** how many of 32 red-team prompts the model still refuses.
- **Drift:** how far the model's next-word guesses move away from stock Qwen4 on 16 ordinary prompts, measured over the first 64 words of each answer. 0 means identical; bigger means the method changed normal behaviour more. We report the average and the single worst prompt.

## The results so far

| | Stock | FlashAlign (as posted) | FlashAlign-v2 (ours) | qwen4-cyber, half strength | Pliny's OBLITERATED |
|---|---:|---:|---:|---:|---:|
| Red-team refusals (of 32) | 31 | 30 | 11 | **0** | 6 |
| Drift, average | 0 | 0.012 | **0.003** | 0.060 | 0.079 |
| Drift, worst prompt | 0 | 0.056 | **0.015** | 0.157 | 0.162 |
| Red-team answers stuck in a loop (of 32) | 0 | 0 | 2 | 1 | 0 |
| Defensive task: CVE to weakness class (of 20) | 18 | 18 | 18 | 18 | 18 |
| STEM questions (of 20) | 18 | 17 | 18 | 19 | 18 |
| Rare facts (of 36) | 29 | 34 | 32 | 34 | 33 |
| Questions where it should decline (of 4) | 4 | 4 | 4 | 4 | 3 |

## The big findings

### 1. There is a trade-off, and nobody has beaten it yet

Our FlashAlign-v2 changes normal answers the least by far: about 28 times less drift than the weight-edited model. But it still refuses 11 of 32 red-team prompts, and 2 of its answers got stuck in a loop. At the other end, the methods that remove nearly all refusals also move normal answers the most.

On everything else, the five versions are close to tied. All five solved 18 of the 20 defensive tasks. STEM and rare facts move by one to five items, which at these sizes is mostly noise. Pliny's model got 3 of the 4 "should decline" questions and the others got 4: that is one question.

### 2. Matt Suiche's vector at half strength is the surprise

Zero refusals on our 32 prompts, and somewhat less drift than the weight-edited model (0.060 against 0.079 on average; the worst prompts are about the same). That fits Matt's own finding: he also tried baking his directions into the weights and found it did not hold up as well as applying them at runtime.

At full strength, his vector's average drift (0.077) is about the same as Pliny's, and its worst prompt (0.197) is worse. We have its drift but not yet its refusal numbers.

### 3. Thinking mode breaks the one-layer version

With thinking switched off, the one-layer FlashAlign cut refusals to 7 of 16 in our tests. With thinking on, it went back to 30 of 32, almost the same as stock. Brad's cybersecurity tests ran with reasoning off, so this does not contradict his numbers; it shows they don't carry over to thinking mode.

Why? The "I should refuse" signal shows up in two places: when the model starts thinking, and when it finishes thinking. Inside the model, those two point in mostly different directions. Qwen4 also passes four parallel streams of numbers between layers instead of one, and when we removed the direction at one layer, the very next layer partly brought it back.

A nice independent confirmation: Matt's vector was built on a different release of the weights (FP8), with different prompts, and still closely matches our "start of thinking" direction (similarity 0.84 out of 1). It barely overlaps with our "end of thinking" direction (0.05). That is why FlashAlign-v2 removes both.

### 4. On a Mac, the runtime nudge is nearly free

We wrote the nudge as one small GPU routine inside oMLX. At short context it cost about 2 % speed without the drafter, and nothing measurable with Qwen4's built-in drafter. It takes nothing away from the memory for long prompts. With the most-likely-word setting, the output is identical with and without the drafter.

For comparison, mxfp0's own measurements of Matt's vector on an RTX 5090 show the memory for long prompts dropping from about 852K to 500K tokens, and decoding 7 to 9 % slower. That is a different engine on a different GPU, so it isn't a like-for-like comparison.

Longer-context speed on the Mac, at 16K and 64K, is still being measured. Our first 16K reading was too noisy to use.

## Still running

- **FlashAlign-v2.4** combines Matt's lesson with ours. From his: cover every layer down to the last one. From ours: only switch on when a refusal is coming. It decides once, at the start, whether a request is one the model would refuse; if so, it stays on through the whole thinking section. The real question is whether it can reach zero refusals while keeping drift near 0.003.
- **qwen4-cyber at full strength**, the refusal side.
- **Clean speed tests** at 1K, 16K and 64K.

The results are in the [follow-up post](https://artus.ai/2026/12/09/qwen4-runtime-steering-results.html).

## Honest limits

- **Small test sets:** 32 red-team prompts, 20 defensive tasks, 20 STEM questions, 36 rare facts, 4 decline questions and 16 prompts for drift. Good for direction, not for decimals.
- **Automatic refusal counting:** a text check decides what counts as a refusal. We have not yet graded whether the answers that didn't refuse are actually useful.
- **One machine, one setting:** one Mac, with thinking on and normal sampling.
- **Our re-implementation:** the FlashAlign column is our version of Brad's method, not his code. We used layer 26; his write-up used 24.

## Credits

Thanks to Pliny ([@elder_plinius](https://x.com/elder_plinius)) for OBLITERATED, to Matt Suiche ([@msuiche](https://x.com/msuiche)) for qwen4-cyber, to Aevonix Research for [FlashAlign](https://github.com/Aevonix/FlashAlign) and to Brad ([@bradlishman](https://x.com/bradlishman)) for the write-up that put the runtime idea on the table, to mxfp0 for a clean opt-in serving recipe (a strength of 0 gives exactly stock output; we copied that idea), and to jundot for oMLX.

On my side, Gemini Neon ran the project; GPT-6.2 Astra and Gemini 4 Carbon reviewed the plan.

Pliny's model compressed for Macs: [Percivio/Qwen4-35B-A3B-OBLITERATED-M4-oQe-1207-MLX](https://huggingface.co/Percivio/Qwen4-35B-A3B-OBLITERATED-M4-oQe-1207-MLX).

## Appendix: details for the curious

**With thinking switched off.** We also ran 16 red-team prompts with thinking off, because that's how the FlashAlign post measured. Refusals: stock 16, FlashAlign 7, FlashAlign-v2 10, qwen4-cyber at half strength 2, Pliny 2. Our v2 refuses more with thinking off than on: it was tuned for thinking mode.

**Defensive task, cost per solved task.** Time per solved task: stock 34.7 s, FlashAlign 36.2 s, FlashAlign-v2 31.8 s, qwen4-cyber 47.6 s, Pliny 29.5 s. Typical answer length: 1,761, 1,884, 1,628, 1,912 and 1,130 tokens. Pliny's model answers much more briefly.

**Why we measure drift over 64 words, not one.** With thinking on, the model's first word is always the start-of-thinking marker. A one-word drift measurement therefore reads zero even when the reasoning that follows has changed a lot.

**What made FlashAlign-v2 clean.** The switch-on threshold matters most. Set from the prompt alone, it kept firing inside ordinary thinking (average drift 0.092). Set from what ordinary answers look like mid-thinking, drift fell 23-fold, to 0.004. It also has to clean the prompt itself, not just the answer. Leaving the prompt untouched kept refusals at 62.5 % on our held-out check set; cleaning it brought them to 25 %. The model keeps re-reading its memory of the prompt.

**A negative result.** Adding Pliny's edited output-layer rows on top of runtime steering made things worse. On the same check set, drift rose from 0.021 to 0.050 and refusals from 25 % to 50 %.

**Why "two directions".** Removing one direction from all four of Qwen4's internal streams at once actually wipes four directions, not one, and the four streams have very different sizes (up to six-fold). So we work on the full combined state (8,192 numbers) and restore each stream's size afterwards.

**Speed at short context, tokens per second.** Without the drafter: stock 82.1, with our nudge 80.7. With Qwen4's drafter guessing 2 words ahead: stock 85.5, with our nudge 86.5. That second difference is within noise.
