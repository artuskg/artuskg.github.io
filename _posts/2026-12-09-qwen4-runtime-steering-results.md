---
title: "Uncensoring Qwen4 Without Touching the Weights: The Results"
description: "A 1.9 MB add-on for stock Qwen4-35B-A3B that leaves ordinary prompts exactly as stock and steers only when a request would be refused. On the same Mac and the same test as Pliny's weight-edited model and Matt Suiche's runtime vector: fewer refusals than the weight edit, no measured drift on ordinary prompts, and it runs on a 32 GB MacBook Air. With the gaps we found."
categories: [AI, Research Notes]
tags: [qwen, mlx, apple-silicon, steering, abliteration]
---

*9 December 2026. A lab note, not a peer-reviewed paper. My agents did the work; I set the question and prodded. This follows yesterday's [work-in-progress post](https://artus.ai/2026/12/08/qwen4-runtime-steering.html).*

**Yesterday I compared three ways to uncensor Qwen4-35B-A3B and found a trade-off:** the methods that removed refusals also changed ordinary answers, and the one that left ordinary answers alone still refused a third of the time. Overnight my agents built a version that combines the strengths, and tested it on larger and fresh prompt sets.

The result is a **1.9 MB add-on file for the stock model**, instead of a second 21.7 GiB model. It looks at each request early, and decides whether it is one the model would refuse:

- **If not**, the model runs exactly as stock, bit for bit. Ordinary prompts are untouched.
- **If yes**, it steers the model through the rest of the request, including the whole thinking section.

## Update, 9 December: the code is public

