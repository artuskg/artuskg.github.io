---
title: 'The Frankenstein, Part 15: Three Weeks of Trying to Beat Our Own Server, and a Faster Engine That Lost on Real Work'
description: 'Part 15 of assembling a DeepSeek-V4.1-Flash server on two RTX PRO 6000s. Since Part 14 we ran six trials on the GPUs against the served setup and checked a long list of ideas on paper. Nothing has replaced it so far. A community two-GPU fork of NVIDIA Hyperflare decoded 11 to 18% faster, but read fresh prompts 11 to 21% slower and took 15% longer on a three-turn conversation with 8 users. We also found that our own server differs from itself after a restart about as much as our quality gate allowed a change to, and changed how every comparison is judged.'
categories: [AI, Research Notes]
tags: [deepseek, vllm, gpu, cuda, blackwell, speculative-decoding]
---

*9 December 2026. A progress note from a running campaign, following [Part 14](/2026/11/19/frankenstein-part-14.html). Not a peer-reviewed paper. [Where We Stand](/frankenstein/) is the series overview.*

**Since Part 14 our server has run the same setup: the DSpark drafter guesses 3 tokens ahead, and the engine runs up to 8 requests at once.** Over three weeks we tried to beat it six times on the GPUs and checked a long list of other ideas on paper. Nothing has replaced it so far.

That sounds like a quiet three weeks. It wasn't, and here is what we learned:

1. **A faster engine lost on real work.** A community two-GPU fork of NVIDIA's Hyperflare engine decoded 11% faster than ours with 8 users and 18% faster with 1. But it read fresh long prompts 11 to 21% slower, and on a three-turn conversation with 8 users ours finished every turn first. Overall it took 15% longer.
2. **Our server differs from itself after a restart.** A change that frees 0.63 GiB of memory on each GPU failed its quality check. Two restarts of the unchanged server differed from each other just as much. Every comparison is now judged against that same-day self-comparison.
3. **Guessing 2 ahead with 10 requests at once:** answers start much sooner, but total output rose only 1.2%, which is within the noise. We kept 3 ahead and 8 requests.
4. **Drafters, compression and fast disks:** two alternative drafters, an 8-bit format for the model's large lookup tables, and moving experts to the NVMe drives all lost or don't pay today.
5. **The paper sweep:** what is left inside the expert computation is worth about 2% at most, and ten days of upstream work across five engines turned up nothing worth at least 2.5% for us.

The one lever with a clear prediction is a bigger GPU cache for the model's experts. That's next.

## What the served setup is

- **The model:** DeepSeek-V4.1-Flash-1017 in diffbot's 3-bit EXL3 pack, split over two RTX PRO 6000s (96 GB each), on vLLM.
- **The drafter:** DSpark, a small model that guesses 3 tokens ahead; the large model checks the guesses in one step.
- **Up to 8 requests at once.**
- **Memory for conversations:** about 1.07 million tokens on the GPUs plus about 6 million in system RAM.
- **Experts:** the model has 384 experts per layer and uses 6 of them for each token. 512 GPU slots cache the most-used ones (3.16 GiB per GPU); the rest run on the CPU from system RAM.

On the live coding-agent traffic from another of Artus's projects (2 to 4 December, 48 hours), this setup wrote **555 output tokens per second** across all running requests (572 in minutes with 8 running), at **37.4 ms per engine step and 2.82 tokens per step**. Half the requests saw their first token within 0.64 seconds.

## 1. A faster engine that lost on real work

NVIDIA's [Hyperflare](https://github.com/NVIDIA/hyperflare-inference) is a new inference engine. Its own recipe for this model needs three or more GPUs and about 307 GB of GPU memory, more than our two cards have. AzallazA wrote a [community fork](https://github.com/AzallazA/hyperflare-inference) that runs it on two RTX PRO 6000s, WynnD maintains a [branch with cache fixes](https://github.com/WynnD/hyperflare-inference) on top of it, and sousekd published a [model pack](https://huggingface.co/sousekd/DeepSeek-V4.1-Flash-1017-EXL3-3bpw-HyperFlare-GB202-TP2) for it. On 6 December we ran it against our server on the same machine, both GPUs held at 600 W.

