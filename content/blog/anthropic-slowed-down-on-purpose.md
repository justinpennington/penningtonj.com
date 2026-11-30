---
title: "Anthropic Just Slowed Down on Purpose. Your AI Rollout Should Have a Brake Too."
date: "2026-11-30"
excerpt: "Anthropic delayed training its next model by at least six weeks and set a 14-day waiting period on new frontier models. Here's what operators should take from it."
---

The top AI story in my feed this morning is a company choosing to go slower.

In a new essay published Monday, Anthropic CEO Dario Amodei said the company delayed pretraining of its next model by at least six weeks, from November to January. The reason, in his words, was to give it time "to improve the security guarding its model weights and the quality of its alignment." He wrote that the delay "was not due to any safety or security incidents," and Reuters reports the company will extend it if it isn't satisfied with its progress by January.

The essay lists other steps. Anthropic says it recently paused the general release of new frontier models until its misuse classifiers improve, and delayed full internal deployment of one model. It has moved dozens of technical employees from its core model teams to alignment, security and safeguards work, and is moving over 100 more. And as an experiment, for the first 14 days after training a model that advances the frontier, it won't use that model for research aimed at improving future models.

One line stood out to me. Anthropic says it has found and fixed over 18,000 security issues in its own internal systems, and that this "is in fact representative of what AI-driven vulnerability discovery is finding across the industry."

## Why it matters for operators

Most of the coverage will be about AI policy. Amodei also proposed five principles for frontier AI legislation, and that debate is worth following. But there are two practical lessons here for anyone running a 10-person or 200-person business.

First, model roadmaps slip. One of the leading labs just pushed its own schedule back on purpose. If your plan depends on a better model showing up next quarter, you're building on a date nobody controls. Build on what the current tools can do reliably today.

Second, the 18,000 number is a warning about everyone's software, not just Anthropic's. AI is getting good at finding weaknesses, and attackers have the same tools. The apps holding your customer records, quotes and payments are being looked at harder than they were a year ago.

## My take

The useful idea in this essay is the waiting period. A lab that builds the most capable models in the world decided a new one doesn't get to touch its most sensitive work for two weeks. Most businesses give a new AI tool full access on day one.

A few things worth borrowing:

- **Give new tools a waiting period.** Run a new AI tool or automation on low-risk work first. Widen its access after it has shown you what it does on your real records.
- **Move people to safeguards, not just features.** If someone on your team owns AI rollout, someone should also own reviewing what those tools can reach and what they changed.
- **Assume your systems will be scanned.** Patch what faces the internet, turn on multi-factor sign-in, and ask your vendors how they're using AI to find and fix their own issues.
- **Don't wait for the next model.** The gains most businesses are missing come from connecting the systems they already have, not from a release date.

That's how we deploy at Infraxio. In IFX Hub and the custom systems we build, new automation starts with narrow permissions and a log of what it did, and it earns wider access over time. Anything that commits money or speaks for the business waits for a person.

Going slower on purpose isn't the opposite of moving fast. It's how you keep moving after the first mistake.

## Sources

- [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) (Dario Amodei, Nov 30, 2026)
- [Anthropic CEO reveals training delay, calls for AI guardrails in new essay](https://www.axios.com/2026/11/30/amodei-new-essay-pacing-ai-delay) (Axios)
- [Anthropic delays next-generation AI model training by six weeks, citing safety](https://www.investing.com/news/stock-market-news/anthropic-delays-nextgeneration-ai-model-training-by-six-weeks-citing-safety-5056105) (Investing.com / Reuters)
- [Anthropic CEO Amodei outlines plan to put 'speed limit' on AI improving itself](https://www.channelnewsasia.com/business/anthropic-ceo-amodei-outlines-plan-put-speed-limit-ai-improving-itself-6593136) (Reuters, via CNA)
- [Anthropic delays next model launch to improve safety and security](https://x.com/FT/status/2127407356493381803) (Financial Times on X)
