---
title: "Life Stack 2026"
date: 2026-12-01T15:04:58+08:00
draft: false
categories: [info]
tags: [open-source, work, adhd, ai, personal-knowledge-management]
description:
  My yearly roundup of all the tools and processes I use in my life and work.
---

<!--toc:start-->

- [Computing](#computing)
  - [Hardware](#hardware)
  - [Operating System](#operating-system)
  - [IDE](#ide)
  - [AI Tooling](#ai-tooling)
  - [Other Software](#other-software)
- [Organization](#organization)
  - [Journaling and Note-Taking](#journaling-and-note-taking)
  - [Task Management](#task-management)
- [Life](#life)
  - [Location](#location)
  - [Social Media](#social-media)
  - [Philosophy](#philosophy)
  <!--toc:end-->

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
Emacs again briefly, creating a ton of new org-mode config by leveraging LLMs. I
had a pretty sweet setup for TODO management, journaling, and notes, including
keeping my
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

Lately I've been using Paseo through my own fork of
[paseo.nvim](https://github.com/508-dev/paseo.nvim), building upon the work of
milindmadhukar. It's been very nice to stay within an IDE again, and there's
good functionality for selecting hunks of code and working deeply within a
specific codebase.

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

For local model hosting, I use ollama.

### Other Software

A lot of the homelab software I mentioned last year I still run, however I've
upgraded a few processes.

First, my music flow now includes [slskd](https://github.com/slskd/slskd), a
client for the Soulseek network that allows for remote control. That's then
driven by [SoulSync](https://github.com/Nezreka/SoulSync), a program that
functions much like the various \*arr software, insomuch as it tracks gaps in my
music library, as well as watches for new releases. This is all organized via
[Beets](https://beets.io/).

On my phone, I use [Substreamer](https://substreamer.org/) to stream music from
my Navidrome library. On PC, I use [Feishin](https://feishin.net/).

The self hosted ebook library has changed significantly the last year, with
Readarr shutting down. I tried LazyLibrarian for a while but found it to be
buggy and basically useless. Now, I'm quite happy with my setup:
[Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated)
handles ingesting and organizing new books sent in via
[Shelfmark](https://github.com/calibrain/shelfmark). I still run calibre-web,
but I've also added Booklore, which was recently deprecated and forked into
[Grimmory](https://github.com/grimmory-tools/grimmory).

I still run FreshRSS to keep track of my RSS feeds, however I've been working
extensively on a total-feed-compiler, and as part of that work, forked and
created a fully-local-LLM version of
[NewsBlur](https://github.com/508-dev/NewsBlur).

For sleep audio, I use an app I made called
[Soundboard](https://github.com/508-dev/soundboard).

I still use [Grayjay](https://grayjay.app/) for watching Youtube videos, and
still back up videos with [Tubearchivist](https://www.tubearchivist.com/).

I still also run Jellyfin and Audiobookshelf.

## Organization

### Journaling and Note-Taking

I maintained a [Hobonichi](https://www.1101.com/store/techo/en/) written journal
right up until the end of the year, when for some reason all motivation for
using it completely collapsed. I still fill out small journal entries in it just
so I can finally have a completely full one (I never missed a day all year), but
next year I will switch to just regular notebooks that I journal in freestyle.

For digital journaling, I was experimenting heavily with
[Monica](https://www.monicahq.com/en/) for most of the year, even giving a local
LLM access to it to try to allow cross referencing. However, I found it to be
too high-friction to maintain, and so exported my Monica DB and had an LLM
ingest the data into markdown files for Obsidian.

Obsidian has taken over Trilium. I briefly switched back to org-mode, using LLMs
to create highly customized views, but then locked onto a strategy of total
friction removal and centralization. org-mode still had the problem of not being
very portable, and I found myself needing to access my notes on my phone more
often. Trilium requiring a separate DB and a hosted web service was becoming too
bizarre and inflexible, and I was having difficulties with the app on Android.

For daily journaling in Obsidian, I use
[Periodic Notes](https://community.obsidian.md/plugins/periodic-notes), with
[Calendar](https://community.obsidian.md/plugins/calendar) to have an overview.
I still use the same idea of daily notes being compiled into weekly and then
monthly overviews. I tend to just dump a stream of thought overview into each
daily note, mentioning names and events and places. I then run an `ingest` skill
against an LLM which goes through recently modified notes and creates links to
known People, or creates new People or Events if needed.

The `ingest` skill was crafted through combining
[Karpathy's](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
gist about an LLM wiki with Google's
[Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing?hl=en).

I maintain a partially-LLM-managed Wiki. The file structure is:

```
* Books
* Events
* Evergreen
* Literature  Notes
* People
* Places
* Projects
  * Posts
  * Videos
  * Code

```

Events, People, and Places are the bulk of the "personal CRM," and contain
heavily backlinked references to various people and etc mentioned in my daily
notes. That way I can keep track of who I saw where, since I attend a lot of
events and am meeting people every day, and my little ADHD brain is simply
incapable of keeping track of that kind of information.

Books, Evergreen, and Literature Notes are essentially untouched by LLMs, and
comprise my Zettelkestan system. As always, the system is constantly evolving;
this iteration was inspired by Andy Matuschak's
[Evergreen Notes](https://notes.andymatuschak.org/z5E5QawiXCMbtNtupvxeoEX)
system, as well as Sonke Ahren's "How to Take Smart Notes." I typically take
some hand-written notes by hand while I read, and then combine and transcribe
them into Literature Notes, which then might be further combined or backlinked
into Evergreen notes. Everything stays linked to a Book so I can easily find all
my notes for a given book.

### Task Management

For years I've been working around the central limitation of TODO systems, which
is that none of them work around a key feature in terms of how I think about
tasks: temporally. I've always been looking for a way to lay out a day, week,
and month, easily moving tasks around dates. For a while, my brute force daily
method from last year had been ported into org-mode, however the UX for moving
tasks around wasn't great. I figured that what I was thinking of was basically a
GANTT chart, so I demo'd various project management software in this vein,
including Leantime (I had high hopes, but it turned out to be too slow).

Finally, I found [SuperProductivity](https://super-productivity.com/), which has
been such a godsend of a software that I sponsor the dev on Github. It centers
around time-based task management, with all tasks getting scheduled (you can
unschedule if you really need to). This lets me, for example, shunt a bunch of
tasks to next Monday, and then on the upcoming Monday, reassign them throughout
the week based on when I think I'll be able to do them. It has organization
tools around estimates, tags, projects, all the normal tools you need, but it's
the time-based management that makes it key for me. It's also very fast.

I still maintain a hand-written small notebook, but that no longer contains my
entire task list for the day. Rather it functions as an ingest tool for any new
tasks or ideas that come up throughout the day, which then get transferred to
SuperProductivity or Obsidian. I carry a Pilot Frixion 4 color pen, with the
following color code for items:

```
Blue: Date and Time annotations
Red: TODO item
Green: Journal entry
Black: General note (person's name, thing to look up, factoid, musing)
```

I tear out any old pages and start fresh every day.

## Life

### Location

Still in Taiwan, still believe it's the best place on Earth to live for most
people. I was fortunate enough to show it off to a lot of people that visited
for my wedding, which reignited my love for the country and refreshed my sight
of it.

### Social Media

I created a Bluesky and Mastodon account, mostly to try to generate attention
for the co-op. I'm building a tool to ingest the posts on these platforms, and
several others, into a single filtered feed, so I don't have to actually scroll
these feeds to get useful information from them.

### Philosophy

Still an anarchist. This year I learned a lot about communicating with people I
disagree with on various levels, including quite fundamental ones.
