---
title: "Please stop letting Claude say “I”"
description: "I work on OpenMRS, an open-source medical records system used by health facilities around the world. Like most open-source projects right…"
image: /assets/img/thoughts/please-stop-letting-claude-say-i/01.webp
---

![](/assets/img/thoughts/please-stop-letting-claude-say-i/01.webp)

I work on [OpenMRS](http://openmrs.org/), an open-source medical records system used by health facilities around the world. Like most open-source projects right now, we’re seeing a lot more AI agents in our day-to-day work. People use Claude Code and similar tools to write code, run tests, open PRs, and review each other’s changes. I use them too, and they’ve been great.

But there’s one thing that’s been bugging me, and it’s about code review.

**Agents talk like they’re you**

Agents write in the first person. When an agent posts a review comment or PR update straight from someone’s GitHub account, it comes out as “I tested this locally and it works” or “I verified the edge cases.”

Say someone comments “I tested this locally and everything works.” Maybe Claude ran the tests and they passed. Maybe it only managed to start the app. Maybe nobody checked beyond what Claude reported. I have no way of knowing.

Nobody’s lying here. That’s just how agents write. But it means you can’t tell who’s actually talking: the person whose name is on the comment, or their agent.

**Why this matters more in open source**

Open-source projects run on trust. We don’t have managers checking every change. We rely on reviewers actually reviewing, and on people standing behind what they post.

It matters even more for newer contributors. If you’re new and a comment on your PR comes from a senior dev and sounds confident and first-hand, you’re probably not going to argue with it. You might spend hours changing your code to address feedback that nobody actually thought through. That’s not a great experience, and it’s not fair either.

In a project like OpenMRS, where the software ends up in clinics and hospitals, “it was tested” should mean what it says.

**What I’m proposing**

Nothing heavy. More like basic etiquette:

- If Claude (or whatever robot intern you’ve got) tested it, just say so. No need to say “I tested” when you didn’t.
- Own the post. If you’ve read it, checked it, and “stand by it”, then it’s your comment, not the agent’s. Post away. like anything else you’d write.
- If the agent is auto-posting unreviewed stuff, just make it super obvious.

This isn’t about trying to police AI use or force people to cite their tools. I just want to know if I’m talking to a person or their bot.

**Making it the default**

The easiest way to make this happen is to not rely on people remembering. Most coding agents read instruction files from the repo they’re working in, like `AGENTS.md` or `CLAUDE.md`. A few lines there can change how they write by default:

```
## Posting to GitHubWhen writing PR descriptions, comments, or reviews that will be postedwithout the human rewriting them:- Start with: "🤖 Agent-generated, posted by @<operator>. Not reviewed by the operator unless stated."- Never write "I tested" or "I verified". Say what the agent ran and what it observed.- State explicitly what was not tested.
```

It’s not enforcement, since anyone can override it. But a lot of the problem is just default output that nobody bothered to edit, and defaults are where you get the most change for the least effort.

Longer term… I think it’d be good for agents acting on their own to use dedicated bot identities, the way many projects already run AI review tools under clearly labeled bot accounts. But a simple disclosure is a good place to start.

**What do you think?**

I’ve started a [discussion about this in the OpenMRS community](https://talk.openmrs.org/t/ai-agents-posting-as-us-should-we-set-some-etiquette/50220), but I’m curious how other projects are handling it. Have you run into this? Does “if you didn’t review it, don’t let it speak as you” seem like the right line? Is there a better way to do it?

AI agents are only going to get more capable and more autonomous. Being clear about who’s talking seems like one of the easier things to get right early.
