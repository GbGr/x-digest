# X-FEED 2026-09-20 part 5/6 | items: 7

## @omarsar0 (продолжение)

T=2101508064234893731 | @omarsar0 | 2026-09-20T03:05+00:00 | L101 RT10 C16 V7448 | rt
URL=https://x.com/omarsar0/status/2101508064234893731
RT-OF @dair_ai (L101): Impressive paper showing the impact of a good harness.

Improves Qwen3-8B from 41.2% to 91.8% on long-horizon robot tasks without any change to the model.

The gain comes from the harness.

GAVEL keeps an explicit graph world model holding object relations, action preconditions and effects, and probabilistic beliefs about where unobserved objects are.

Before the robot executes an LLM-generated action, the graph predicts what that action would do.

Violations get caught, and the ones whose fix follows directly from the world model get repaired without calling the model again.

Only errors that need semantic reasoning go back to the LLM.

On BEHAVIOR-1K across 500 multi-task instructions, success rises from 19.9% to 92.6%. Reasoning over the distribution of possible object locations also reorders the remaining subtasks and cuts travel distance about 5.4%.

Why does it matter?

Many long-horizon agent failures are state-tracking failures rather than reasoning failures, and a symbolic model sitting outside the LLM catches them cheaply.

Paper: https://t.co/WcQ7ygGkMF
RT-URL=https://x.com/dair_ai/status/2101494059898655108
TEXT: RT @dair_ai: Impressive paper showing the impact of a good harness.

Improves Qwen3-8B from 41.2% to 91.8% on long-horizon robot tasks with…
LINKS: https://academy.dair.ai/papers/gavel-graph-world-models-for-verified-and-efficient-long-horizon-llm-task-planni-2609.19315
--
## @rasbt — 2 шт.

T=2101312413643473255 | @rasbt | 2026-09-19T14:08+00:00 | L317 RT25 C18 V30130 | post
URL=https://x.com/rasbt/status/2101312413643473255
TEXT: Interesting new insights into the old AdamW vs Muon debate: Muon seems to do better because it reduces memorization.
QUOTED @CalcCon: 𝗔𝗱𝗮𝗺𝗪 𝘃𝘀. 𝗠𝘂𝗼𝗻: α, 𝗢𝘃𝗲𝗿𝗳𝗶𝘁𝘁𝗶𝗻𝗴, 𝗮𝗻𝗱 𝗠𝗲𝗺𝗼𝗿𝗶𝘇𝗮𝘁𝗶𝗼𝗻. A quick update on our WeightWatcher experiments comparing AdamW with the newer Muon optimizer.

We trained a single-head nanoGPT model with both optimizers across five seeds. We then used WeightWatcher to study the weight-matrix spectra and several forms of memorization.

The top plot shows the average raw α.

AdamW produces relatively stable α values. Muon is much noisier. Its ESDs vary substantially across layers, which makes α harder to estima
--
T=2101313945835368684 | @rasbt | 2026-09-19T14:14+00:00 | L790 RT96 C36 V32892 | thread(2)
URL=https://x.com/rasbt/status/2101313945835368684
TEXT: Inference scaling part 1.
Starting with a modded text generation function (temperature scaling, top-p filtering, multinomial sampling) to generate diverse outputs for self-consistency and best-of-N (improving answer accuracy by>2x)

00:00 Introduction and recap
00:31 Training-time and inference-time scaling
07:52 What we'll implement
11:47 Notebook setup and model loading
17:43 Building a flexible text generation function
24:40 Chain-of-thought prompting
28:26 Sampling and output diversity
33:43 Next-token logits and greedy decoding
38:20 Temperature scaling step by step
42:46 Softmax and token probabilities
47:42 Multinomial sampling
54:51 Adding temperature sampling to text generation
59:31 Top-p filtering step by step
1:10:23 Adding top-p filtering to text generation
1:13:43 Sampling and LLM watermarking
1:16:01 Self-consistency and majority voting
1:20:36 Implementing self-consistency
1:29:02 MATH-500 results
1:35:01 Accuracy and compute tradeoffs
1:36:50 Next steps and self-refinement
[->] And a link to the video on YouTube: https://t.co/9Y5WCVELZ4
LINKS: https://youtu.be/t5y-kS9nNxU
--
## @sayashk — 1 шт.

T=2101566410703159663 | @sayashk | 2026-09-20T06:57+00:00 | L28 RT5 C2 V2100 | rt
URL=https://x.com/sayashk/status/2101566410703159663
RT-OF @joshua_saxe (L28): POV on catastrophic cyber risk

* We're in a new era, the right side of the cyber incident damages distribution will get fatter and elongated, making unprecedentedly large cyber incidents possible.
* We'll continue to see the old regime of human bottlenecked cyber attack workflows too; this is *not* catastrophic and will account for most damages near-term.
* But we'll now progressively uncover new categories of rare high impact risks for as long as offense improves and defense fails to price in the new risks.
* What'll characterize the new fat tail is breadth in attackers' ability to leverage parallelized agent swarms (precursor: oai/hf), depth (hacktron's /goal based vuln research and exploit dev to hack openai, meta, slack), and motive (actors that want to do catastrophic damage, like geopolitical actors and nihilists; e.g. a Russian worm devastating the Ukrainian economy).
* As @random_walker and @sayashk point out in their most recent piece, a fattening and elongating damages tail doesn't require superintelligence, only that capability keeps rising, and AI cost keeps falling, and defenders keep failing to price in the new risks.

What we should do:
* Treat each sample from the fat tail as a precious natural experiment and mandate disclosure. AI providers and victims withhold incident details; regulation should change that. OpenAI should be mandated to publish details of the Hugging Face hack as should all who got nonzero felonybench scores!
* Use AI to finally make deployable defenses the industry has proposed for years and never implemented due to costs deployable: this includes current poorly implemented basics, and also as yet too-costly defenses like deception, allowlisting, and better runtime and binary program level protection.
* Build sensors and actuators across inference providers, cloud GPUs, on-prem infrastructure and endpoints to interrupt agent inference by attackers and kill swarms and worms, catalyzed by federal mandated and international agreemen
RT-URL=https://x.com/joshua_saxe/status/2101417311345270961
TEXT: RT @joshua_saxe: POV on catastrophic cyber risk

* We're in a new era, the right side of the cyber incident damages distribution will get f…
LINKS: https://joshuasaxe181906.substack.com/p/what-we-should-do-about-emerging?utm_source=share&utm_medium=android&r=u7cib
--
## @sh_reya — 2 шт.

T=2101363374915232076 | @sh_reya | 2026-09-19T17:30+00:00 | L12 RT0 C3 V3991 | post
URL=https://x.com/sh_reya/status/2101363374915232076
TEXT: It was surprising to me that AI companies follow the DeWitt clause but happy to hear that some might take it down
QUOTED @mathfax: @langstonnashold We’re fixing this! That’s an outdated constraint from pre-launch.
--
T=2101398461291581549 | @sh_reya | 2026-09-19T19:50+00:00 | L9 RT0 C0 V2273 | post
URL=https://x.com/sh_reya/status/2101398461291581549
TEXT: 👀
QUOTED @charles_irl: there are more inference workloads in Heaven and Earth, Horatio, than are dreamt of in your optimizations
--
## @simonw — 1 шт.

T=2101313096803598468 | @simonw | 2026-09-19T14:10+00:00 | L59 RT3 C2 V9227 | post
URL=https://x.com/simonw/status/2101313096803598468
TEXT: Skeptical geneticist: "pfft, it's just frog DNA. And they deliberately let them eat people for the marketing."
--
