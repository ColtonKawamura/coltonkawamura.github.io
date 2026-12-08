---
layout: post
title: "Hashimoto's Whiteboard Defense - For Computational Physics"
date: 2026-12-08
description: Why research software needs to be understood at the level of its physics, and why reading the code is necessary but not sufficient
tags: computational physics AI research software verification
categories: research
---

> "The "whiteboard defense:" I should be able to pull you aside at any moment and ask you to explain any customer-facing system you've shipped. You should be able to clearly explain how it works and defend the decisions you made. This is my benchmark for responsible AI usage.
>
> I don't expect line-level familiarity with the code. I don't care if you remember the exact function name or implementation detail. You may not even know it. I don't care.
>
> But if I ask "why did you do X instead of Y?", "what happens if this actor behaves maliciously?", "what data structure did you use here and why?", or "where does this fail?" you should be able to answer confidently.
>
> For PoCs, demos, experiments, whatever: I don't care. Generate 100% of it and understand none of it. Speed over quality every time in those specific scenarios.
>
> But if you're shipping customer-facing work, you can't be shipping things you don't understand at a high level.
>
> — Mitchell Hashimoto, [on X](https://x.com/mitchellh/status/2100249348345057389)

Hashimoto's standard was written for software engineers, and it's a very useful perspective in that industry. But for software developed for research, we need to be stricter: we need to understand the physical implications of the code, and to do that, we need to consider and verify each line we write, change, or accept from an AI tool. Nobody has to memorize the code, but every edit has to have been checked. Reading is necessary but not enough. We also have to verify the code against analytic limits, conservation laws, and published benchmarks, because code that looks correct can still solve the wrong equations.

I agree that prototyping and initial development or concept work can be fast and loose, as Hashimoto says, but our version of "prod" needs additional rigor in the implementation (algorithms, data structures, and so on) that many SaaS products can overlook or fix later.

At a general level, there are two different branches of using AI for scientific research. The first says: this problem is too hard to figure out analytically, and the mechanism is not the goal, so we'll use ML to predict the answer and validate the predictions. AlphaFold is the well-known example, and it has been tested extensively against experimental structures. The second says: I want to understand the deep physical principles behind this phenomenon. This post is about the second approach.

Currently, research culminates in an interaction with other people: a peer review for a journal article, a conference presentation, a PhD defense. In each of these, until this end-state changes, the expectation is that you are an expert on your topic. You should be able to defend why you chose your models, where your assumptions break down, how far your results extend, how they relate to established results in the field, and what you checked to support each of those answers. This aligns well with Hashimoto's approach.

However, computational physics can differ from much of software engineering in one important way: we care as much about how an algorithm is implemented as about the result it produces. In industry, a wrong line usually shows up as a visible failure: the button either works or it doesn't. In research, we often don't know what the result should be, so a wrong line can run fine and still produce numbers. A single line of simulation code can have large physical consequences. Take periodic boundary conditions. If a particle that exits through the top of the box re-enters from the top instead of the bottom, the simulation still runs and still produces numbers. Those numbers can look plausible enough to slip through unless you know what the correct behavior should look like. A bug like this is easy to test for. The harder errors are subtle ones, such as a wrong prefactor, a sign convention, or a unit mismatch, that produce plausible-looking results.

![Left: correct periodic wrap. Right: incorrect periodic wrap, on a dark background.]({{ '/assets/img/blog/hashimoto-whiteboard-defense/periodic_side_by_side_dark.gif' | relative_url }})

_Left: correct periodic wrap. The disk leaves through the top and re-enters at the bottom. Right: incorrect periodic wrap. The disk leaves through the top and re-enters from the top, where it should come back in from the bottom. This is a deliberately obvious bug chosen to make the picture clear, not a typical failure. It is a driven demo: one disk moved in a straight line through SoftPack's periodic wrap and renderer, not a full packing run._

Given the current end-state requirements of our field, I see a fairly narrow path for doing research with AI: using it as a tool that we cannot trust blindly. **This means we will not move as fast as industry, and that is OK.** We have to check and verify all of its work to make sure no code or math discrepancies show up as unphysical results. That doesn't mean we can't have it write code for us, but if you are the one developing the code, you had better have considered and verified the physical implications of every line that affects the physics you are claiming, whether you wrote it or accepted it from an AI tool.

That's why I believe well-established, maintained codebases such as [LAMMPS](https://www.lammps.org/) and [SoftPack](https://github.com/ColtonKawamura/SoftPack) matter. When a community agrees that a codebase or algorithm implementation is accepted, people can build on it instead of re-deriving it from scratch, and spend their effort pushing our understanding of the physical world forward. That acceptance has to be scoped, though. A code is accepted for a particular model and regime, backed by validation against a known result, not because it is popular or actively maintained. Established codes have bugs too.

All that being said, this is my version of Hashimoto's whiteboard defense as it applies to scientific software:

> The "whiteboard defense": I should be able to pull you aside at any moment and ask you about any result you are publishing. You should be able to clearly explain how it works, defend the decisions you made with evidence, and tell me what you checked.
>
> I don't expect you to remember every line of code on the spot. I do expect that at every step, from development through publication, you have considered each line you wrote, changed, or accepted from an AI tool, and verified its implications for the physics. If I ask about a line, you should be able to say what you checked and how, even if you need to look up the details to answer.
>
> If I ask "why did you do X instead of Y?", "how does this line affect the physics?", or "where does this fail?" you should be able to answer with confidence, backed by what you checked.
>
> For benchmarked prototypes, concepts, whatever: I don't care. Generate 100% of it and understand none of it. Speed over quality every time in those specific scenarios. A benchmarked prototype that produces a number you publish is not exempt.
>
> But if you're shipping results that will be used for publication, you need to understand them at an expert level, meaning you can check the physics yourself.

---

_Disclaimer: The views expressed in this post are my own. They do not represent the views of my employer, my research institution, or any of their affiliates, collaborators, or sponsors._
