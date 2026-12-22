---
layout: post
title: "Building a Harness with Agents: Inside Our New Development Workflow"
description: "We're building an agent with agents. Here's how our workflow changed from ideation through delivery, and how we're blending roles along the way."
date: 2026-11-17
---

![Cover image: Ralph the dog on a wooded trail in Cape Chignecto](/assets/img/covers/building-a-harness-with-agents.jpg)

<div class="figure-caption">Ralph in Cape Chignecto</div>

Seven weeks ago, this was one engineer and a proof of concept on a branch. Today, a small cross-functional group has built an AI harness that operates online and offline. It has more than 30 tools across the technician’s day. We expect our first design partner to pick it up at about week eleven. That’s a tad faster than our usual enterprise pace for something that pushes the edge of what’s possible on a phone, and I’m having a blast.

The product will get its own post when it’s ready. This one is about how we’re building it. We’re building an agent with agents, and I’m going deep on agentic development from both sides: the harness around our agent (the tools, skills, evals and runtime that hold it together) and the agents that help us build it. With an experimental mindset, we’ve changed our workflow from ideation through delivery to the customer, and I think it’s the reason we’re moving this fast. Here’s what’s working for us, and how we’re blending roles while respecting subject matter expertise.

## 1. It Starts with Vision and Requirements

We've had a high-level product brief and detailed PRD from our PM, which has been the foundation of everything. We spent a few days together remotely to reach a shared understanding of the vision, what we want to build, and for whom.

What we've found truly effective is taking that PRD, breaking it into medium-sized projects, and reconstituting a micro-PRD just for that piece of functionality. I blow it out with details for completeness, including non-functional requirements like performance, reliability, and security.

**The Workflow:** I take the project subset from the original PRD and our vision notes, and I just talk to Claude. I give it everything I know about this particular project, the things I don't know, the messy ideas, and a stream of consciousness (I usually talk for 5-10 minutes). It's a lot of dense, rich context, and Claude handles it beautifully. From there, we generate a project-level PRD that I review and fine-tune.

## 2. Design, Then a Plan

If the UX has been prototyped ahead of time, I give that to Claude. If not, I use Claude Design. I feed it screenshots of what the app already looks like and how it behaves, provide the project-level PRD, and ask for a couple of versions of the feature. What comes back is usually about 80% of the way there. I iterate on it, and then extract the HTML or images.

Now I have the design and the requirements, which I hand back to Claude to build a technical design for the project. **This is the step I review most carefully.** I massage it, make edits, and ask for adversarial reviews. I want absolute clarity here, because everything after this step runs on that plan, mostly autonomously.

Once I'm happy, Claude writes detailed user stories, plans the work to run as parallel as possible, and builds it on a branch.

> **Capturing ADRs:** The decisions from that review become Architecture Decision Records (ADRs). In my AGENTS.md, I ask Claude Code to record the architectural decisions I make. This creates an automated record of what we decided and why. I've already seen Claude flag that a new change might undo a decision I made three weeks ago. Recorded decisions carry much more weight than simply saying, "there's some slop code here, I'll just change it."

![Diagram: How a feature gets built. A nine-step loop from epic-sized PRD, design, development plan, stories and build, and play with it, through bite-sized PRs, daily build, feedback and traces, and backlog, then back to the next epic.](/assets/img/building-a-harness/how-a-feature-gets-built.png)

## 3. Coding with Claude (In Parallel)

Typically, I run one Claude session as a project lead, and 4 to 5 Claude agents as engineers working in parallel - one per piece of work.

Each agent writes its code, runs the full build and tests, and gets a *separate* Claude reviewer to check its work before anything reaches me. I approve and merge every change myself (depth of review depends on risk), and nothing ships with a failing build. I also spend time on our testing strategy to ensure we have the right suite of tests.

**Current Capacity:** On my laptop, I can keep about 8 to 10 agents active at once, with about 3 able to build and test simultaneously. The only limits right now are computing power and storage.

![Diagram: How I'm working with Claude. One Claude session leads, five agents build in parallel, each change gets a separate Claude reviewer, then Andrew approves and merges to main.](/assets/img/building-a-harness/how-im-working-with-claude.png)

## 4. The Human Vibe Check

Because we're building a mobile app, once a feature is built, I jump into the app. I use it exactly as our target customer would, using synthetic but realistic data.

I'm making sure it feels right. It's a vibe check. *Does the experience make you feel something?* An LLM can't tell you that. When you spin something up for the first time, you find issues. A flow of events isn't quite right, or you realize an experience could be much better.

This is a hard practice to teach. Folks who are product-minded do a lot of high-judgment iteration here. They aren't trying to get it perfect immediately; they're trying to get it to 80%+.

Then, I have Claude break the project branch into bite-sized, clean, reviewable PRs. We merge to main and cut a daily build so anybody on the team (or design partners) can pick up the TestFlight build and play with it.

## 5. Big Changes Early, Refine Later

We are building a sizable on-device subsystem. The connection to the main application is intentionally small, so our approach has been to make large, dramatic changes early to set up the foundation.

We move quickly to pull the foundation together with a "steel thread". One thin, end-to-end slice of the experience so we can see that things are actually working.

Then, we run progressive passes:

- A security review
- Modularization
- An architecture review looking for flaws in design patterns or leaky abstractions

Each pass takes code that has the right shape (but plenty of flaws) and moves it closer to something we'd ship. This is a shift from traditional enterprise development. Here, you have to be okay with code not being perfect early on, knowing these automated and human passes will refine it to production quality. And of course, you **never** lower the quality bar for GA.

## 6. Modules You Can Firewall

We initially started with the agent code as folders inside the main app. Build times, test loops, and eval runs were all too slow.

So, we modularized it. The agent can now be hoisted out of the app and reused elsewhere. Evals run fast. The goal is to refine and firewall these modules so they act like an extremely well-tested microservice. You care less about what's inside and more about ensuring the inputs and outputs are rock solid.

## 7. Blending Roles to Raise the Ceiling

Agentic development is changing where each function contributes in the codebase:

- **UX / Design:** Our UX lead can now take the 80%-done UI scaffolding an engineer generated and instantly refine the view layer. Because we modularized the agent's UI, he can iterate inside Swift previews, seeing his changes instantaneously. UX is adding the animations and polish we used to leave on the cutting room floor.
- **Product Management:** A lot of metadata drives the agent. PMs are directly modifying instructions, skills, and tools in the codebase. PMs can now spend massive amounts of time building the right eval sets so we can "hill climb" to an agent that passes at the level customers actually need.

We believe everyone needs to be amazing at their core role first. The UX person must deliver great UX; the PM must talk to customers and steer the pilot. But AI allows an engineer with good product sense, or a PM with logical reasoning, to blend across these roles and push the product forward in a tight loop.

How is your team using AI to blend engineering, UX, and PM roles right now? I'd love to hear what's working for you in the comments
