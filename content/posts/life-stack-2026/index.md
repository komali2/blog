---
title: "Life Stack 2026"
date: 2026-12-01T15:04:58+08:00
draft: true
categories: [info]
tags: [open-source, work, adhd, ai, personal-knowledge-management]
description:
  My yearly roundup of all the tools and processes I use in my life and work.
---

I made this post [last year](/posts/my-new-life-stack), and found it very fun to
write. I get to reflect on the tools I've been using, and how my processes have
changed year to year and within the year. I think I'll make this a yearly habit,
to see over time how, for example, my software development process changes,
especially as we enter AI era.

On that note, it's remarkable to read last year's post touching just a bit on
the various in-IDE LLM experiments I'd been running, since this year I've hardly
hand-written any code at all! All my fiddling with Emacs and Vim to speed up the
development process as much as possible, rendered basically moot by the new
world of agentic programming. Well, not entirely, I still frequently hop through
the code in nvim, and view diffs either there or in magit.

## Computing

### Hardware

Nothing changed other than a display upgrade on the Framework 13 AMD to have
higher brightness. Still also on a PC with AMD processor and a 5090 GPU. I have,
however, actually made use of the thing now, by experimenting quite a bit with
local LLMs, detailed more below.

Most of the work I do happens on the PC, with agent state persisted and accessed
remotely from my phone and laptop through [Paseo](https://paseo.sh/).

I'm still using the ZSA Voyager, however I'm a bit grumpy they released a
wireless model despite the CEO vehemently defending the choice to make the
original wired because "wireless sucks."

I acquired a ClockworkPi Uconsole, with an antenna array addon, to do some
experimentation with mesh networks and SDR this year. I met some really cool
people in that space here in Taiwan, and now I also carry around a card-sized
meshtastic node, collecting nodes from around the world.

Still on Android. Found a Sony phone with a headphone jack and SD card. I
somehow still manage to keep both even in 2026! Being on Android has been quite
nice this year, as I've been making a lot of FOSS Android apps, even getting one
[deployed on F-Droid](https://f-droid.org/en/packages/dev.co508.soundboard/).

### Operating System

Still on Manjaro for everything but the homelab and the NAS, which run Ubuntu
and TrueNas, respectively. Still also on Hyprland for both. It's a relief to
have been able to maintain an OS and display manager on my computers for an
entire year. Lets me focus on other things. Removed one more source of
procrastination!

### IDE

Lots of changes here! A quarter of the way through the year I got really into
Emacs again briefly, creating a ton of new org-mode config by leveraging LLMs to
iterate on configs. I had a pretty sweet setup for TODO management, journaling,
and notes, including keeping my
[reflection questions journaling process](/posts/my-new-life-stack#journal)
going for quite a few months into the year, simplifying it over time to less
questions. However, I realized a lot of my tooling was creating busywork for me,
taking too much of my time day to day, and wasn't really useful for quick
referencing, especially from a phone. I even had an auto-deploy-to-web pipeline
going on my org-mode TODOs to try to facilitate remote viewing, but in the end I
had to recognize that the tool just wasn't good.

So, Emacs abandoned again, in favor of nvim running
[lazyvim](https://www.lazyvim.org/). However, my most common typed-in
environment now, outside of blog posting, is Paseo, see below for more details.
The long and short of it is though that I just don't need much in the way of an
IDE anymore. If anything I may start setting up better prose tooling for nvim,
because that's what I mostly write now.

### AI Tooling

Other than Task Management and Journaling, this had the most changes, as I kept
up with the advancements in LLMs.

I briefly experimented with completion frameworks in Emacs and Nvim, including
[99](https://github.com/ThePrimeagen/99) by the programming Youtuber
ThePrimeagen, however I abandoned that around the same time he did, at the
beginning of the year. I still have an interest in exploring the model of in-IDE
generation in certain parts of the file while I work on others; if next year I
find myself working on a very large project that I couldn't just vibe code on,
this is something I'll revisit.

My primary AI tool is [Paseo](https://paseo.sh/), which is a
harness-for-harnesses that lets me leave a session running on my PC at home,
organizing whatever other harnesses and providers I want under a single UI. I
have it wired into Claude Code and OpenCode, with OpenCode being connected to
OpenAI, Kimi, DeepSeek, and OpenCode Go (which I'll probably cancel soon as its
token budget is stupid low).

I'll usually access Paseo from a keyboard since I strongly believe that writing
to AIs is better than verbally speaking to them. Sometimes, I'll access it from
a phone, usually to just quickly respond to an agent question on an ongoing
task. I have workflows set up that leverage either OpenAI's Sol or Anthropic's
Opus as orchestrator and architect, who then spin up workhorse subagents that
are either OpenAI's Luna, Anthropic's Sonnet, or a top-line Kimi or DeepSeek
offering. For very dumb tasks, it will spin up a Qwen local model.

For memory, I use [mnemon](https://github.com/mnemon-dev/mnemon).

To get around LLMs complaining that a task is not aligned, I usually convince
Kimi or DeepSeek to do some portion of the thing, then open up a Claude or
OpenAI session, point it at the Paseo chat, and say something like "we ran out
of tokens, please continue."

I set up a [journal-ocr](https://github.com/508-dev/journal-ocr) system that
leverages several local models to OCR and check eachother's OCR on my written
journals. Either this month or early next year, this will get incorporated into
my `ingest` workflow, detailed more under [journal](#journal).

I set up
[ComfyUI with a pixel art LORA](https://github.com/508-dev/coze-room/blob/main/docs/design.md#art)
and SDXL to experiment a bit with asset generation, however I found this not all
that powerful for generating actually useful assets such as animation frames or
layered entities. I'm still fiddling with it for fun, but my intention is more
to use it to set templates that I later go over by hand, or hire someone else to
do so, since I'm strongly averse to shipping AI generated art, music, or prose.
