---
title: "A 35B Uncensored Qwen4 on a 32 GB MacBook Air: What It Took"
description: "Pliny's obliterated Qwen4-35B-A3B, squeezed to about 21 GB and running on a fanless base M5 MacBook Air at 35 to 40 tokens per second, with vision and long prompts. A smarter quant, a 10x faster attention kernel, a Mac that quietly ran at half speed, and a clear negative result for the DFlash2 drafter at long context."
categories: [AI, Research Notes]
tags: [qwen, mlx, apple-silicon, quantization, speculative-decoding]
---

*7 December 2026. A lab note, not a peer-reviewed paper. My agents did the work; I set the target, asked questions and prodded.*

**I wanted a really capable uncensored model on the Mac most people actually own.** So my agents took Pliny's obliterated Qwen4-35B-A3B and built a version of it that fits a base M5 MacBook Air with 32 GB of memory. It needs no settings changes and no admin rights. It runs at 35 to 40 tokens per second on short and medium prompts, about 33 at 64K tokens of context, and can just about do 128K. For the same size, it stays 20 % closer to the original model than the quant we started from. And along the way we found that the much-hyped DFlash2 drafter loses badly at long context, while the model's own built-in drafter wins.

## What I wanted

The brief I gave my agents on 4 December fit in one sentence: a quant of the obliterated Qwen4 that needs about 24 GB of memory, with the best reasonably possible speed and quality, for a base M5 MacBook Air with 32 GB. Everything else was up for grabs: file format, runtime, even patching the runtime itself. I also asked them to think big. Most of my other agent sessions are too conservative, and LLMs can now build so much, so fast.

Why that machine? Because it is the Mac most people actually have. If a 35B model with vision and long prompts runs well on a fanless base Air, it runs on almost any recent Mac.

And why about 24 GB? On a 32 GB Mac, macOS lets the graphics chip use at most about 25 GB (24.96 GiB) by default. You can raise that limit with an admin command, but I wanted something that works out of the box. So everything the model needs while it runs has to fit under that line, and the system and your apps still get the rest.

**A word on context length.** The model itself can read about a million tokens at once (1,048,576; a token is roughly three quarters of a word). My Air cannot do that realistically. Memory runs out long before. And even if it didn't, reading such a prompt would take hours, and I wouldn't want to wait that long. At 128K tokens the Air already needs 16 minutes before the first word appears, which for me is borderline unacceptable. So the real target was 64K tokens (about 50,000 words, or a short book), with 128K as "possible if you must".

## Standing on shoulders

None of this starts from zero. Three projects did much of the heavy lifting.

