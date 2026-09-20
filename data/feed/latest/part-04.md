# X-FEED 2026-09-20 part 4/6 | items: 4

## @omarsar0 — 5 шт.

T=2101280887262323088 | @omarsar0 | 2026-09-19T12:02+00:00 | L207 RT36 C26 V16734 | rt
URL=https://x.com/omarsar0/status/2101280887262323088
RT-OF @dair_ai (L207): Banger paper from Google Cloud AI Research.

If you follow autonomous research agents, this one is worth your time.

ScientistTwo takes a problem from a human expert and runs the full discovery cycle without further intervention.

It establishes state-of-the-art baselines, generates seed ideas aimed at resolving stated limitations in existing work, screens each idea on a data subset before committing to full experiments, runs its own ablation studies to attribute the gain, and revises the idea from that attribution.

Manuscript drafting includes a simulated peer-review and rebuttal engine, plus a meta-review pass that feeds back into the work.

They benchmark it against papers accepted at ICLR, ICML and NeurIPS. The reported solutions outperform the human state-of-the-art models on those problems, and the generated papers score higher average ratings than the human-authored ones under automated AI reviewers.

Paper: https://t.co/3i9Zgsahj4
RT-URL=https://x.com/dair_ai/status/2101144299471884479
TEXT: RT @dair_ai: Banger paper from Google Cloud AI Research.

If you follow autonomous research agents, this one is worth your time.

Scientist…
LINKS: https://academy.dair.ai/papers/scientisttwo-pioneering-the-human-knowledge-frontier-with-autonomous-ai-2609.19644
--
T=2101349932569370826 | @omarsar0 | 2026-09-19T16:37+00:00 | L250 RT23 C56 V17187 | thread(3)
URL=https://x.com/omarsar0/status/2101349932569370826
TEXT: Been integrating Jev into my custom harness.

I couldn't be more excited about the results I am seeing.

Most demos on my timeline are flashy but very basic. Notice they are all about some boring classification task that was already possible before.

I get it. Jev is fast and cheap. That point was made. 

But what new can Jev unlock?

That's what I am more interested in: how does Jev evolve the agent harness experience?

To seriously explore this, we first need to treat Jev as a key primitive, one of many to come.

We must think about how it compliment today's test-time compute strategies. It's not competing; it's accelerating and allowing even more interesting scaling strategies.

Jev is starting to unlock many insane and interesting experiences in my custom harnesses. Features that were either cost-prohibitive, lacked the right primitive, or were not feasible because of latency constraints.

After a bit of exploration (excited to share more details soon),  here are a few things that really excite me:

- Jev enables cheaper & faster workflows (the obvious one), which can help us better scale our agent harnesses. If you need a classifier, want to improve control flow, or need a more deterministic workflow, don't use a standard LLM; Jev is probably a better fit. Jev is also great for labeling things at scale.

- Jev improves reliability through components like intelligent decision-making, structured intelligence for dynamic workflows/generating harnesses on the fly, and new context management strategies; I've seen a few of the latter already, on potential ways to surface context on demand like tool calls, skill metadata, etc. So much to share here.

- Jev unlocks new, interesting ways to enhance the agent experience (e.g., dynamic UIs, efficient LLM councils, smarter routing, enabling smarter, efficient orchestration and planning, more decisive, and useful proactive agents through surfacing more relevant and timely context).

- Jev feels like the right primitive to enable more reliable evaluation strategies like LLM-as-a-Judge and building powerful verifiers for agent harnesses. These are two areas where Jev might unlock an insane amount of alpha. Not to mention, I see its potential to synthesize high-quality data to accelerate RSI by helping the model and harness co-evolve.

I traveled this week (to Dreamforce) and am feeling extremely exhausted, but a full guide is dropping soon.
[->] As I put together the guide, please let me know what you would like more detail on. I have a set of ideas I am putting together, but I'd like to hear what would be most helpful.
[->] As the discussion here continues, there are three areas where System One models like Jev are particularly interesting:

- Continuous evals and monitoring
- How it supports long-horizon agents through custom verifiers
- Recursive self-improving agent harness

It's not just about affordability. Models that specialize in decision-making, like Jev, are ideal primitives for enabling more effective use of frontier agents.

The same philosophy goes here: not everything requires a frontier model.
--
T=2101414438549029091 | @omarsar0 | 2026-09-19T20:53+00:00 | L49 RT4 C7 V9635 | post
URL=https://x.com/omarsar0/status/2101414438549029091
TEXT: Recommend read. Love this new arc toward more affordable, more efficient self-improving coding agents.
QUOTED @dair_ai: Banger paper from MIT and Sakana AI.

They show that self-improving coding agents work.

The best part is that their approach, Self-Improvement via Fast Tree-search (SIFT), runs at a tenth of the CPU hours of DGM.

They reach 35.1 percent on Polyglot with o3-mini after 30 expansions. DGM reaches 30.7 percent after 80 nodes of tree search.

SIFT does it in under 50 CPU hours and under 5 hours of wall clock. The Qwen3-30B configuration runs its full search at 224 CPU hours and $34 of API spend, a 
--
T=2101443311454036477 | @omarsar0 | 2026-09-19T22:48+00:00 | L524 RT45 C54 V29477 | thread(6)
URL=https://x.com/omarsar0/status/2101443311454036477
TEXT: One of the craziest use cases I’ve found for Jev: verifiers.

I am so excited about this that I at least wanted to share the high-level idea.

I used Jev to build a custom verifier for the /goal feature in my agent harness.

It checks whether the goal is actually complete after every turn, making continuous verification cheap enough to scale.

This means I can run more of these verifiers (previously handled by another expensive reasoning model) more frequently to keep the agents on track.

System One models are perfect for verification. 

I think of this as scaling harnesses further by cleverly combining System One and System Two models.

I have a feeling this will enable a new wave of scalable test-time compute methods. Watch this space closely.

I've just started to experiment with this and am already seeing really good results. I need to explore and figure out a way to benchmark it. I will share more once I have more results. 

This is an insane unlock for long-horizon agents. 

You heard it here first. And you can expect to see more harnesses embracing this new pattern.

Full guide dropping in the next couple of days.
[->] I also recognize that this might not make sense to many people, especially those using the out-of-the-box /goal functionality in Codex and Claude Code. This might make more sense if you have a custom agent harness like mine.
[->] I encourage you to understand the basics of the /goal feature in your favorite coding harness and explore whether you can integrate Jev or customize the harness to enable it. I am doing this with Pi to showcase the ideas, since my custom harness isn't public. More to share soon.
[->] This is a good question that deserves highlighting. My response: 

"Great question. For now, I have it when the agent claims it's done. Probably needed to be clearer in the visual. But actually, I think it could be interesting to inject a check after a couple of steps, given how affordable it is (something I am curious to test)."

https://t.co/UcFqgKSEgi
[->] I also realize that this is the most boring use case for Jev. All the flashy, unrealistic demos you see on X will never make it into production, so I wrote this to encourage deeper exploration that may not maximize engagement on X but will elevate results with your harness.
[->] Now we need a good benchmark to measure this. But I wouldn’t be surprised if I started to see this idea adopted into the popular harnesses in the coming weeks. Which would start a wave of community focused and shareable verifiers. Which could decentralise, offer transparency, and overall elevate evaluation and verification standards across the field.
LINKS: https://x.com/petersykim/status/2101455618267640318?s=20
--
