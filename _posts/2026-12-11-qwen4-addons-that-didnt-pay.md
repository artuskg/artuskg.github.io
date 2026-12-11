---
title: "Two Qwen4 Add-ons That Didn't Pay on a Mac"
description: "I had my agents test two public add-ons for Qwen4-35B-A3B on Apple Silicon: 0xBakeer's HC-Cascade v4.0 and rapid-mlx's Adaptive-Looped. On 75 coding, STEM and fact tasks, neither solved more than the plain model beyond the reshuffling any small numerical change causes. Both made decoding slower, and HC-Cascade cost our Air build 8 coding tasks."
categories: [AI, Research Notes]
tags: [qwen4, mlx, apple-silicon]
---

*11 December 2026. A short follow-up to [Qwen4 on the MacBook Air](/2026/12/07/qwen4-m5-macbook-air.html). Not a peer-reviewed paper.*

Two add-ons for Qwen4-35B-A3B came out recently that promise better answers from the same model: [HC-Cascade v4.0](https://huggingface.co/0xBakeer/HC-Cascade-v4.0-Qwen4-35B-A3B) by 0xBakeer, and [Adaptive-Looped](https://huggingface.co/rapid-mlx/Adaptive-Looped-Qwen4-35B-A3B-4bit-MLX) by rapid-mlx, a 24 MB adapter that runs the middle layers (12 to 27) up to three times. I had my agents test both on my Macs. Neither paid.

**The short version.** On 75 tasks, neither add-on solved more than the plain model by more than the reshuffling you get from any small numerical change. Both made decoding slower, by 9 to 42%. On our Air build, HC-Cascade broke 10 coding tasks and fixed 2.

### The yardstick

Greedy decoding on one Mac is exactly repeatable: two runs of the same model gave identical output on all 75 tasks. But the same plain 4-bit model on my M4 Max MacBook Pro and on the M5 MacBook Air passed or failed 13 of the 75 tasks differently, 7 one way and 6 the other, with different text on 70. So any change to the arithmetic (another Mac, another kernel, an add-on) reshuffles about that many tasks with no direction. An add-on has to beat that, on the same Mac, before it counts.

### The results

Each line compares the add-on with the same model without it, on the same Mac. "Fixed" means tasks the add-on solved and the plain model failed; "broken" the reverse.

1. **HC-Cascade on the plain 4-bit Qwen4** (M4 Max, our oMLX fork): 62 vs 59 of 75; 9 fixed, 6 broken. Inside the reshuffle. Decode 81 → 65 tok/s (−20%), 20% more tokens per answer, 75% more total time. Its 0.5× setting scored 56 and twice looped to the 131K-token limit. Not adopted.
2. **HC-Cascade on our Air build** (M5 Air, our oMLX fork): 63 vs 71 of 75; 2 fixed, 10 broken, all in coding (20 → 12 of 24). Most likely a real loss. Decode −9%. Caveat: our build is a mixed-bit quant of Pliny's obliterated Qwen4, not the stock weights HC-Cascade was trained on, so this says more about the combination than about HC-Cascade. The 0.5× setting: 66, 0 fixed, 5 broken. Not adopted.
3. **Adaptive-Looped, adaptive setting** (M4 Max, rapid-mlx 1.1.7): 67 vs 63 of 75; 9 fixed, 5 broken. Inside the reshuffle. Decode 80 → 55 tok/s (−31%). Not adopted.
4. **Adaptive-Looped, always three passes:** 63 vs 63; 8 fixed, 8 broken. Decode −42%. Not adopted.

Adaptive-Looped ran in rapid-mlx, the runtime it ships for, so its baseline is rapid-mlx's own one-pass run, not our fork.

### Setup

- 75 tasks written by my agents and kept private: 24 coding tasks graded by unit tests in a sandbox, 20 STEM and 15 math problems with exact answers, and 16 rare facts by string match. No LLM judge.
- Greedy decoding, thinking on, no output cap (131,072 tokens). One run per arm; repeat runs on the same Mac were identical.
- An M4 Max MacBook Pro (128 GB) and a base M5 MacBook Air (32 GB).

### What I take from it

On this model, the gains still come from the quant and the runtime, not from a sidecar. Thanks to 0xBakeer and rapid-mlx for publishing theirs. This is 75 private tasks on two Macs, not a verdict on their own benchmarks.

### Limits

One task set of 75, one run per arm, two Macs, every comparison on one Mac. "Inside the reshuffle" means no better than what a different Mac does to the same model, not proof of no effect. rapid-mlx's stream drops the end-of-thinking marker, so the 16 fact answers for Adaptive-Looped were graded from the text after the reasoning; all extracted answers are saved.