- **Pliny's OBLITERATUS.** The model is `OBLITERATUS/Qwen4-35B-A3B-OBLITERATED`, Pliny the Liberator's uncensored ("abliterated") Qwen4. Abliteration finds the pattern inside the model that makes it refuse, and edits the weights so that the pattern is gone. Pliny's model card says unusually precisely what was changed, and that made this project much easier. My agents compared the release with stock Qwen4, number by number. The edits sit in layers 6 to 39 and in exactly 38 of the 248,320 rows of the model's output layer. One thing was missing from the release: the model's built-in drafter (more on drafters below). We copied it back from stock Qwen4. That needed care, because its parts share files with more than a thousand other pieces, and a careless merge would have quietly undone part of Pliny's edit.
- **Unsloth's quants.** Unsloth's quants are the reference for "small but good". Their `UD-Q4_K_XL` recipe picks a precision for each of the model's 911 weight blocks, and they publish the data behind those choices. We used it as the bar to beat. We applied their exact recipe to the obliterated weights for llama.cpp, the most widely used local runtime. In this post I call the result the **Unsloth-recipe GGUF**. To be clear: it is not Unsloth's own file (they don't publish one for this model). It is the obliterated model built to their recipe, and any mistake in that build is ours.
- **oMLX.** jundot's oMLX is a serving stack for Apple Silicon, built on Apple's MLX. It already understood Qwen4's unusual parts and comes with its own quantizer. Our final setup is oMLX plus a set of our own changes. Midway through the project, oMLX moved 58 commits ahead. Switching to that version alone made generation 18 to 30 % faster on my M4 Max and fixed seven problems we had run into. A good part of the speed in this post is theirs.

## Why this is hard

Qwen4-35B-A3B is a "mixture of experts" model. It has 35 billion parameters, but each word only passes through about 3 billion of them (8 of 256 small expert networks per layer, plus one shared by all). That is why a laptop can run it quickly at all. But all 35 billion still have to sit in memory. On top of that, Qwen4 brings a few unusual parts:

- **A huge lookup table** ("Engram"): 20 billion extra parameters that work like a phrase dictionary. Even compressed, it alone takes about 20 GB. Luckily, each word only reads a few tiny entries from it, so it can stay on the SSD.
- **Sparse attention.** Only 10 of the model's 40 layers look back over the whole text. Even they don't read everything: they first pick the 2,048 most relevant pieces.
- **A built-in drafter.** A small extra part of the model guesses the next word cheaply. The big model then checks the guess, and keeps it if it agrees. Each correct guess saves a full step.
- **Vision.** An image encoder, about 0.9 GB.

## The result in one table

All numbers are from the base M5 Air (32 GB) at its default settings, in normal chat mode (some randomness in word choice, as in chat apps), with the built-in drafter guessing one word ahead. For each prompt length: how long you wait for the first word, then how fast the answer is written.

| Prompt length | Our setup on the Air | Unsloth-recipe GGUF on llama.cpp |
|---|---|---|
| ~1,000 tokens | 1.3 s wait, 39.6 tokens/s | 3.1 s wait, 35.3 tokens/s |
| ~16,000 tokens | 27 s wait, 35.8 tokens/s | 49 s wait, 33.6 tokens/s |
| ~64,000 tokens | 178 s wait, 32.8 tokens/s | 221 s wait, 30.9 tokens/s |
| ~128,000 tokens | passed: 16 min wait, 24.9 tokens/s | 17 of 18 attempts ran out of memory; the one that finished: 14 min wait, 24.2 tokens/s |

How to read it, honestly:

- On short and medium prompts, the first word comes about twice as fast, and the answer is written 6 to 12 % faster.
- At 64K, you wait about a fifth less, and the answer comes about 6 % faster. Our newest single test at 64K was slower than this, though: 29.0 tokens/s. It ran right after another test that had pushed the Mac to its memory limit. I report the typical result, but you should know about that run.
- At 128K, both are at the very edge. llama.cpp was even faster to the first word on its one successful run. Ours fits with 1.7 GB to spare and finished cleanly in a fresh start, but our first attempt also ran out of memory. "Passes 128K" means it can do it, not that it does every time.
- Our setup keeps 21.2 GB in memory (21.7 GB with vision loaded). The GGUF needs 23.0 GB. Both keep the big lookup table on the SSD.
- Our 1K and 16K numbers are single runs. All the others are the middle value of three runs.

On quality, I can't give you a fair comparison with the GGUF. We only have one measurement that both setups took, and on it the GGUF looked slightly better than ours. It also looked better than the uncompressed original model, though, which tells me that measurement says little about how close a quant stays to the original. The quality comparisons below are therefore between the MLX versions only.

## The big wins

### 1. A smarter compression: the "Air Mix"

Shrinking ("quantizing") a model means storing each number with fewer bits, at the cost of a little accuracy. The question is where you can afford to save. My agents measured, layer by layer, how much each part of the model suffers from fewer bits. They then spent the bit budget where it matters most: 8 bits for the four most sensitive layers, 5 bits for the middle, 4 bits for the rest. 6 bits was out, because the M5's built-in AI accelerators speed up 4, 5 and 8 bits, but not 6. We tested that on the real Air.

Just as important was fixing the tools before trusting them. Three things had quietly gone wrong:

- **The last layers were never tuned.** oMLX's quantizer adjusts each layer against real text, but it stopped one layer short. It never tuned the final layers that pick the next word. (Reported to oMLX, see below.)
- **The practice text was mostly the wrong text.** Three quarters of our first batch of tuning text turned out to be app translation files, repeated 110 times. We replaced it with 48,000 tokens of real, varied model output.
- **A small test model gave the wrong answer.** To save time, the first comparisons ran on a 4-layer slice of the model. On that slice, a fancier compression method ("Hadamard rotation") won by 8 %. On the full 40-layer model, it lost by 10 to 14 %. The small slice simply behaves too differently from the real thing.

The result: for practically the same size, the Air Mix stays **20 % closer to the original model** than oMLX's own default recipe. We measure that by comparing, word for word, how likely each version thinks every possible next word is, on 2,048 test passages none of them had seen before. The Air Mix also beat the two intermediate versions. Its lead over each of them is larger than the measurement noise.

### 2. Fitting long prompts into 25 GB

The weights take about 21 GB. That leaves less than 4 GB for everything a long prompt needs. Five fixes made 64K comfortable and 128K possible:

- **The lookup table stays on the SSD, for real.** When oMLX read it the usual way, macOS kept large parts of it in memory "just in case", and at 64K the Mac started swapping. Reading it directly, with the system cache bypassed, keeps none of it in memory. Each lookup takes 0.2 to 0.4 ms, so the SSD is no bottleneck. That even let us store the table at higher quality (8 bits instead of 4) at no cost in speed, which alone made the model 6 % more faithful.
- **No sudden doubling at 128K.** oMLX's attention memory doubles in size whenever it fills up. Just past 128K tokens, that adds 1.3 GB at once, which is enough to push the Air over its limit. oMLX's maintainer chose doubling on purpose, and on big machines that is a sensible choice. On a 25 GB budget it isn't, so past 32K our version grows in small steps.
- **A leaner drafter.** Storing the drafter's working memory more compactly saves 60 to 120 MB. Letting it skip work on the prompt that it never needs cut its preparation time by almost 90 %.
- **No undo log.** When the big model rejects a guess, part of its state has to be rolled back. oMLX already had an exact way to do that without keeping an undo log (60 MB instead of up to 240 MB). We just hadn't been using it.
- **Vision on demand.** The image encoder, compressed to 478 MB, unloads in 0.02 s when you don't need it.

### 3. A 10x faster, more accurate attention kernel

The "attention" step, where the model looks back over the text, becomes the expensive part at long prompts. My agents wrote a new attention kernel (a small program that runs on the graphics chip) for the compressed attention memory. It reads each piece of memory once and shares it between the 8 parts of the model that need it. On the Air at 64K, attention went from 28.4 to 2.6 ms per word, and writing the answer got 49 % faster overall.

The new kernel also turned out to be more accurate, and that discovery started as an apparent failure. On one accuracy check, it looked *worse* than the standard path. The reason was in the standard path. For longer texts, MLX's attention works in two passes, and in between it rounds its intermediate sums to a less precise number format (bfloat16). Ours keeps full precision. Over 2,560 real attention calls, the standard path was typically 400 times further from the exact result than ours. By coincidence, that error had smoothed over a single outlier, and so the more accurate kernel had looked worse. A tiny test isolates the rounding: an attention whose exact answer is 1/512 comes back as 0 in MLX. MLX doesn't accept issues written by AI, so I posted that test on X instead.

### 4. The model's own drafter wins, and DFlash2 loses at long context

Speculative decoding means a small, fast drafter guesses the next few words, and the big model checks all the guesses in one step. Right now, DFlash-style drafters are pushed hard as the way to do it. For Qwen4 there is a ready-made one, DFlash2 by RadixArk. We tested it thoroughly against the drafter built into Qwen4: in two separate rounds, over 30 configurations, with the drafter at full and at reduced precision, with different memory windows, and with two attempted fixes for long prompts. Because DFlash2 needs 0.75 GB of extra memory, which the Air doesn't have, these tests ran on my M4 Max laptop.

- **On short prompts, DFlash2 is good.** At about 1,000 tokens, 44 to 68 % of its guesses were right. In the mode where the model always picks the most likely word, it was the fastest of everything we tried: 127 tokens/s, against 110 for the built-in drafter. In normal chat mode it came slightly behind (88 against 98).
- **On long prompts, it collapses.** At 64K tokens, only 17 to 20 % of its guesses were right. Generation was then *slower than using no drafter at all*: 26.9 against 37.9 tokens/s in most-likely-word mode, and 25.8 against 50.1 in normal chat mode. The built-in drafter reached 67.6 and 66.2. A second round with a newer setup showed the same picture (39.3 against 56.1, and 32.5 against 61.1).
- **The fixes didn't help.** Letting the drafter always see the start of the text (a trick known as "attention sinks") left its hit rate unchanged at 7.6 % in one test. Re-numbering its word positions gained just 1 to 2 percentage points.

The limits: one prompt per length, short answers (a few dozen words per test), and our own port of DFlash2 to MLX. Since it works well on short prompts, I doubt the port is the problem, but I can't rule it out. My conclusion for now: for short chats, DFlash2 can pay off. For long prompts (agents, documents, code bases), Qwen4's own drafter wins clearly, and it costs no extra memory. On the Air, guessing one word ahead was best: 19 to 23 % faster than no drafter, with exactly the same output in all 24 checks.

### 5. The Mac that slept while working

This one cost the most head-scratching. Some unattended test runs were 1.9 to 2.3 times slower than others, while macOS said the temperature was "nominal" the whole time. Lining up the system's power log with our test log solved it. With nobody touching the Air, macOS had put it into a low-power state ("dark wake"), and once it even paused a running test for five and a half minutes. Telling macOS to stay awake (`caffeinate -d -i -s`) brought full speed back within seconds. If you benchmark a Mac remotely, do this first.

### And keeping Pliny's edit intact

Compressing the output layer blurs exactly the 38 rows that Pliny edited. So the Air Mix keeps those 38 rows at full precision, in a separate 156 KB file that costs 0.15 ms per word. In 42 test prompts, the Air Mix answered 41 and never refused on its own initiative.

## What's still open

- When several long-prompt tests ran right after each other, one of them hit the memory limit and slowed down sharply. Single requests ran cleanly, including a 30-minute fanless test at 64K. That test ran before the sleep fix, though, at about 18 tokens/s.
- Inside the running model, a lookup in the big table takes 4.4 ms per word on the Air, against 1.5 ms when measured on its own. My guess is that its 48 reading threads compete with everything else on the Air's 10 CPU cores, but we haven't tested fewer threads.
- The ready-made server mode is tested on the M4 Max, but not yet live on the Air.
- I haven't measured power draw or chip clock speeds directly.

## Bugs we reported

Before reporting anything, my agents checked each suspected bug against the current code and existing issues of the project in question. Most of the list didn't survive. Some had already been reported or fixed by others, some were deliberate design choices, and some didn't reproduce on current code. These are filed under my account:

- oMLX: [the quantizer skips Qwen4's final layers](https://github.com/jundot/omlx/issues/6175)
- oMLX: [Qwen4 settings files that use the name "indexed_attention" are rejected](https://github.com/jundot/omlx/issues/6176)
- mlx-vlm: [an extra file in the model folder can silently override the model's own weights](https://github.com/Neywa-Labs/mlx-vlm/issues/2928)
- oMLX: [our Air measurements for the table-reading question](https://github.com/jundot/omlx/issues/4140#issuecomment-7487730877), added to an open discussion

## Credits

My agents did the work, and I asked the questions, set the target and prodded. Gemini Neon (at xhigh reasoning) ran the project and wrote the plan. GPT-6.2 Sol did the implementation. Each version of the plan went through independent reviews by GPT-6.2 Astra and Gemini 4 Carbon, and Claude Opus joined in for the "looping" question (see the appendix). The reviewers caught several of the problems above, including the wrong practice text, the untuned final layers and the explanation for the attention puzzle.

Many thanks to Pliny for the model and the unusually honest model card, to Unsloth for setting the bar and publishing their recipes, to jundot for oMLX, and to Apple's MLX team.

---

## Appendix: details for the curious

### The versions we built

| Name in this post | Internal tag | What it is |
|---|---|---|
| oMLX default | M0 | oMLX's own recipe (oQ4.5e), unchanged |
| oMLX default + sharper table | M0-Plus | the same, with the lookup table at 8 bits instead of 4 |
| First champion | M2 | first round of our own bit budget |
| Hadamard versions | M1, M3 | a rotation-based compression method (oQh) |
| **Air Mix** (final) | M4-oQe-Het | the frozen result: mixed 4, 5 and 8 bits, fully re-tuned |
| Unsloth-recipe GGUF | G0 | the llama.cpp comparison |

### How close each version stays to the original

(Memory sizes in this post are in binary gigabytes, GiB, as macOS reports GPU memory: 1 GiB = 1.074 billion bytes.)

The score measures how far each version's next-word predictions drift from the uncompressed original, on 2,048 passages none of them had seen. 0 would be identical; lower is better.

| Version | Memory (text only) | Drift |
|---|---|---|
| oMLX default | 20.9 GB | 0.089 |
| oMLX default + sharper table | 20.9 GB | 0.084 |
| First champion | 20.9 GB | 0.078 |
| **Air Mix** | 21.2 GB | **0.072** |

With the image encoder loaded, the Air Mix is actually 4 MB smaller than the oMLX default (21.7 GB each). It spends 0.4 GB more on the text part, and saves that on a more compact image encoder.

Small task checks for the Air Mix: 20 of 24 code tasks (run and tested in a sandbox), 20 of 20 science and maths questions, 16 of 16 image questions, and 34 of 36 rare facts recalled (32 by the strict automatic grader). These checks are too small to rank versions against each other. They are there to catch breakage. On the drift score, the Air Mix was also the closest to the original, or tied for closest, in all five languages we tested: English, German, Spanish, Chinese and French.

### More speed numbers (base M5 Air)

- Built-in drafter, one word ahead vs none: 39.6 vs 33.2 tokens/s at 1K, 38.9 vs 31.5 at 16K, 33.8 vs 28.5 at 64K (the last two in most-likely-word mode).
- Two words ahead won some most-likely-word tests at 64K (34.9 tokens/s), but in normal chat mode one word ahead was faster at every length.
- The fanless 30-minute test at 64K stayed between 16.6 and 18.0 tokens/s, with 22.8 GB peak memory and no swapping (before the sleep fix).
- 64K with vision loaded: 25.8 tokens/s, 22.9 GB peak, no swapping.

### Other things that didn't work

- **The Hadamard method** lost on the full model. Part of that was our own mistake: we fed it only part of the statistics it needs, which disabled one of its safety margins.
- **A second external drafter (DMTP)** needed more memory than the Air has to spare, and was slower than the built-in drafter even on the M4 Max (49.6 vs 61.1 tokens/s at 64K).
- **A trimmed drafter vocabulary**, to save the drafter time, cost 12 to 40 % speed, because the trimmed list had to be rebuilt every few steps.
- **"Looped" Qwen4.** A popular claim says that running some layers twice makes Qwen4 smarter. Independent careful replications by others found no gain. Our own tests on this quant agreed. Looping either the middle layers or just the attention layers made the model worse than simple comparison versions of the same size. One nice twist: looping the attention layers really did find new relevant passages at 64K. But a control that simply pointed the model at more passages scored exactly the same, item for item.
- **6 bits anywhere important** (no accelerator support), and **shrinking the word table or the drafter** further (noticeably worse for little memory saved).

### Things that were already fixed upstream

Seven problems we ran into were already fixed in newer oMLX before we got to them, among them the 6-bit accelerator path, faster table lookups and a memory-guard fix. Credit to jundot and the oMLX contributors.
