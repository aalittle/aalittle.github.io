---
layout: post
title: "The Test Suite Will Save Us: Why Quality Engineering Matters More Than Ever in the Age of AI"
description: "The practices that saved us from human error will save us from AI-generated code. Four things my team is focused on to make that real."
date: 2026-02-12
---

![Cover image: a person standing in front of the General Sherman tree in Sequoia National Park](/assets/img/covers/the-test-suite-will-save-us.jpg)

<div class="figure-caption">General Sherman - Sequoia National Park</div>

## The genie is out of the bottle

When you have models as powerful as Opus and tools as capable as Claude Code, the code that comes out is often so good that writing it yourself feels wasteful. So you don't. You use the tool. You push forward.

But AI makes mistakes. Poor architectural choices. Bugs in the output. And when those mistakes ship to production, customers pay the price.

The thing is, we already know how to protect ourselves. The same practices that saved us from human error will save us from AI-generated code.

## Testing is still the answer

If your tests stress the system properly, if your code review keeps the architecture healthy, and if your functional requirements are passing, then you can fix any issues that creep in. Teams that already do this well are in a fortunate place. They can keep moving fast with AI assistance because their quality gates are solid.

The challenge is that many teams still rely on heavy human oversight to get quality right. Now feels like the right time to close those gaps.

## What we're doing about it

My team is rethinking our approach to quality in the age of AI. A few things we're focused on:

1. **Treating test plans like code.** We review test plans with the same rigor we review implementation. Tests are high-value artifacts that define what great looks like. Human review is critical.
2. **Building a system of record for tests.** Not unit tests, but integration, E2E, performance, and stress tests. As AI tools evolve and frameworks change, we want a repository of well-written tests that can be regenerated for new architectures.
3. **Codifying standards.** We're documenting what great looks like for observability, accessibility, compliance, and performance. When AI knows the standards, it can generate better tests and better code.
4. **Simplifying test infrastructure.** We're making it easy for engineers (and AI) to add any type of test. Simple structures. Clear patterns. Easy review and maintenance.

The innovation happening in quality tooling right now is real. We're betting that teams who invest here will be the ones who can move fastest later.

## The cost of development approaches zero

Cursor recently shared a story about building a working web browser in one week. If the cost to write code against a specification approaches zero, then rebuilding an application becomes trivial. The catch: you need comprehensive tests. You need clear requirements. You need to know what great looks like.

Without those, you're just generating code faster. With them, you're building products faster.

## What this means

Quality engineering isn't slowing you down. It's the only thing that will let you go fast safely. The teams that invest in testing infrastructure now will be the ones accelerating with AI tools later.

*What are you seeing in your teams? Are your quality practices keeping pace with your AI adoption?*