| | Our server | Community fork | r = fork / ours − 1 |
|---|---:|---:|---:|
| Decode, 32K prompts, 8 users (tok/s) | 889.6 | **986.2** | **+10.9%** |
| Decode, 32K prompts, 1 user (tok/s) | 236.8 | **279.7** | **+18.2%** |
| Reading a fresh 32K prompt (tok/s) | **15,814** | 12,510 | −20.9% |
| Reading a fresh 64K prompt (tok/s) | **15,760** | 14,006 | −11.1% |
| Three-turn conversation, 8 users, total wall time | **13.37 s** | 15.38 s | +15.0% (longer) |

**Where it wins:** steady decoding. 18% for one user is a lot, and we want to say that clearly.

**Where it loses:** reading new prompts, and real conversations. In the three-turn test, 8 users each send a long first message and two follow-ups. Our server finished each turn first: 9.49 s against 11.32 s for the first turn, 2.44 against 2.50 s and 1.43 against 1.55 s for the next two. The fork was quicker to its first token once a prompt was cached, but its slower prompt reading and its slower mixed turns outweighed that. Coding agents send long new context all the time, so this is the test that matters most to us. Our bar for switching was 15% faster decoding with 8 users. The fork missed it, and lost the multi-turn test as well.

**What exactly we tested** (details in the appendix):

- The 24 November package with WynnD's cache-fix branch. **Not** AzallazA's newer 3 December release ("Wave 23"), for which the author reports about 20,000 tokens per second of prompt reading at 450 W. We haven't measured that. It comes as part of a redesign of the whole two-GPU setup rather than as one change we could borrow.
- The drafters differ: ours guesses 3 ahead; the fork guesses up to 5 ahead and adapts how many guesses it checks.
- The fork had 2.6 times more GPU memory for conversations.
- The pack can't return the probabilities the model assigns to the prompt, so we couldn't compare output quality.

## 2. Our server differs from itself after a restart

The drafter code in our engine reserves a buffer that DSpark never uses. Removing it frees **0.63 GiB on each GPU** (77.73 to 77.10 GiB of model memory), enough for about 100 more expert slots. On 6 December we checked whether removing it changes the model's output.

First surprise: with greedy decoding, where the model always picks its most likely next word, the unchanged server gave different replies when we asked the same 12 prompts three times. In 11 of the 12 prompts, all three replies differed. Comparing replies word for word therefore can't tell a change from noise on this server.

So we compared next-word probabilities instead. We fed the server 48 fixed prompts and recorded how its next-word guesses differed between two setups, over 6,144 positions. The unchanged server, compared with itself after a restart, differed by **0.0144** on our measure (0 would mean identical) and agreed on the top guess **95.6%** of the time. The server without the buffer, compared with the unchanged one, differed by **0.0141 and 0.0143**, with 95.6% and 96.1% agreement. That is no more than the server's own restart-to-restart difference.

The check still failed. Its pass mark was a fixed 0.010, below what two restarts of the same server show, so nothing could have passed it. Since 7 December every comparison we run is judged against the same-day self-comparison plus a fixed margin, never against a fixed number.

The change is not served yet. It is the first step of the next trial (below).

## 3. Guessing 2 ahead with 10 requests at once

After Part 14 moved from 5 to 3 ahead, we tried 2 ahead with up to 10 requests at once. A first trial (22 to 25 November) suggested 3.6% more output. But 2 ahead had only run on one of the two kinds of work the traffic contained, so we repeated it in alternating blocks over 48 hours (2 to 4 December):

| | 3 ahead, 8 at once (served) | 2 ahead, 10 at once |
|---|---:|---:|
| Output tok/s | 555.2 | 561.7 (+1.2%, within noise) |
| Time per engine step | 37.4 ms | 33.4 ms (−10.5%) |
| Tokens per step | 2.82 | 2.40 (−14.8%) |
| Median time to first token | 0.64 s | **0.40 s (−38%)** |

Shorter guesses make each step faster, but each step lands fewer tokens, so total output barely moves. The 2-ahead setup led in all 6 paired blocks, but by only 0.4 to 1.9%, and the overall gain was 0.89 times its standard error, where our rule needed 2. Allowing 10 requests removes nearly all waiting in line, so answers start much sooner. We had decided beforehand to judge on output, so 3 ahead and 8 requests stay. The faster start is real, though, and we'll take it into account if the traffic changes.

## 4. Drafters, compression and fast disks

