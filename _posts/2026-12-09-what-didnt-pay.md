---
title: "What Didn't Pay: the Levers on DeepSeek-V4.1-Flash I Had Measured and Dropped"
description: 'Most posts in this series are about what worked. This one lists nearly twenty levers on our DeepSeek-V4.1-Flash server on two RTX PRO 6000s that came out flat, slower or too small to keep, with the numbers: speculative-decoding tweaks, weight and table formats, caching, kernels and the memory hierarchy. Three things paid: a 6M-token KV cache in host RAM, odd CUDA-graph sizes and a shorter DSpark draft.'
categories: [AI, Research Notes]
tags: [deepseek, vllm, gpu, cuda, blackwell, speculative-decoding]
---

*9 December 2026. Written 30 November to 5 December, alongside the campaign; [Part 15](/2026/12/09/frankenstein-part-15.html) covers what came after. Not a peer-reviewed paper. [Where We Stand](/frankenstein/) is the series overview.*

Most posts in this series are about what worked. This one is about everything else. Over November I had my agents try a long list of ideas on our serving stack: DeepSeek-V4.1-Flash-1017 on two RTX PRO 6000 Blackwell cards, vLLM with EXL3 3-bit weights, part of the experts on the CPU, and DSpark speculative decoding. Most of them didn't pay. Here they are, with the numbers.

**The short version.** Three things paid: a 6M-token KV cache in host RAM, odd CUDA-graph sizes, and a shorter DSpark draft (k3 instead of k5). Almost everything else was a speculative-decoding tweak or a kernel micro-optimisation on an MoE that is already close to its memory floor. Those came out flat, slower, or too small to keep.

### What paid (for contrast)

- **The KV cache in host RAM** (1M tokens in VRAM plus 6M tokens in host RAM): 569 vs 125 tok/s at 16 agent sessions, 4.55× (r = +355 %). The reason: without it, the engine recomputed 98 % of resumed prompts; with it, 0.1 %. TTFT p50 went from 56.3 s to 9.4 s (r = −83 %). Measured.
- **Odd CUDA-graph sizes** (capture sizes that are multiples of k+1, so decode batches stop padding): the decode-7 step went from 48.66 to 37.08 ms (r = −23.8 %), and throughput at 8 sessions from 438.5 to 468.7 tok/s (r = +6.9 %). Tasks per hour moved less, ×1.023 (r = +2.3 %), because tokens per task were 4.5 % higher (r = +4.5 %) in that row. Measured.
- **DSpark k3 instead of k5**, on live production load: +8.19 % tok/s at 8 running (z 4.97). Measured.

### Speculative decoding: five tries, no gain

