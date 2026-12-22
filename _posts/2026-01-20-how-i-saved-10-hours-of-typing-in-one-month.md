---
layout: post
title: "How I Saved 10 Hours of Typing in One Month (And Why I'm Not Going Back)"
description: "Twenty years after IBM ViaVoice let me down, voice computing works. My setup, the numbers, and why this is AI clean-up rather than AI writing."
date: 2026-01-20
---

![Cover image: Ralph the dog on a wooded trail in Cape Chignecto, Nova Scotia](/assets/img/covers/how-i-saved-10-hours-of-typing-in-one-month.jpg)

<div class="figure-caption">Ralph in Cape Chignecto, Nova Scotia.</div>

My father and I were excited when we traded in our old IBM desktop for something powerful enough to run **IBM ViaVoice**. This was the early 2000s. The promise was simple: talk to your computer instead of typing.

We pushed that software hard. We trained it on our voices. We practiced. We believed this was the future.

**It wasn't ready.**

The accuracy was frustrating. It didn’t have a great way of handling punctuation. Every sentence needed manual correction. We spent more time fixing errors than we saved by speaking. Eventually, we gave up.

I went back to typing for the next two decades.

## Trying Again

Eight months ago, I decided to try voice computing again.

I was starting to use **Cursor** for coding. I found typing out lengthy prompts to be laborious, but I noticed that even when I was sloppy with my typing, Cursor still understood my intent. That got me thinking: *Is it finally time for voice again?*

I started with the built-in Mac dictation. I wanted something privacy-first and integrated with the operating system.

It fell short. The accuracy wasn't high enough, and the configurability wasn't there. So I tried a few different applications. I landed on **MacWhisper** because it runs entirely on my Mac. No audio is sent to the cloud. Privacy-first was a non-negotiable requirement.

## The Numbers

One month in, I checked my stats:

- **Time saved:** 10 hours of typing.
- **Volume:** 25,000 words spoken (that's 125,000 keypresses saved).
- **Starting Speed:** 134 words per minute.

Four months later, I was clocking over **200 words per minute.**

I'm not going back.

## The Authenticity Gap

There is a critical distinction to make here: **This isn't AI generation; it's AI clean-up.**

When people hear "AI writing," they usually assume you are prompting a model to "write an email about project status." That’s not what I’m doing.

In this workflow, I am not handing off the thinking. I am dictating the specific update, the nuance, and the tone. The AI simply removes the stutters, fixes the grammar, and formats it.

**My workflow:** I speak into an LLM prompt: *"Help me clean up this Slack message to my team."* Then I talk. The LLM does lightweight editing. I review and send.

The result is that I remain the authentic author of my words. The AI is just the editor.

**Note:** The middle step matters. You *must* review the output. I've shipped messages where the AI changed my meaning slightly and I didn't catch it. That erodes trust fast. Your words are still your responsibility.

## My Setup

For those interested in the technical stack:

1. **MacWhisper** with the **WhisperKit Large V3 Turbo** model running ***locally***.
2. **Push-to-talk mode** (Option+Z). Hold, speak, release.
3. **Auto-punctuation** and spelling correction enabled.
4. **Speakers mute** during dictation to prevent feedback loops.

I've tested several models, including Parakeet V3 and Large V2. The V3 Turbo hits the right balance of speed and accuracy.

## Beyond Productivity

I'm a VP of Engineering at **Salesforce**, leading Field Service Mobile. We're building AI-powered voice features for field technicians.

These are workers on job sites, wearing gloves, holding tools. For them, voice isn't a productivity hack - it's the only practical input method.

Using voice-first workflows myself has changed how I think about what we're building. The gap between a "demo" and "real life" shrinks when you live with the technology daily.

## The Unexpected Benefit

Speaking thoughts out loud forces clarity in a way typing doesn't. When you have to say something coherently in real time, you organize your thinking differently. It has made me a better communicator in meetings, too. The practice carries over.

## Try It

If you work from home even a few days a week, you have the environment to experiment. You can speak freely without disturbing an open office (though I admit, I sometimes talk to my computer in hushed tones at the office).

The tools are accessible. MacWhisper is a one-time fee. The models run locally. The LLM cleanup can happen in Claude, ChatGPT, or whatever you already use.

Twenty years ago, voice computing couldn't deliver. The models weren't good enough. The correction loop was too painful.

Now, it works.