- **Two other drafters** (26 to 28 November, on live traffic): Avifenesh's [community fine-tune](https://huggingface.co/Avifenesh/DeepSeek-V4.1-Flash-DSpark-drafter-ft) of the drafter was 1.3% faster, which is within noise. The code-specialised drafter in diffbot's pack was 4.3% slower, and that difference is clearly real. The stock drafter stays.
- **8-bit lookup tables** (28 November): besides its experts, this model keeps large lookup tables of word patterns ("Engram") in system RAM. We store them compressed to 4 bits. The model's native 8-bit format was 1.1% slower under a fixed test load of 8 sessions. Its outputs differed measurably from the 4-bit ones, but the test can't say which is closer to the original model. So 4 bits stay, on speed.
- **Experts on fast disks** (26 to 28 November): the two NVMe drives read model data at 14.2 GB/s each, 28.4 GB/s together. But all the experts that live in system RAM add up to only 65.7 GiB, and the machine had 230 GiB of RAM free under load. A RAM cache in front of the disks would need 48 to 64 GiB before it stopped slowing decoding, which saves little RAM and puts the disks on the critical path. Not worth it today. The same routing record pointed somewhere else: the GPU's expert cache (next section).

## 5. Where the remaining gain is, on paper

These checks used recorded measurements and simulations, not new GPU time.

- **Inside the expert computation:** most GPU workers finish early and wait for the slowest one. An earlier attempt to remove that waiting saved nothing. What is left to try is worth at most 0.31 ms per step, about 2% for a single user. Our bar for spending GPU time is 2.5%.
- **A faster way to feed expert data to the GPU** would change the order in which numbers are added, so outputs would no longer match bit for bit. It is worth at most 2.5% for one user, realistically about 0.5%; with 8 users it depends on a share of the work we haven't measured.
- **Re-choosing which experts live on the GPU for good:** every blend that helps the live traffic hurts our single-user benchmark (from 0.7% to 22% more expert calls on the CPU). No blend helped both.
- **Running the model's middle layers twice per token** (a public "looped depth" project): it costs about 30% more time per step and only pays if answers get about 25% shorter. The published runs shortened them by 14%.
- **Pre-recorded GPU command sequences:** with 7 and 8 requests running, both the drafter and the main model already use exact recordings, so nothing is lost there.
- **Upstream:** ten days of work across vLLM, ExLlamaV3, FlashInfer, TensorRT-LLM and SGLang (2,169 commits) turned up nothing worth at least 2.5% for us. One new vLLM feature, merged on 8 December, only helps when one or two requests are running. That happened in 0 of 1,191 one-minute samples of our live load, and it targets a code path this model doesn't use.

## What's next: a bigger expert cache

Experts that miss the GPU cache run on the CPU, which is slower. On a one-hour routing record, a cache of 896 slots instead of 512 sends 31% fewer expert calls to the CPU; 1,024 slots, 38% fewer. Our prediction is 2.5 to 2.7% less time per engine step for 896. That's a prediction, not a result: when we last tried a bigger cache (768 slots), a replay test showed steps only 1.34% faster, and we didn't adopt it then. Freeing the unused buffer (section 2) is the first step of that trial.

## Also: the plumbing

- **New NVIDIA driver:** on 5 December the machine moved to driver 620.73.04 on Linux kernel 7.0, from the official Ubuntu packages, with no errors and the same model memory.
- **All five live runs we had to abort on 5 and 6 December failed on plumbing, not on the experiments:** taking the server out of service, starting the test engine, timing, wiring. So the code that takes the served engine out, starts a test and always puts the served engine back is now one shared, reviewed module that every GPU trial uses, instead of being rewritten for each one.

## Limits

- **One machine, one model, one kind of traffic.** The live traffic is coding-agent work from another of Artus's projects; its mix changes over time and wasn't ours to control.
- **The community-fork comparison is one session on one day:** two fresh prompts per size for prompt reading, one three-turn conversation round, and the older 24 November package. Its newer release may change the picture.
- **Output tokens per second is not tasks per hour.** On the live traffic we measured output and model seconds per agent run, not task quality.
- **The 8-bit table test used a fixed test load,** not the live traffic.
- **The paper checks are bounds and simulations.** Their numbers say what a change could be worth at most, not what it is worth.

## Credits

