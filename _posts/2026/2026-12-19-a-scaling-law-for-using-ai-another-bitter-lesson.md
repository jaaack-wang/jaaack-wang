---
layout: post
title: "A Scaling Law for Using AI — Another Bitter Lesson"
approx_date: "2026-12-19"
tags: [AI]
lang: en
is_translation: false
pair_id: 2026-12-19-a-scaling-law-for-using-ai-another-bitter-lesson
---

Over the past few years, I’ve observed a scaling law of LLM use. The earlier people embraced LLMs and the more aggressively they used them, the more they seem to have benefited from each successive generation of models.

I wish I could say I was one of those people. In fact, I’ve found myself a few steps behind twice, first as an LLM researcher and later as an LLM user.

In January 2022, I tuned in to a talk Jason Wei gave at Stanford about his paper [Finetuned Language Models Are Zero-Shot Learners](https://arxiv.org/abs/2109.01652). Yet it wasn’t until January 2024, two years later, that I started doing research on LLMs. My first research project, on multi-problem evaluation, resulted in [two](https://aclanthology.org/2025.insights-1.12/) [papers](https://aclanthology.org/2025.gem-1.14/) with around 30 citations combined (as of this writing). A paper exploring a related idea, [batch prompting](https://arxiv.org/abs/2301.08721), appeared a year before I started and now has nearly 200 citations.

People often joke that the earlier you published a paper on LLMs, the more citations you got. What this joke overlooks, I think, is the foresight it took to pursue certain research directions when language models were still relatively unimpressive.

Three papers that stand out to me are [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (January 2020), [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) (January 2022), and [ReAct](https://arxiv.org/abs/2210.03629) (October 2022). They helped lay the foundations for three of the most consequential developments in AI in recent years — general-purpose LLMs, reasoning models, and tool-using agents. All three reflected an early conviction that there was much more to language models than their capabilities at the time might have suggested.

A similar conviction seems to have paid off for people using LLMs. Just as early LLM researchers explored what could be achieved by scaling language models, some of the most successful AI users have been exploring what could be achieved by scaling their use of these models.

Consider Peter Steinberger, who spent much of 2025 experimenting with AI-assisted software development, often running multiple coding agents in parallel. One of his personal projects eventually became [OpenClaw](https://github.com/openclaw/openclaw), and he is now leading the development of personal agents at OpenAI. Perhaps more remarkably, he made 561,601 [GitHub contributions](https://github.com/steipete/#github-activity) over the past year, averaging over 46,800 per month.

[![Peter Steinberger’s GitHub contribution graph showing 561,601 contributions over the past year](/images/steipete-github-contributions-2026-12.png)](https://github.com/steipete/#github-activity)

His way of working may seem extreme, but even within OpenAI, median AI output token usage among active researchers [increased 56-fold](https://openai.com/index/how-agents-are-transforming-work/) in just seven months, from November 2025 to June 2026. Today, I find it increasingly difficult to imagine people writing all their code by hand, especially in industry.

I find Peter’s story particularly humbling because I seem to have made much the same mistake twice. I started following OpenClaw when it had just over 20,000 GitHub stars, but it wasn’t until this May that I started using coding agents extensively, largely under the pressure of deadlines. By September, using them had become part of my everyday life, well beyond my work and my research, and I found myself increasingly curious about what else I could do with them.

Knowing about a technology early and seriously putting it to work are two very different things.

What interests me about people like Peter is how much more they get done with AI and, perhaps more importantly, how much more they become willing to attempt. The more extensively we use AI, the more we discover what we can do with it, which in turn gives us new ideas about what to do next.

Many people believe that taste becomes increasingly important as AI makes execution cheaper. I largely agree. *My own conviction, however, is that for most of us, knowing what we want to do (or need to do) and actually doing it matters even more.* After all, much of our taste and expertise develops in the process of doing things, often rather poorly at first.

Even if language models were to stop improving tomorrow, I think most of us would still be discovering new uses for [everyday AI](https://www.zhengxiang-wang.me/blogs/2026/11/to-make-ai-work-for-everyone-help-everyone-work-with-ai/) years from now. In retrospect, I suspect many of us have missed more opportunities by being too conservative about what we could do with AI than by being overly ambitious about it.

The bitter lesson for me is how much easier it has been to appreciate the benefits of scaling language models than to appreciate the benefits of scaling my own use of them. Still, better late than never.