1. **Adaptive verification** (DSpark with vLLM #65527's indexer change). Each step got much shorter: the decode-8 step went from 38.5 to 22.5 ms (r = −41.6 %). But it accepted far fewer tokens per step: 3.75 to 2.06 (r = −45.1 %). Net at 8 sessions: 433.0 vs 472.6 tok/s (r = −8.4 %). At a single session it was faster, 26.7 vs 36.25 model seconds per task (r = −26 %; N = 1, one single-session step per arm, descriptive). My guess, not a finding: it may pay only when the box is nearly idle. Measured, 4 of 4 arms valid.
2. **Replacement DSpark draft heads** (stage 0), on live production load with 8 sessions offered, msn 8, k3, six 8-hour blocks. Tokens per verify step: released 2.820, head A 2.808 (r = −0.4 %), head C 2.734 (r = −3.0 %). Step time at matched tokens per step: A 30.95 vs 31.69 ms (r = −2.3 %), C 31.81 vs 32.12 ms (r = −1.0 %). Throughput: A 537.18 vs 530.10 tok/s (r = +1.33 %, z 0.78, short of its registered +3 % and z ≥ 2 bar); C 507.31 (r = −4.30 %, z −2.82, measurably slower). C lost on accepted tokens, not on step time. The released heads stay. Measured, one registered read. The heads and the method are DSpark's; credit to its authors.
3. **Draft depth k2 against k5** on recorded requests at 8 sessions: k3 455.8, k2 444.3, speculation off 327.5, against k5's 440.4 tok/s (r = +3.5 %, +0.9 % and −25.6 %). No arm cleared the bar then, so k5 stayed. The live trial later found k3 at +8.19 %: the same lever, a bigger effect under real load.
4. **Draft depth k2 with room for 10 running requests, against the served k3 with 8** (row 23), on live production load: 48 hours, six pairs of alternating 4-hour blocks. Each step got shorter, 33.43 vs 37.37 ms (r = −10.5 %), but it accepted fewer tokens per verify step, 2.40 vs 2.82 (r = −14.8 %); both read at 8 or more running, descriptive. Net throughput 561.67 vs 555.17 tok/s (r = +1.17 %, z 0.89). k2 led in all six pairs, by +0.4 to +1.9 %, but the pooled gain stayed inside the noise: the registered bar was a gain above two standard errors (z > 2), and it reached z 0.89. Median time to first token was lower with k2 and 10 slots: 0.396 vs 0.639 s (r = −38 %), mostly because requests waited less for a slot (mean queue 0.007 vs 0.744 s). k3 with 8 stays. Measured, one registered read.
5. **Block verification** (R27-1): +1.36 % and +0.67 % on its two screens, net decode +0.69 % (r = +0.0069). Below the bar; parked.

### Weights and tables: a real quality loss, and a small speed loss

6. **All-dense MXFP4 weights** (DENSE4B): a real fidelity loss. 12 of 12 checkpoints failed, at KL 0.0149–0.0627 and top-1 agreement 3.74–7.58 percentage points lower, 2–9× the run's own A/A floor. Caveat: the A/A floor itself (KL up to 0.0073) sat above the limits we had registered, so the overall row is UNRESOLVED; the MXFP4 arm is parked on its own merits.
7. **Native MXFP8 Engram tables** instead of the INT4 ones: step time at matched tokens +0.95 % (33.11 vs 32.79 ms), throughput 699.3 vs 707.2 tok/s (r = −1.12 %, SE 0.43 %, 12 clusters per arm). The gate needed r ≥ −1 % or within 2 SE; it failed. Quality guards held. Measured.

### Caching and scheduling

8. **vLLM #63851's hybrid-eviction fix on top of the host-RAM KV cache** (R32-1): a tie. Tasks per hour 211.7 vs 208.4 at 8 sessions (r = +1.6 %) and 219.4 vs 219.5 at 16 (r = −0.05 %); at 1 session model time per task 34.9 vs 31.0 s (r = +12.6 %, one draw). Why: with the RAM cache, 94.6 % of prompt tokens at 8 sessions were already prefix-cache hits, so there was nothing left to fix. Not adopted.
9. **CPU EPP governor** (performance vs balance_performance, live production load): decode-8 r = −1.49 % inside an A/A spread of 4.16 %; prefill r = −0.96 % inside 14.70 %. Not resolved, not proposed.

### Kernels: the MoE is already near its floor

10. **The GPU MoE kernel** (HOTFLOOR, measured): DRAM bytes read are 1.008× a plain read of the same bytes; kernel time is 1.21–1.29× that floor. The 0.77–1.19 ms per step gap sits outside the streaming loop, in sync, load-imbalance and end phases. Its cause was not determined; parked with no lever found.
11. **Split-K at M=48** (bit-equal): it cost 0.284 ms per step, and none of 400 rounds came out ahead. The bar was a 0.5 ms saving. Parked.
12. **Fused masked row-top-k**: the unfused screen saved 0.106 ms per step, the fused version 0.071 ms, under its 0.08 ms bar. Parked.
13. **GEMM variants** (GEMMX): all under 0.10 ms per step. Parked.
14. **PDL for the GEMV** (R37-1): at most 0.09 ms per step, under its 0.1 ms stop rule.

### Memory hierarchy

15. **Dynamic expert swapping** (K1): the CPU expert pool's exposed wait is 4.0 % of a decode step at 8 in flight (3.2 % at 1; worst-case upper bounds 13.9 % and 8.7 %). The prize is small; parked. Measured.
16. **NVMe expert tiering**: the drives are fast, about 14.2 GB/s each on expert-sized 13.35 MB tiles, 28.4 GB/s with both (measured). But a 1-hour routing trace puts Flash's hot expert set at 65.7 GiB, which fits in host RAM with room to spare (230 GiB available). Closed for Flash. The set size is modelled from the trace; the drive speeds are measured.
17. **Engram tables on NVMe**: parked. The INT4 table alone is 103 GiB (measured).
18. **Host expert cache slots**: the next candidate, not a result yet. Modelled on the trace: CPU routes per step −22.5 % at 768 slots and −38.1 % at 1024. Modelled, not served; no measured number to publish.

### Loops

19. **Loop escape** (forcing the reasoning to close when a loop is detected): on our recorded Flash runs, loops are 0.237 % of model time (1,906 tasks, 95 % upper bound 1.12 %). A perfect escape would save at most about 1 %, under the 2 % gate. Parked.

### What I take from it

The wins came from the system around the model: keeping the KV cache instead of recomputing it, not padding graphs, and drafting less. The losses came from squeezing a speculative decoder that already accepts close to three tokens a step, and from kernels that already read memory at the floor. On this box, the next speed comes from scheduling and memory, not from another kernel.