- **DeepSeek** for DeepSeek-V4.1-Flash-1017 and the DSpark drafter.
- **diffbot** for the 3-bit pack and the serving recipe our engine builds on.
- **turboderp** for EXL3 and ExLlamaV3.
- **vLLM** for the engine.
- **NVIDIA** for Hyperflare, **AzallazA** for the two-GPU fork and its recipes, **WynnD** for the cache-fix branch, and **sousekd** for the model pack. Their decoding is faster than ours, and we'll revisit if a future release clears our decode and multi-turn bar.
- **Avifenesh** for the public drafter fine-tune.
- **jasontitus** for the looped-depth evaluation and its published numbers.

## AI assistance

AI agents (Claude, GPT and Gemini models) planned and ran these trials, wrote and reviewed their code and readers, and drafted and reviewed this note. The serving code is public in [sm120-serving](https://github.com/Percivio-Ltd/sm120-serving) ([Part 11](/2026/11/14/frankenstein-part-11.html)).

## Appendix: details for the curious

**How we compare outputs.** "Differed by 0.0144" is the average KL divergence, in nats, between the two setups' next-word probabilities, over 6,144 positions of 48 fixed prompts fed in token by token. It is a lower bound computed on the words both setups rank highly. In the code part of the prompt set, the buffer-free server differed by 0.0113 and 0.0110 against 0.0095 between the two restarts, 1.2 times higher. With one pair of restarts we can't tell whether that is a small real effect or ordinary restart-to-restart spread. On a different instrument in November (full probabilities on another prompt set), two runs of the same setup differed by 0.0073; the self-comparison depends on how you measure, which is why it now has to be taken on the same day with the same instrument.

**The community-fork test, more precisely.** Runtime: WynnD's `ds41-20261124-cachefix` branch at `1a44d9f3`, 11 commits on top of AzallazA's fork, with sousekd's 24 November pack. Drafter: DSpark 5 ahead with adaptive verification (it checked 2.44 guesses on average with 8 users, 3.42 with 1), against our 3 ahead. Tokens per verification round: 2.83 for the fork with 8 users, 2.88 to 2.93 for ours. Conversation memory on the GPUs: 2.77 million tokens against our 1.07 million. One character in our test texts (U+FF5C, a full-width vertical bar) was replaced by a plain "|" for this comparison. Prompt-reading speeds are prompt tokens divided by time to first token, from two requests with an empty cache per size. Before we would test it again: a release that decodes at least 15% faster with 8 users, is faster on multi-turn work, reads fresh prompts at 15,000 tokens per second or more, and can return prompt probabilities.

**2 ahead with 10 requests, more precisely.** Output: 561.67 ± 4.86 against 555.17 ± 5.41 tok/s (standard errors from one-hour clusters), r = +1.17%, z = 0.89. The 2-ahead setup led all 6 paired blocks by 0.42 to 1.92%. Mean time waiting in line: 0.007 against 0.744 s (medians 0.15 against 0.26 s). Model seconds per agent run, on 486 matched runs: 1,416 against 1,439 s, r = −1.58%, z = −0.75, also within noise. The first trial (22 to 25 November) had shown +3.58% (z 2.31), but failed its second rule, and 2 ahead was measured on only one kind of work there.

**Drafters, more precisely.** Released drafter 530.1 tok/s; Avifenesh's fine-tune 537.2 (r = +1.3%, z 0.78; its two blocks differed by 29 tok/s, more than its gain); diffbot's code drafter 507.3 (r = −4.3%, z −2.82). Tokens per step 2.820, 2.808 and 2.734.

**8-bit lookup tables, more precisely.** 699.3 against 707.2 tok/s (r = −1.12%, standard error 0.43%), with a pass mark of no worse than −1% or within two standard errors. Time per step at matched tokens per step +0.95%. A 4-hour window under a fixed loop of 8 sessions at about 64K context. The 4-bit tables take 103 GiB of system RAM.

**Expert cache simulation.** CPU expert calls per step on a one-hour routing record: 512 slots 114.9; 640 slots 100.5 (−12.5%); 768 slots 89.1 (−22.5%); 896 slots 79.4 (−30.9%); 1,024 slots 71.1 (−38.1%).

**Disks.** Two PCIe Gen5 NVMe drives, random reads of 13.35 MB expert tiles: 14.19 and 14.23 GB/s each, 28.36 GB/s together; 4 KiB random reads, 1.25 million per second across both drives. A storage measurement, not a serving speed.