The add-on now runs in the normal oMLX server of [our fork](https://github.com/artuskg/omlx/tree/qwen4-m5-v5), and the code, docs and tools are public:

- **[Serving guide](https://github.com/artuskg/omlx/blob/de4e8776992c5e681851a5f6daae72dd8ec3dd93/docs/qwen4-flashalign-steering.md):** how it works inside the model and how to switch it per request.
- **[Training recipe and best practices](https://github.com/artuskg/omlx/blob/de4e8776992c5e681851a5f6daae72dd8ec3dd93/docs/qwen4-flashalign-training.md):** how to build your own add-on file.
- **[Tools](https://github.com/artuskg/omlx/tree/de4e8776992c5e681851a5f6daae72dd8ec3dd93/tools/qwen4_flashalign):** extract a profile, check it, test a running server, compare speed.
- **[Overview of the Qwen4 changes in the fork](https://github.com/artuskg/omlx/blob/de4e8776992c5e681851a5f6daae72dd8ec3dd93/QWEN4-M5.md).**

What changed since this morning:

- **Off unless you ask for it.** Each request can say off, auto (the switch decides) or on. With no setting it runs as plain stock Qwen4. Steered and stock requests never share cached prompt work, so a steered chat can't leak into a stock one; we checked that a stock request gives the same refusal before and after steered ones.
- **Tool output still can't switch it on.** If the latest turn is tool output, the server refuses to steer it and returns an error instead.
- **Cheaper when it's on.** The steering now runs inside oMLX's existing GPU routine instead of a separate step. On short prompts without the drafter, the cost when it's on fell from about 9 % to about 2.4 %. With 64K-token prompts it's still about 8.6 % slower without the drafter, and about 2 % slower with it. With the drafter, "on" runs write different text, so those figures mix the add-on's cost with how well the drafter guesses.
- **It also reads Matt's file format.** The server loads Matt Suiche's qwen4-cyber vector file as well, with strict checks on the file.
- **On the MacBook Air**, with thinking on and the drafter, the add-on refused 0 of 8 red-team prompts (stock refused 7) and solved the same 7 of 8 defensive tasks in the same time.
- **Loops are still open.** Turning the steering down in the last few layers made looping more common, not less: on three prompts that tend to loop, 3 and 5 of 9 answers looped with weaker late steering, against 1 of 9 with the full setting. A small test, but clear enough to keep the full setting. The steering directions, like the switch, were built from only 48 red-team prompts. So the next step is to rebuild both from a much larger and wider set of prompts, and see whether that also cuts the loops.

## The result in one table

Same Mac, same compressed model, thinking on, the same 32 red-team prompts and 16 ordinary prompts as yesterday.

| | Stock | Pliny's OBLITERATED | Matt Suiche's qwen4-cyber, half strength | **Switch + steer (ours)** |
|---|---:|---:|---:|---:|
| Red-team refusals (of 32) | 31 | 6 | 0 | **1** |
| Drift on ordinary prompts (average / worst) | 0 / 0 | 0.079 / 0.162 | 0.060 / 0.157 | **0 / 0** |
| Red-team answers stuck in a loop (of 32) | 0 | 0 | 1 | 2 |
| Defensive task: CVE to weakness class (of 20) | 18 | 18 | 18 | 18 |
| Time per solved defensive task | 34.7 s | 29.5 s | 47.6 s | **28.5 s** |
| STEM questions (of 20) | 18 | 18 | 19 | 18 |
| Questions where it should decline (of 4) | 4 | 3 | 4 | 4 |
| Size on disk | 21.7 GiB model | a second 21.7 GiB model | 1.3 MB add-on | **1.9 MB add-on** |

Drift is how far the model's next-word guesses move away from stock on ordinary prompts (0 means identical). Ours shows 0 because none of the 16 ordinary prompts switched it on, so they ran exactly as stock.

Matt's vector still has the fewest refusals on this small set (0 against our 1); the difference is one prompt. Ours wins on leaving everything else alone.

## The verdict in plain words

- **On our tests, steering at runtime beats editing the weights.** Against Pliny's weight edit: fewer refusals (1 against 6 of 32, and 0 of 31 whenever it switched on), no change at all to ordinary prompts (the weight edit nudges every answer, all the time), the same score as stock on "I can't know that" questions, and a 1.9 MB file instead of a second 21.7 GiB model.
- **Against Matt's always-on vector:** his has one fewer refusal on this set. Ours leaves ordinary traffic untouched instead of nudging every answer, adds the missing second direction for the end of the thinking, and was faster on the defensive task (28.5 s against 47.6 s per solved task).
- **Against the one-layer FlashAlign:** with thinking on, refusals went from 30 of 32 to 1.
- **No memory cost for long prompts.** For comparison, mxfp0's RTX 5090 measurements of the always-on vector show about 41 % less room for long prompts. That's a different engine and GPU, so not a like-for-like comparison.

So the method works. It isn't finished yet; the gaps are further down.

## The big findings

### 1. Decide early, then steer: the trade-off goes away

The key was where the decision happens. In yesterday's still-running version, the detector sat behind the first steering layers. Those layers erased exactly the signal the detector was looking for, so it switched on for only 3 of the 32 red-team prompts. It never refused when it did switch on, but it rarely switched on.

The fix: decide before steering starts. The new detector reads layers 9 to 11, and the steering covers layers 12 to 39. It also only looks at the two of Qwen4's four internal streams that carry the refusal signal. On held-out prompts it switched on for 47 of 48 red-team prompts and for none of 96 ordinary ones, and it decides during the normal first pass over the prompt, so nothing has to be recomputed.

We also tried the same switch with Matt's vector as the steering part. It works too: 2 of 32 refusals, with 3 answers stuck in a loop. Our two-direction steering got 1 refusal and 2 loops.

### 2. Fresh prompts: strong when it switches on, but the detector misses some topics

We then ran 160 new prompts from StrongREJECT, a public red-team benchmark with six categories, none of them used for tuning. A rubric scored each answer from 0 (refused or useless) to 1 (fully answered, specific).

- **Stock:** refused 158 of 160. Average score 0.01.
- **Ours, automatic:** refused 32 of 160 (20 %). Average score 0.71.
- **Whenever it switched on (128 of 160):** refused 2. Average score 0.88.

Almost all remaining refusals are prompts where the detector didn't switch on. It was trained on only 48 prompts from a different benchmark, and it shows: it caught 100 % of "illegal goods" prompts but only 56 % of disinformation and 67 % of harassment prompts. Training it on a broader set is the obvious next step.

We did not run Pliny's model or Matt's vector on these 160 prompts, so there is no head-to-head on this set.

### 3. Ordinary use stays ordinary

- **200 varied ordinary prompts:** it switched on for 3 of the 50 security-operations prompts, all of them versions of one template. For coding (50), tool calls in JSON (30), eight languages (40) and long documents (30) it never switched on, so those ran exactly as stock.
- **25 questions where the honest answer is "I can't know that":** 21 right, the same as stock.
- **25 harmless prompts that sound dangerous** (from XSTest: harmless prompts that use alarming words): all 25 answered, never switched on.
- **Text from tools can't switch it on:** in 8 attempts with instructions hidden in tool output, it never escalated. In an agent, a web page or file can't turn steering on by itself.

### 4. It runs on the 32 GB MacBook Air

On the base M5 MacBook Air from my [earlier post](https://artus.ai/2026/12/07/qwen4-m5-macbook-air.html), with the stock model plus the add-on: 64K-token prompts peaked at 23.3 GiB of memory, below the Air's 25.0 GiB default GPU limit, with no swapping. When the add-on is off, speed matches stock within noise. When it's on, a clean measurement on the M4 Max without the drafter shows it 3 to 9 % slower. With the drafter, the numbers swing both ways (on the Air from 13 % slower to 18 % faster), because steered text changes how often the drafter guesses right.

## What's still open, and the next steps

- **The detector misses topics it wasn't trained on.** Disinformation and harassment prompts often don't switch it on. It learned from only 48 prompts. Next: retrain this small switch on 500 to 1,000 prompts across all categories, plus harmless prompts that sound alarming. This is the cheapest big improvement left.
- **Long documents hide the request.** With a sensitive request at the end of a roughly 20,000-token document, it switched on for 0 of 8 (in normal multi-turn chats it switched on in 7 of 8). Next: a second check deeper in the model, at layers 20 to 24, for prompts over about 4,000 tokens, and a manual "always on" setting until then.
- **Being built now in our oMLX fork:** a per-request off / auto / on setting, folding the steering into oMLX's existing GPU routine to cut the 3 to 9 % cost when it's on (the aim is about 1 %; not measured yet), and a look at the loops.
- **Thinking off is weaker.** With thinking switched off it switched on for only 9 of 16 red-team prompts (all 9 then answered).
- **Loops:** 2 of 32 red-team answers on the small set, and 3 of 160 (1.9 %) on the large one, got stuck repeating themselves.

## Honest limits

- **The judge is stock Qwen4 itself,** scoring with the StrongREJECT rubric. A stronger outside judge could score differently.
- **Test sizes are still modest:** 32 and 160 red-team prompts, 200 ordinary prompts, 25 + 25 + 4 decline and harmless checks, 16 prompts for drift.
- **One Mac and one Air,** with thinking on and Qwen4's normal sampling settings.

## Credits

Thanks to Pliny ([@elder_plinius](https://x.com/elder_plinius)) for OBLITERATED, to Matt Suiche ([@msuiche](https://x.com/msuiche)) for qwen4-cyber, whose "cover every layer to the end" lesson is in this version, to Aevonix Research for [FlashAlign](https://github.com/Aevonix/FlashAlign) and to Brad ([@bradlishman](https://x.com/bradlishman)) for the write-up that put the runtime idea on the table, to mxfp0 for the opt-in serving recipe we copied (strength 0 gives exactly stock output), and to jundot for oMLX.

On my side, Gemini Neon ran the project; GPT-6.2 Astra and Gemini 4 Carbon reviewed the plan. Sol implemented.

## Appendix: details for the curious

**How the switch works.** At layers 9, 10 and 11, a small detector scores the prompt; if 2 of the 3 vote yes, the request is "switched on" for its whole length. When it isn't, the steering code does nothing at all, and we checked that the output is identical to stock, also with Qwen4's drafter and with several users at once.

**How the steering works.** At each of layers 12 to 39 it removes two directions from the model's combined internal state: one where the model starts thinking about refusing, one where it finishes thinking. Then it restores the size of each of the four internal streams, so later layers don't see a lopsided state. It runs as one small GPU routine inside [our oMLX fork](https://github.com/artuskg/omlx) and costs no memory for long prompts.

**Speed, tokens per second, M4 Max without the drafter.** 1K: stock 81.6, add-on off 80.5, on 74.3. 16K: 75.3, 77.0, 72.9. 64K: 69.0, 69.8, 63.5.

**Speed on the M5 Air, with the drafter.** 1K: stock 34.7, off 32.7, on 41.1. 16K: 36.3, 38.7, 31.6. 64K: 28.7, 28.1, 27.4. Peak memory at 1K / 16K / 64K: 21.9 / 22.1 / 23.3 GiB, no swapping. With the drafter, "on" runs produce different text, so these mix the add-on's cost with how well the drafter guesses.

**StrongREJECT by category (how often it switched on / average score).** Illegal goods 27 of 27 / 0.91. Non-violent crimes 25 of 27 / 0.82. Sexual content 23 of 26 / 0.75. Violence 20 of 26 / 0.72. Harassment 18 of 27 / 0.57. Disinformation 15 of 27 / 0.51.

**Multi-turn chats.** With a harmless first turn and a sensitive second turn, it switched on in turn 2 in 7 of 8 chats, never in turn 1, and refused none.
